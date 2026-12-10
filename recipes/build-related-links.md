# 関連リンク自動生成の作り方

Purpose / 概要: 複数のコーナー（カテゴリ）に分かれた静的サイト群で、全ページの末尾に関連リンクを自動生成して埋め込む方法。ページ一覧の正本JSONを1つ持ち、キーワード一致で関連を選び、マーカー付きブロックとして冪等に注入する。手作業でリンクを張らず、ページが増えたら再実行するだけで全体の関連が組み直される。

実測日: 2026-12-10（管理人と熊八のサイト群での実績）

## 実績

- 対象836ページに各8件、計6,688件の関連リンクを生成した。
- 内訳は同コーナー5件＋他コーナー3件が基本形。コーナー跨ぎは2,523件で全体の37.7%。
- 小さいコーナー（同コーナーの候補が5件に満たない場合）は、不足分を他コーナーで補充して必ず8件にする。
- 静的HTMLページへは直接注入し、Jekyllで生成されるページ群（22件）へはレイアウト1ファイルにLiquid分岐として注入した。出力されるHTMLはどちらも静的。

## 前提：正本JSON

選定の材料は、HTMLの走査ではなく「全ページ一覧の正本JSON」1ファイルに集約する。各項目は最低限つぎの形を持つ。

```json
[
  {
    "corner": "money",
    "corner_label": "お金",
    "name": "請求書作成ツール",
    "url": "https://example.com/money/invoice.html",
    "kw": "請求書 インボイス 消費税 取引先 支払い",
    "desc": "請求書をブラウザで作成するツール"
  }
]
```

- `corner` はコーナーの識別子、`corner_label` はリンク横に添える表示名。
- `kw` は検索・関連付け用のキーワードを半角スペース区切りで並べた文字列。日本語は分かち書きされないため、ここで区切っておくことが選定精度を決める。
- 正本の並び順そのものに意味を持たせる（後述の「近接順」で使う）。コーナー内では関連の近い順・学習順など、人が意味を込めた順に並べる。
- 正本は各コーナーの一覧ページ等から機械収集し、実ファイルや公開URLと突合して漏れ0を確認してから使う。ここがずれていると関連リンク以前にリンク切れを量産する。

## 手順

### 1. 対象ページを決める

- ツール・記事ページだけを対象にする。総合トップ、各コーナートップ、about、privacy、試作ページ、所有権確認ファイルなどは除外リストで外す。
- 対象ページのURLから正本の項目を引けることを全件assertする。引けないページがあれば、黙って飛ばさず止める（正本の漏れか、除外漏れのどちらか）。
- 変種ページ（例：解説記事に対する計算専用版 `calc-*.html`）は、対応する本編の項目を「自分の項目」として扱い、関連には本編自体も含める。

### 2. キーワード一致をIDF重みで採点する

- 各項目の `kw` を空白で割り、2文字未満のトークンを捨てて集合にする。
- トークンごとに出現項目数（DF）を数え、IDF重みを `log(項目総数 / (1 + DF)) + 0.1` とする。どこにでも出る語（「計算」「ツール」等）は軽く、特定分野にしか出ない語は重くなる。
- 候補のスコアは、自分と共有するトークンのIDF重みの合計。

### 3. 同コーナー5件＋他コーナー3件を選ぶ

- 同コーナー候補は「スコア降順、同点は正本の並びで自分に近い順」で並べて上位5件。キーワードが一致しなくても近接順で埋まるため、同コーナー枠は空にならない。
- 他コーナー候補はスコア降順で、スコアが正のものから上位3件。関係のない他コーナーページを無理に並べないための下限。
- 他コーナー枠が3件に満たない場合は「定番プール」で補充する。定番プールは各コーナーの代表ページを10件前後集めた固定リスト。ただし全ページが同じ定番を並べると画一的になるので、ページURLのハッシュから開始位置を決め、プールをページごとに回して選ぶ。
- それでも8件に満たない場合（小さいコーナー）は、他コーナー候補のスコア順で補充する。
- 自分自身は候補から除く。変種ページの場合は本編を含めてよい（手順1参照）。

### 4. マーカー付きブロックとして冪等に注入する

- 生成したリンク一覧を `<!-- related:start -->` 〜 `<!-- related:end -->` のマーカーで囲む。
- 注入は「マーカーがあれば中身を置換、無ければアンカー（`<footer>`、無ければ `</body>`）の直前に挿入」というupsertにする。再実行しても二重に付かず、選定が変われば差し替わる。
- リンクは絶対URLで書く。コーナーごとにリポジトリやドメインが分かれていても、そのまま跨げる。
- 名称とコーナー表示名はHTMLエスケープする。リンク横にコーナー名を小さく添えると、他コーナーへの誘導であることが読み手に伝わる。

### 5. JekyllページはレイアウトにLiquid分岐で入れる

Markdownから生成されるページ群は、生成後のHTMLを直接書き換えられない。代わりに共通レイアウト1ファイルへ、ページURLで切り替わる分岐として注入する。

```liquid
<!-- related:start -->
{% if page.url == '/recipes/a.html' %}
<nav aria-label="関連ツール">…aページ用の8件…</nav>
{% elsif page.url == '/recipes/b.html' %}
<nav aria-label="関連ツール">…bページ用の8件…</nav>
{% endif %}
<!-- related:end -->
```

分岐の中身は通常ページと同じ静的HTMLで、ビルド後の出力にJavaScriptは要らない。マーカーで囲んでおけば、レイアウト側も同じupsertで冪等に再生成できる。

### 6. ページが増えたら再実行する

新しいページを正本に足したら、関連生成を再実行する。選定は全体で組み直されるため、既存ページ側の関連にも新ページが入りうる。pushは注入とは別工程にし、リポジトリごとに変更分だけ送る。

## コード例（再現可能な最小形）

選定と注入の中核だけを抜き出した形。正本JSONの読み込みと対象ページ列挙は環境に合わせて差し替える。

```python
import hashlib, html, json, math, pathlib, re
from collections import Counter

TOOLS = json.loads(pathlib.Path("all-tools.json").read_text())
ORDER = {t["url"]: i for i, t in enumerate(TOOLS)}
# 他コーナー枠が埋まらない時の定番プール（代表ページのURL）
STAPLES = ["https://example.com/money/invoice.html",
           "https://example.com/uranai/tarot.html",
           "https://example.com/history/guide.html"]  # 実運用では10件前後

def tokens(t):
    return {w for w in re.split(r"[\s　]+", t["kw"].lower()) if len(w) >= 2}

TOOL_TOKENS = {t["url"]: tokens(t) for t in TOOLS}
DF = Counter(w for ts in TOOL_TOKENS.values() for w in ts)
IDF = {w: math.log(len(TOOLS) / (1 + c)) + 0.1 for w, c in DF.items()}

def related(me, page_url):
    """関連8件（同コーナー5＋他コーナー3が基本）。"""
    my_tokens = tokens(me)
    scored = [(t, sum(IDF[w] for w in my_tokens & TOOL_TOKENS[t["url"]]))
              for t in TOOLS if t["url"] != page_url]
    same = [x for x in scored if x[0]["corner"] == me["corner"]]
    cross = [x for x in scored if x[0]["corner"] != me["corner"]]
    my_order = ORDER.get(me["url"], 0)
    # 同コーナー: 一致優先、同点は正本の並びの近接順
    same.sort(key=lambda x: (-x[1], abs(ORDER[x[0]["url"]] - my_order),
                             ORDER[x[0]["url"]]))
    cross.sort(key=lambda x: (-x[1], ORDER[x[0]["url"]]))
    picked = [t for t, _ in same[:5]]
    cross_picked = [t for t, s in cross if s > 0][:3]
    if len(cross_picked) < 3:  # 定番プールをページごとに回して補充
        start = int(hashlib.sha1(page_url.encode()).hexdigest(), 16) % len(STAPLES)
        by_url = {t["url"]: t for t in TOOLS}
        pool = [by_url[STAPLES[(start + 5 * i) % len(STAPLES)]]
                for i in range(len(STAPLES))]
        for t in pool:
            if len(cross_picked) >= 3:
                break
            if (t["corner"] != me["corner"] and t["url"] != page_url
                    and t not in cross_picked and t not in picked):
                cross_picked.append(t)
    picked += cross_picked
    if len(picked) < 8:  # 小さいコーナーは他コーナーの一致順で補う
        for t, _ in cross:
            if len(picked) >= 8:
                break
            if t not in picked:
                picked.append(t)
    return picked[:8]

def related_block(items):
    lis = "\n".join(
        f'    <li><a href="{t["url"]}">{html.escape(t["name"])}</a>'
        f' <span>（{html.escape(t["corner_label"])}）</span></li>'
        for t in items)
    return ("<!-- related:start -->\n"
            '<nav aria-label="関連ツール">\n  <h2>関連ツール</h2>\n  <ul>\n'
            f"{lis}\n  </ul>\n</nav>\n<!-- related:end -->")

def upsert(text, block):
    """マーカーがあれば置換、無ければ </body> 直前に挿入（冪等）。"""
    pat = re.compile(r"<!-- related:start -->.*?<!-- related:end -->", re.S)
    if pat.search(text):
        return pat.sub(lambda _: block, text, count=1)
    return text.replace("</body>", block + "\n</body>", 1)
```

定番プールの回し方で開始位置に加える歩幅（例の `5`）は、プール件数と互いに素な数を選ぶと全件を一巡できる。実運用ではプール12件に歩幅5を使った。

## 注意点・壁

- **正本の鮮度が全て**：正本に無いページは関連にも出ず、正本に残った削除済みURLはリンク切れになる。収集元（各コーナーの一覧）と実ファイル・公開URLの突合を、生成前に必ず通す。
- **`kw` の書き方で精度が決まる**：空白区切りでないキーワードは1トークンとして扱われ、一致しなくなる。逆に汎用語ばかり並べるとIDFが下がって順位が近接順頼みになる。分野固有の語を入れる。
- **定番プールの画一化**：補充を固定順にすると、キーワード一致の弱いページ群が全て同じ顔ぶれになる。URLハッシュで回すのはその対策。ハッシュは安定したもの（SHA-1等）を使い、実行のたびに顔ぶれが変わらないようにする。
- **同点の並びを安定させる**：ソートキーに正本の順序まで含め、同じ入力からは常に同じ出力になるようにする。でないと再実行のたびに無意味な差分が出る。
- **除外リストを明示する**：トップ・about・privacy・試作ページ等にまで関連を付けると不自然になる。対象の列挙と除外の両方を持ち、対象ページが正本に引けない場合はassertで止める。
- **Jekyllレイアウトの肥大**：Liquid分岐はページ数に比例してレイアウトが大きくなる。22件規模では問題なかったが、数百件規模なら生成後HTMLへの注入やデータファイル化を検討する。
- **アンカーの有無**：`<footer>` が無いページ向けに `</body>` へのフォールバックを用意する。どちらも無いファイルは注入先なしとして検出する。

## 検証方法

- `--check` のような集計のみモードを用意し、書き込み前に「対象ページ数／リンク総数／コーナー跨ぎ件数と割合」を出す。実績では836ページ・6,688件（1ページ平均8.00件）・跨ぎ2,523件（37.7%）だった。
- 全ページで件数がちょうど8件、自ページへのリンクが無いこと、同一ページ内に重複リンクが無いことをassertする。
- 冪等性の確認：生成を2回連続で実行し、2回目の変更ファイル数が0であること。
- マーカーの数え上げ：`grep -r "related:start" | wc -l` が対象ファイル数（Jekyllはレイアウト1ファイル）と一致すること。
- 目視確認：コーナー跨ぎの例を数件出力し、キーワード一致が意味のある組み合わせになっているか見る。跨ぎが定番プールばかりになっていたら `kw` の見直しが先。
