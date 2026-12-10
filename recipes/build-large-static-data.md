# 大規模静的データの作り方（神社神名録105,936社）

対象: APIもサーバーDBも使わず、静的ホスティングだけで10万件級の検索データを配るサイト
Purpose / 概要: データを間引かず・精度も落とさず、分割と遅延読み込みだけで初期表示を軽くする方法。管理人と熊八が実際に運用している神社神名録（神社105,936社・神様5,131柱・人）を実例にする。
実測日: 2026-12-10（初期転送量と逐次取得時間を改善前後で計測）

## 実績（先に結論）

- 保持データ: 神社105,936社、神様5,131柱・人。検索・系譜・出典別記述まで含む。
- 方式: 外部APIなし。データは静的JSファイル群として同一サイトに置き、ブラウザ側で検索する。APIキー・料金・レート制限・外部サービスの停止に依存しない。
- 改善前: 初期表示でデータJS 27本（約7.6MB）と地図用geojson（約3.5MB）を同期的に読んでいた。初期転送量は合計約11,563KB、逐次取得時間18.64秒。
- 改善後: 初期転送量272.4KB、逐次取得時間2.71秒。**データ量そのものは1件も減らしていない。** 変えたのは「いつ読むか」だけ。

## 原則

1. **データ間引き・軽量化はしない。** 件数を減らす、項目を削る、座標や数値の精度を落とす、といった対処は精度を犠牲にする。重いなら分割して送る。
2. **初期表示に必要なものだけ先に読む。** 検索データ本体は、利用者が操作した時か、表示後のアイドル時間に読む。
3. **読み込み順序は元の順序を維持する。** データファイル同士に依存（本体→関係→補足など）がある場合、並列に投げて完了順に任せると壊れる。順番に読む。
4. **通信量を気にする利用者を尊重する。** `navigator.connection.saveData` が有効なら、アイドル読み込みはせず操作時のみ読む。
5. **出典・ライセンス表記は集約して残す。** 分割しても、各レコードの出典情報は落とさず、サイト側に表記を一箇所へ集約する（後述）。

## 手順

### 1. データを意味の単位で分割する

1ファイルに全部入れず、役割ごとに分ける。神社神名録の構成例:

- 本体データ: `shrine-data-1.js` 〜 `shrine-data-9.js`（地域・件数で分割）
- 神様データ: `shrine-kami-data-1.js` 〜 `shrine-kami-data-6.js`
- 関係データ: `shrine-kami-relations.js` など
- 補助データ: 住所、郵便番号、読み仮名、由緒、出典別記述など

分割の目安は「1ファイル数百KB〜数MB」。細かくしすぎるとリクエスト数が増え、大きくしすぎると途中失敗時の再取得が重い。生成はスクリプトで決定的に行い、手で編集しない。正本データから毎回同じ分割が再現できるようにする。

### 2. 初期HTMLにはローダーだけ置く

データファイルの `<script>` タグをHTMLに直書きしない。代わりに、ファイル一覧（マニフェスト）を持つ小さなローダーを置く。

### 3. 遅延読み込みを2段構えにする

- 利用者が検索欄に触れた・ボタンを押した等の**操作時**に読み始める。
- 操作が無くても、表示後の**アイドル時間**（`requestIdleCallback`）に先読みしておく。ただし `saveData` 有効時は先読みしない。
- 地図のgeojsonのような大きな補助データも同様に後読みにする。地図表示に必須でないもの（陸地形状など）は、点描画の後や地図操作時に読む。高解像度版は拡大時のみ読む。

### 4. 読み込み完了までUIを壊さない

読み込み前に検索されたら、完了を待ってから結果を出す（Promiseで待つ）。「データがまだ無いので0件」と誤表示しない。読み込み中であることは表示する。

### 5. キャッシュを効かせる

ファイル名またはクエリに内容ハッシュを付け、更新時だけキャッシュが切れるようにする（例: `data-1.js?v=<hash>`）。2回目以降の訪問では転送自体がほぼ消える。

## コード例（再現可能な最小形）

```html
<script>
// データファイル一覧。元の順序が依存関係の順序。
const DATA_FILES = [
  'data-1.js', 'data-2.js', 'data-3.js',
  'relations.js', 'readings.js'
];
let dataPromise = null;

function loadScript(src) {
  return new Promise((resolve, reject) => {
    const s = document.createElement('script');
    s.src = src;
    s.onload = resolve;
    s.onerror = () => reject(new Error('load failed: ' + src));
    document.head.appendChild(s);
  });
}

function loadData() {
  if (!dataPromise) {
    // 順序を維持して1本ずつ読む（並列にしない）
    dataPromise = DATA_FILES.reduce(
      (p, src) => p.then(() => loadScript(src)),
      Promise.resolve()
    );
  }
  return dataPromise;
}

// 操作時に読み始める
searchInput.addEventListener('focus', loadData, { once: true });
searchButton.addEventListener('click', async () => {
  showLoading();
  await loadData();          // 読み終わるまで待ってから検索する
  renderResults(search(searchInput.value));
});

// 表示後のアイドルに先読み（saveData時はしない）
const saveData = navigator.connection && navigator.connection.saveData;
if (!saveData) {
  if ('requestIdleCallback' in window) {
    requestIdleCallback(() => loadData(), { timeout: 2500 });
  } else {
    setTimeout(loadData, 1500);
  }
}
</script>
```

地図geojsonも同じ考え方で後読みにする:

```js
let landPromise = null;
function loadLand() {
  if (!landPromise) {
    landPromise = fetch('land.geojson').then(r => r.json()).then(drawLand);
  }
  return landPromise;
}
// 点の描画が終わった後のアイドル、または地図操作時に読む
if (!saveData && 'requestIdleCallback' in window) {
  requestIdleCallback(() => loadLand(), { timeout: 5000 });
}
mapElement.addEventListener('pointerdown', loadLand, { once: true });
```

## 出典・ライセンス表記の集約

大規模データは複数出典の寄せ集めになることが多い。分割・静的化の過程で出典が消えると、後から追跡できなくなる。

- 各レコードには出典を示すフィールド（出典名・出典IDなど）を保持したまま分割する。表記のためにレコード側の情報を削らない。
- 利用者向けの表記（出典名、ライセンス、加工の有無など）は、フッターや「出典について」ページなど**一箇所に集約**する。ファイルごとに散らすと更新漏れが起きる。
- ライセンスが「出典表記」を要求するデータは、集約ページへの導線を全ページから辿れるようにする。
- データ生成スクリプト側にも出典一覧を持ち、生成のたびに表記ページと突き合わせられるようにする。

## 注意点・壁

- **同期読み込みの `<script>` が1本でも残ると全部台無しになる。** 改善は「データJSを全部遅延化したか」を実測で確認するまで終わらない。実例では27本すべてが対象だった。
- 並列読み込みは速く見えるが、ファイル間に依存があると順序が崩れて静かに壊れる。順序維持が前提なら直列で読む。速さはアイドル先読みで取り返す。
- `requestIdleCallback` は全ブラウザにあるわけではない。`setTimeout` へのフォールバックを必ず書く。
- アイドル先読みは「初期転送量」の計測には出ないが、通信量自体は発生する。`saveData` 尊重を省くと、データ通信量を抑えたい利用者に全データを送りつけることになる。
- 計測・広告などのサードパーティスクリプトは別枠で重い（実例でも共通で数百KB級）。遅延化するかどうかは計測・収益への影響と相談で、データ側の改善とは分けて判断する。
- ファイル分割すると、公開（push）時の1回あたり容量上限に当たることがある。その場合はデータを削らず、送る回数を分ける。
- 生成物（分割済みJS）を手で直さない。正本を直して再生成する。手直しは次の生成で消えるか、正本と食い違う。

## 検証方法

1. **転送量を実測する。** ページのHTML＋サブリソース（script / link / img / CSS背景）のgzip転送量と取得時間を、改善前後で同じ条件で測る。実例では初期転送量約11,563KB→272.4KB、逐次時間18.64秒→2.71秒を確認した。並列取得をしない逐次合計で測ると、比較が安定する。
2. **件数を突き合わせる。** 正本の件数と、分割ファイル読み込み後にブラウザ側で数えた件数が一致すること（実例: 神社105,936社・神様5,131柱・人）。分割で欠けていないことの証明になる。
3. **操作前にデータが読まれていないことを確認する。** ブラウザのネットワーク表示で、初期表示時にデータファイルが飛んでいないこと、`saveData` 有効時はアイドルでも飛ばないこと。
4. **読み込み前の操作を試す。** ページを開いた直後に検索して、0件と誤表示されず、読み込み完了後に正しい結果が出ること。
5. **出典表記を確認する。** 集約ページに全出典が載り、各レコードから出典を辿れること。

<details data-fold-guide="1" style="margin:1.5rem auto;max-width:960px;padding:0 1rem;line-height:1.8;"><summary style="cursor:pointer;font-weight:bold;">このレシピの使い方・根拠・注意</summary><div style="border:1px solid rgba(128,128,128,.45);border-radius:12px;padding:1rem 1.2rem;background:rgba(128,128,128,.08);">
<h3 style="margin:1rem 0 .3rem;font-size:1.05em;">使い方</h3><p style="margin:.3rem 0;">10万件級のデータをAPIなし・静的ホスティングだけで配りたい時に使う。データは削らず、分割と遅延読み込み（操作時 or 表示後アイドル、saveData時は操作時のみ）で初期表示を軽くする。</p>
<h3 style="margin:1rem 0 .3rem;font-size:1.05em;">根拠</h3><p style="margin:.3rem 0;">神社神名録（神社105,936社・神様5,131柱・人）の実運用と、2026-12-10の表示速度実測（初期転送量約11,563KB→272.4KB、逐次時間18.64秒→2.71秒）に基づく。</p>
<h3 style="margin:1rem 0 .3rem;font-size:1.05em;">注意</h3><p style="margin:.3rem 0;">データ間引き・精度低下による軽量化はしない方針が前提。読み込み順序の維持とsaveData尊重を省くと、壊れるか利用者に負担をかける。</p>
</div></details>
