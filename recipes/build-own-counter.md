# 独自カウンターの作り方（Cloudflare Workerで表示なし計測）

Purpose: 静的サイト（GitHub Pages等）に、来訪者へ数字を見せない匿名のアクセス計測を付ける。ページ別・日別・コーナー別のPVと、日別のユニーク訪問者概数だけを数え、IPアドレスもUser-Agentも保存しない。
実測日: 2026-12-10に設置し、同日に送信・集計・無認証アクセスの拒否まで確認した。

## 概要

構成は3部品だけ。

1. **全ページ共通ローダー（ブラウザ側JS）** — ページ表示時に、パスだけを `navigator.sendBeacon` で非同期送信する。表示を待たせない。Do Not Track有効時は送らない。
2. **Cloudflare Worker** — Origin制限、ボットUA除外、パスの正規化をしてからDurable Objectへ渡す。集計の読み出しはBearer認証必須。
3. **Durable Object（1個）** — `pv:日付:パス` と `uv:日付:日替わりハッシュ` のキーで記録する。単一オブジェクトに寄せることで、同時アクセスでもカウンタの加算が競合しない。

ユニーク訪問者はCookieもlocalStorageも使わず、「SALT＋日付＋IP＋User-Agent」のSHA-256先頭16桁をその日だけの符号として数える。日付が変われば同じ人でも別符号になるので、日を跨いだ追跡はできない（できないことが仕様）。集計結果は管理人だけが認証付きで読む。来訪者向けの表示は一切ない。

## 手順

### 1. WorkerとDurable Objectを用意する

`wrangler.toml` にDurable Objectのバインディングとマイグレーションを書く。

```toml
name = "my-counter"
main = "worker.js"
compatibility_date = "2026-12-01"

[[durable_objects.bindings]]
name = "COUNTER"
class_name = "Counter"

[[migrations]]
tag = "v1"
new_sqlite_classes = ["Counter"]
```

秘密情報はコードに書かず、Workerのシークレットとして登録する。`STATS_KEY` は集計読み出し用の認証キー、`SALT` は訪問者ハッシュ用のランダム文字列。どちらも十分に長いランダム値を生成して使う。

```bash
npx wrangler secret put STATS_KEY
npx wrangler secret put SALT
npx wrangler deploy
```

### 2. Worker本体を書く

要点は4つ。Originが自サイト以外なら403、ボットらしいUAは数えずに正常応答、パスはクエリ・ハッシュを落としてから記録、`/stats` は `Authorization: Bearer <STATS_KEY>` が無いと401。

```js
const ALLOWED_ORIGIN = "https://example.github.io"; // 自サイトのOriginに置き換える
const BOT_RE = /bot|crawl|spider|slurp|bingpreview|facebookexternalhit|headless|lighthouse|pingdom|uptime/i;

function jstDate(d = new Date()) {
  return new Intl.DateTimeFormat("en-CA", {
    timeZone: "Asia/Tokyo", year: "numeric", month: "2-digit", day: "2-digit",
  }).format(d); // YYYY-MM-DD
}

async function sha256hex(s) {
  const buf = await crypto.subtle.digest("SHA-256", new TextEncoder().encode(s));
  return [...new Uint8Array(buf)].map(b => b.toString(16).padStart(2, "0")).join("");
}

export class Counter {
  constructor(ctx, env) { this.ctx = ctx; this.env = env; }

  async fetch(req) {
    const url = new URL(req.url);
    const store = this.ctx.storage;
    if (url.pathname === "/hit" && req.method === "POST") {
      const { path, visitor } = await req.json();
      const date = jstDate();
      const pvKey = `pv:${date}:${path}`;
      await store.put(pvKey, ((await store.get(pvKey)) || 0) + 1);
      if (visitor) {
        const uvKey = `uv:${date}:${visitor}`;
        if (!(await store.get(uvKey))) await store.put(uvKey, 1);
      }
      return Response.json({ ok: true });
    }
    if (url.pathname === "/stats") {
      const days = Math.min(366, Math.max(1, parseInt(url.searchParams.get("days") || "30", 10)));
      const since = jstDate(new Date(Date.now() - (days - 1) * 86400000));
      const byDate = {}, byPath = {}, byCorner = {};
      let totalPv = 0, totalUv = 0;
      for (const [key, count] of await store.list({ prefix: "pv:" })) {
        const date = key.slice(3, 13), path = key.slice(14);
        if (date < since) continue;
        totalPv += count;
        (byDate[date] ||= { pv: 0, uv: 0 }).pv += count;
        byPath[path] = (byPath[path] || 0) + count;
        const corner = path.split("/").filter(Boolean)[0] || "(top)";
        byCorner[corner] = (byCorner[corner] || 0) + count;
      }
      for (const key of (await store.list({ prefix: "uv:" })).keys()) {
        const date = key.slice(3, 13);
        if (date < since) continue;
        totalUv += 1;
        (byDate[date] ||= { pv: 0, uv: 0 }).uv += 1;
      }
      const topPaths = Object.entries(byPath).sort((a, b) => b[1] - a[1]).slice(0, 50)
        .map(([path, count]) => ({ path, count }));
      return Response.json({ since, until: jstDate(), days, totalPv, totalUv, byDate, byCorner, topPaths });
    }
    return new Response("not found", { status: 404 });
  }
}

export default {
  async fetch(req, env) {
    const url = new URL(req.url);
    const cors = {
      "Access-Control-Allow-Origin": ALLOWED_ORIGIN,
      "Access-Control-Allow-Methods": "POST, GET, OPTIONS",
      "Access-Control-Allow-Headers": "Content-Type, Authorization",
    };
    if (req.method === "OPTIONS") return new Response(null, { headers: cors });

    if (url.pathname === "/hit" && req.method === "POST") {
      if ((req.headers.get("Origin") || "") !== ALLOWED_ORIGIN) {
        return new Response("forbidden", { status: 403, headers: cors });
      }
      const ua = req.headers.get("User-Agent") || "";
      if (BOT_RE.test(ua)) return Response.json({ ok: true, skipped: "bot" }, { headers: cors });
      let body;
      try { body = await req.json(); } catch { return new Response("bad request", { status: 400, headers: cors }); }
      let path = String(body.p || "/");
      if (!path.startsWith("/") || path.length > 300 || /[\s<>"]/.test(path)) path = "/";
      path = path.split(/[?#]/)[0] || "/"; // クエリ・ハッシュは落とす（個人情報混入防止）
      const ip = req.headers.get("CF-Connecting-IP") || "";
      const visitor = (await sha256hex(`${env.SALT}|${jstDate()}|${ip}|${ua}`)).slice(0, 16);
      const stub = env.COUNTER.get(env.COUNTER.idFromName("main"));
      const res = await stub.fetch("https://counter/hit", {
        method: "POST", body: JSON.stringify({ path, visitor }),
      });
      return Response.json(await res.json(), { headers: cors });
    }

    if (url.pathname === "/stats" && req.method === "GET") {
      const auth = req.headers.get("Authorization") || "";
      if (!env.STATS_KEY || auth !== `Bearer ${env.STATS_KEY}`) {
        return new Response("unauthorized", { status: 401 });
      }
      const stub = env.COUNTER.get(env.COUNTER.idFromName("main"));
      return stub.fetch(`https://counter/stats?days=${url.searchParams.get("days") || "30"}`);
    }
    return new Response("not found", { status: 404, headers: cors });
  },
};
```

コーナー名をパス先頭セグメントそのままではなく表示名にしたい場合は、`cornerOf(path)` のような対応表を1つ足す。実績の設置ではセグメント→コーナー表示名の表を持たせ、未知セグメントは「その他」、ルートは「総合トップ」に寄せた。

### 3. 全ページ共通ローダーから送る

既に全ページで読み込んでいる共通JSの冒頭に足すのが一番確実（ページごとの貼り忘れが起きない）。送るのはパスだけ。ホスト名チェックを入れると、ローカル確認やプレビュー環境の閲覧が本番集計に混ざらない。

```js
try {
  if (location.hostname === "example.github.io" && !navigator.doNotTrack) {
    var hit = JSON.stringify({ p: location.pathname });
    if (navigator.sendBeacon) {
      navigator.sendBeacon("https://my-counter.example.workers.dev/hit",
        new Blob([hit], { type: "application/json" }));
    } else {
      fetch("https://my-counter.example.workers.dev/hit", {
        method: "POST", headers: { "Content-Type": "application/json" },
        body: hit, keepalive: true,
      }).catch(function () {});
    }
  }
} catch (e) {}
```

`sendBeacon` に `application/json` のBlobを渡すとCORSプリフライトが飛ぶので、Worker側の `OPTIONS` 応答は必須（上のコードに含めてある）。計測の失敗でページ表示を壊さないよう、全体を `try/catch` で包み、応答は一切使わない。

### 4. 集計を読む

```bash
# 認証キー（プレースホルダ。実値は環境変数や権限600のファイルから読む）
curl -s -H "Authorization: Bearer <STATS_KEY>" \
  "https://my-counter.example.workers.dev/stats?days=30"
```

`days` は1〜366。返るのは期間合計PV/UV、日別（`byDate`）、コーナー別（`byCorner`）、ページ別上位50件（`topPaths`）。日常運用では、このJSONを整形して日別表・コーナー別・ページ別上位20件を出す小さなスクリプトを1本用意しておくと読みやすい。認証キーの値は文書・ログ・チャットに残さない。

## 注意点・壁

- **数え始めた日からしか数字は無い。** 既存の解析ツールとは別集計になる。移行のつもりで過去と比較しないこと。設置直後は自分のテスト送信が数件混ざるので、初日の数字は割り引いて読む。
- **UVは日別概数。** 同じ回線・同じUAの別人は同一符号に寄り、逆に同じ人でも日が変われば別人として数える。厳密な人数ではなく「だいたい何人来たか」の目安。
- **Origin制限は偽装できる。** ブラウザ経由の他サイトからの送信は止まるが、curl等でOriginヘッダを付けた直接送信は止まらない。これは荒らし対策ではなく誤送信・流用対策と割り切る。ボット除外もUA文字列マッチなので、UAを偽るクローラは素通りする。
- **パスに個人情報を載せない設計が前提。** クエリは落とすが、パス自体に識別子が入るURL設計（`/user/<id>/` 等）だとそのまま記録される。そういうサイトではパスをパターン化してから送る。
- **日付の切り方はタイムゾーン固定。** 上の例は `Asia/Tokyo` で日付を作る。WorkerはUTCで動くので、ここを素の `toISOString()` にすると日界が9時間ずれる。
- **無料枠の範囲で収まるが、上限は変わり得る。** 実績の設置はCloudflare無料枠内で運用している。アクセスが増えたら、Workerリクエスト数とDurable Objectの書き込み回数が先に効いてくるので、設置前に現在の無料枠を確認すること。PV1件につき書き込みはPVキー1回＋新規訪問者ならUVキー1回。
- **プライバシーポリシーに書く。** 表示しない計測でも、パスと日替わり符号を記録していることはポリシーに明記する。Do Not Track尊重もあわせて書ける。
- **シークレットを再生成すると符号が変わる。** `SALT` を変えるとその日のUVが二重に数え直される。`STATS_KEY` を変えたら読み出し側も同時に更新する。

## 検証方法

設置直後にこの4点を確認する（実測でも同じ順で確認した）。

```bash
# 1. 無認証の集計読み出しは401
curl -si "https://my-counter.example.workers.dev/stats?days=1" | head -n 1

# 2. 認証付きは200でJSONが返る
curl -s -H "Authorization: Bearer <STATS_KEY>" \
  "https://my-counter.example.workers.dev/stats?days=1"

# 3. 正しいOriginの送信は数えられ、集計にテスト用パスが現れる
curl -s -X POST -H "Origin: https://example.github.io" \
  -H "Content-Type: application/json" \
  -d '{"p":"/__counter_test__"}' "https://my-counter.example.workers.dev/hit"

# 4. 違うOriginは403、ボットUAは skipped:"bot" で数えられない
curl -si -X POST -H "Origin: https://evil.example" \
  -H "Content-Type: application/json" -d '{"p":"/x"}' \
  "https://my-counter.example.workers.dev/hit" | head -n 1
curl -s -X POST -H "Origin: https://example.github.io" \
  -H "Content-Type: application/json" -H "User-Agent: ExampleBot/1.0" \
  -d '{"p":"/x"}' "https://my-counter.example.workers.dev/hit"
```

最後に実ページを開いて、集計の該当パスが1増えること、Do Not Trackを有効にしたブラウザでは増えないことを目視確認する。テスト送信分は初日の集計に残るので、テスト用パスは実在しない名前（`/__counter_test__` 等）にして後から見分けられるようにする。
