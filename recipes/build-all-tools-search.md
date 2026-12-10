# 全ツール検索プルダウンの作り方

Purpose: 複数の静的サイト／コーナーに散らばった全ページを1つの正本データに集約し、全ページ共通の「全ツール検索」ボタンから絞り込み検索できるプルダウンを出す。ページが数百件あっても初期表示を重くしない。
実測日: 2026-12-10に全サイト554件（開始時は518件）で構築・全ページ注入・表示速度の実測まで行った。

## 概要

やることは3段階で、どれも生成スクリプト1本に寄せる。

1. **機械収集** — 各コーナーが既に持っている一覧（トップページ内の `TOOLS` 配列、`INDEX` 配列、機械可読な `index.json` 等）から全件を読み取り、URLで重複排除して正本JSONに集約する。手書きの二重管理はしない。
2. **共通JSの生成** — 軽いローダー（ボタン＋UI、gzip約2.7KB）と全件データ（gzip約38.6KB）に分割する。データはボタンに触れた時（hover / focus / touch / click）に初めて読み込むので、開かない訪問ではデータ転送が発生しない。
3. **冪等注入** — 全ページへマーカー付きの `<script>` タグを注入する。何度実行しても同じ結果になり、更新時はタグの差し替えだけで済む。URLには内容ハッシュの `?v=` を付け、キャッシュを自動で切る。

実績の内訳は、ツール系コーナーが各トップの `TOOLS` 配列、解説記事系コーナーが `INDEX` 配列、レシピ集が `index.json` を収集元にした。同じ項目が複数コーナーの一覧に載っている（相互リンク用の和集合）ため、URL重複排除と「自コーナーの記述を優先」が肝になる。

## 手順

### 1. 収集元を決め、正本JSONの形を固定する

正本は1件＝コーナー・名称・URL・検索語・説明。検索語にはカテゴリ名や読み・別名を入れておくと、名称に無い言葉でも当たる。

```json
[
  {"corner": "money", "corner_label": "お金", "name": "帳簿ツール",
   "url": "https://example.github.io/money-tools/ledger.html",
   "kw": "会計 仕訳 申告", "desc": "…"}
]
```

収集元は「既にある一覧」を使うのが原則。新しい一覧を別に作ると必ずずれる。コーナーごとに形式が違ってよい（JS配列・JSON・HTMLのカード一覧）。生成スクリプト側で吸収する。

### 2. 機械収集＋重複排除＋突合検証を書く

JS配列がHTML内に埋まっている場合は、正規表現で項目を抜くのが手早い（項目の書式が統一されている前提）。URLが `"ledger.html"` のような相対指定や `BASE_URL + "ledger.html"` のような連結式の場合は、コーナーごとの接頭辞と変数表で絶対URLに解決する。

```python
import json, pathlib, re
from collections import Counter

BASE = "https://example.github.io/"
ENTRY_RE = re.compile(
    r'\{\s*site:\s*"(?P<site>[^"]+)",\s*name:\s*"(?P<name>[^"]+)",\s*'
    r'cat:\s*"(?P<cat>[^"]*)",\s*url:\s*(?P<url>[^,\n]+),\s*'
    r'desc:\s*"(?P<desc>[^"]*)",\s*keywords:\s*"(?P<kw>[^"]*)"', re.S)

def collect(tops):  # tops: [(index.htmlのパス, 自コーナーID, 公開パス接頭辞)]
    tools = {}  # url -> レコード
    def add(corner, name, url, kw, own=False, desc=""):
        cur = tools.get(url)
        rec = {"corner": corner, "name": name, "url": url, "kw": kw, "desc": desc}
        # 自コーナーの記述を優先。同格なら検索語が長い（情報が多い）方を残す
        if cur is None or (own and not cur.get("_own")) or len(kw) > len(cur["kw"]):
            rec["_own"] = own or (cur or {}).get("_own", False)
            tools[url] = rec
    for path, own_corner, prefix in tops:
        text = pathlib.Path(path).read_text(errors="ignore")
        varmap = dict(re.findall(r'var\s+([A-Z_]+)\s*=\s*"(https://[^"]+)"', text))
        for m in ENTRY_RE.finditer(text):
            expr = m.group("url").strip()
            if (mm := re.match(r'^"([^"]+)"$', expr)):
                url = BASE + prefix + mm.group(1)
            elif (mm := re.match(r'^([A-Z_]+)\s*\+\s*"([^"]+)"$', expr)):
                url = varmap[mm.group(1)] + mm.group(2)
            else:
                raise ValueError(f"URL式を解決できない: {expr}")
            add(m.group("site"), m.group("name"), url,
                f'{m.group("cat")} {m.group("kw")}',
                own=(m.group("site") == own_corner), desc=m.group("desc"))
    for v in tools.values():
        v.pop("_own", None)
    return list(tools.values())

def verify(tools):
    print(Counter(t["corner"] for t in tools), "合計", len(tools))
    urls = [t["url"] for t in tools]
    assert len(urls) == len(set(urls)), "URL重複あり"
```

検証は収集とセットで毎回走らせる。実績では次の3点を突合した。

- **コーナー別件数と合計**を出し、想定と合うか目視する。
- **ローカル実ファイルの欠落0件**（公開URL→ローカルパスの対応表で存在確認。静的サイトジェネレータが生成するページは実URLで確認する）。
- **既存の総合一覧との突合**。総合トップのカード一覧と比較し、収集にあってカードに無い項目・その逆を列挙する。実績では開始時518件のうちカード側に欠けていた26件が見つかり、カード側を補完して一致させた。こういう「二つの一覧の差分」が漏れ発見の本体。

同一項目の別形態ページ（解説版と計算版など）は、正本URLを1つ決めて別項目にしない。実績では解説ページを正本とし、計算版は項目にしなかった。

### 3. ローダーとデータを分割生成する

データは `[コーナー表示名, 名称, ベースURLからの相対パス, 検索語]` の配列に圧縮してJSに埋める。ローダー側の要点は、ボタンに触れた時点で先読みを開始することと、検索は空白区切りのAND一致にすること。

```js
(function () {
  "use strict";
  var TOOLS = null, loading = false;
  var DATA_URL = "https://example.github.io/all-tools-data.js?v=__HASH__";

  function loadData() {
    if (TOOLS || loading) return;
    loading = true;
    var s = document.createElement("script");
    s.src = DATA_URL; s.async = true;
    s.onload = function () { loading = false; TOOLS = window.__allToolsData || []; render(input.value); };
    s.onerror = function () { loading = false; /* 失敗表示を出し、再試行できる状態に戻す */ };
    document.head.appendChild(s);
  }

  function render(q) {
    if (!TOOLS) { list.innerHTML = "<div>読み込み中…</div>"; return; }
    var toks = q.trim().toLowerCase().split(/[\s　]+/).filter(Boolean);
    var html = "", shown = 0, lastCorner = null;
    for (var i = 0; i < TOOLS.length; i++) {
      var t = TOOLS[i], hay = (t[0] + " " + t[1] + " " + t[3]).toLowerCase(), ok = true;
      for (var j = 0; j < toks.length; j++) if (hay.indexOf(toks[j]) < 0) { ok = false; break; }
      if (!ok) continue;
      if (t[0] !== lastCorner) { html += '<div class="at-corner">' + t[0] + "</div>"; lastCorner = t[0]; }
      html += '<a class="at-item" href="https://example.github.io/' + t[2] + '">'
            + t[1].replace(/</g, "&lt;") + "</a>";
      shown++;
    }
    list.innerHTML = shown ? html : "<div>見つかりませんでした。</div>";
    count.textContent = shown + " / " + TOOLS.length + " 件";
  }

  // ボタン生成・パネル生成は省略。置き場は既存ナビの中を優先し、
  // 無ければページ上部に細いバーを作ってそこへ置く（フォールバック連鎖）。
  ["pointerenter", "focus", "touchstart", "pointerdown"].forEach(function (ev) {
    btn.addEventListener(ev, loadData, { passive: true });
  });
  btn.addEventListener("click", function () { toggle(panel.hidden); });
  input.addEventListener("input", function () { render(input.value); });
  document.addEventListener("keydown", function (e) {
    if (e.key === "Escape" && !panel.hidden) toggle(false);
  });
})();
```

データ側は1行でよい。

```js
window.__allToolsData = [["お金","帳簿ツール","money-tools/ledger.html","会計 仕訳 申告"], /* …全件… */];
```

生成時にローダー＋データ両方の内容からハッシュ（実績はSHA-1先頭10桁）を作り、ローダー内のデータURLと、次節の注入タグの両方に同じ `?v=<ハッシュ>` を付ける。どちらか片方でも変われば両方のURLが変わるので、古いローダーが古いデータを掴む事故が起きない。

### 4. 全ページへ冪等注入する

マーカーコメント付きタグを `</body>` 直前に入れ、再実行時は正規表現で既存タグを差し替える。これで何度回してもタグが増えない。

```python
import hashlib, re

def inject(pages, loader_js, data_js):
    digest = hashlib.sha1((loader_js + data_js).encode()).hexdigest()[:10]
    tag = f'<!-- all-tools --><script src="{BASE}all-tools.js?v={digest}" defer></script>'
    pattern = re.compile(r'<!-- all-tools --><script src="[^"]*all-tools\.js[^"]*" defer></script>')
    for p in pages:
        text = p.read_text(errors="ignore")
        new = pattern.sub(tag, text)
        if "all-tools -->" not in new:
            assert "</body>" in new, f"</body>なし: {p}"
            new = new.replace("</body>", tag + "\n</body>", 1)
        if new != text:
            p.write_text(new)
```

注入対象の決め方が運用の要。実績では「総合トップ＋全記事ページ」「各コーナーの全HTML」「レシピ集はトップ＋レイアウトファイル（全記事に反映）」とし、検索エンジンの所有権確認ファイルと試作ページを明示的に除外した。除外リストはコード内に理由付きで残す。リポジトリが分かれている場合は、共通JSを置くリポジトリを先に公開してから各ページ側を公開する順序管理が要る（新しいタグが古いJSを指す瞬間を作らない）。

### 5. 運用を回す

ツールが増えたら、各コーナーの既存一覧を更新した後に生成スクリプトを再実行するだけ。検証（件数・欠落・突合）が通ってから公開する。`--check` のような「収集と検証のみ、書き込みなし」モードを用意しておくと、公開前の確認が安全になる。

## 注意点・壁

- **初期表示に全件データを載せない。** 最初はデータ込みの単一JS（gzip約40KB）で全ページに配っていたが、開かない訪問者にも毎回転送が発生する。ローダー（gzip約2.7KB）＋遅延データ（gzip約38.6KB）に分けてから、初期表示の共通の重さがほぼ消えた。分割は後付けで効くが、最初から分けておく方が楽。
- **hover先読みはモバイルで効かない。** touchstart / pointerdown でも先読みを始めることで、タップから表示までの待ちをほぼ消せる。clickだけに頼ると「押してから読み込み中」が見える。
- **収集元の書式が揺れると正規表現が静かに漏らす。** 項目のキー順や引用符が変わると、その項目だけ収集から落ちる。だから突合検証（件数・実ファイル欠落・既存一覧との差分）を毎回必ず走らせ、解決できないURL式は例外で止める。「静かに減る」のが一番怖い壊れ方。
- **重複排除の優先順位を決めておく。** 同じURLが複数コーナーの一覧に載る場合、自コーナーの名称・検索語が一番正確。他コーナーの記述で上書きされると検索語が痩せる。
- **生成物は手で編集しない。** ローダーもデータも冒頭に「自動生成。再生成で上書きされる」と書いておく。直したい時は生成スクリプト側を直す。
- **名称のHTMLエスケープを忘れない。** データ由来の文字列を `innerHTML` に入れる箇所は `<` だけでも潰す。自分のデータでも、将来の項目名に記号が入る前提で守る。
- **ボタンの置き場はページ種別ごとに違う。** ナビのクラス名がコーナーごとに違う場合は、候補セレクタのフォールバック連鎖＋「無ければ上部バーを作る」まで用意すると、全ページで必ず出る。逆に、既にボタンがある場合は二重生成しないガードも入れる。
- **キャッシュ切替はハッシュ方式に統一する。** ファイル名を変える方式でもよいが、注入タグ側の書き換えが増える。`?v=内容ハッシュ` ならタグ差し替えは冪等注入の仕組みに乗る。

## 検証方法

1. **収集の検証** — 生成スクリプトの検証モードで、コーナー別件数・合計・URL重複なし・実ファイル欠落0件・既存総合一覧との差分0件を確認する。実績では開始時518件、のち554件でいずれも差分を潰してから公開した。
2. **冪等性の検証** — 生成スクリプトを2回連続で実行し、2回目の変更ファイル数が0件（またはハッシュ不変）であることを確認する。
3. **表示の検証** — 代表ページ（総合トップ、各コーナートップ、記事ページ、ナビの無いページ）を開き、ボタンが1つだけ出ること、触れた時点でデータが読まれ、開くと全件リストと件数表示が出ること、検索語で絞り込めること、Escと外側クリックで閉じることを確認する。
4. **転送量の検証** — ページのHTML＋サブリソースのgzip転送量を測り、初期表示にデータJS（gzip約38.6KB）が含まれていないこと、ローダーだけ（gzip約2.7KB）であることを確認する。実績ではこの実測で分割前後の差を数字で押さえた。
5. **更新の検証** — 項目を1件足して再生成し、`?v=` のハッシュが変わること、公開後にブラウザが新しいデータを掴むこと（古いキャッシュのままにならないこと）を確認する。
