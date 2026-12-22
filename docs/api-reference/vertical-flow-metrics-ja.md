# 縦書き版面メトリクス — `verticalFlowMetrics`

縦書き (`writing-mode: vertical-rl`) の段組みについて、**エンジンが実際に
使った値**をページ側の JavaScript から読み出します。列の境界・行送り・
行数・各行が実際に占めた量を、座標の推測なしに取得できます。

電子書籍のビューアで「いま何行目か」「次の列はどこから始まるか」を知るために
使います。従来は `getBoundingClientRect()` を並べて推測するしかなく、
行末のぶら下げや列の折り返しがあると合いませんでした。

---

## 使う

```js
const m = window.__blinkgtk?.verticalFlowMetrics(document.getElementById('book'));
if (m) {
  console.log(m.columnCount, m.stride, m.originX);
}
```

引数は**縦書きの段組みコンテナ**の要素です。対象外のとき (縦書きの段組みで
ない、レイアウトがまだ確定していない、など) は **例外ではなく `null`** を
返します。`try`/`catch` を書かずに済みます。

## 有効にする

**この API は既定では用意されません。** 起動時に次のフラグが要ります。

```
--enable-blink-features=CJKVerticalColumnFragmentation
```

フラグが無いときは `window.__blinkgtk` そのものが存在しません。
上の例のように `?.` か `typeof` で**機能検出**してください。存在しない環境で
そのまま呼ぶと `TypeError` になります。

**`--enable-experimental-web-platform-features` でも有効になります。** このフラグは
`status: "experimental"` の機能をまとめて有効にし、`CJKVerticalColumnFragmentation` も
その 1 つだからです。Chromium 154 の Linux 版で、このフラグだけで `window.__blinkgtk` が
用意されることを確かめました (2026-09-27)。

同じフラグは、縦書きの段組みの**版面の処理**も切り替えます (レイアウトのコードの 4 か所が
このフラグで分かれています)。`--enable-experimental-web-platform-features` を別の目的で
付けているアプリでも、縦書きの段組みの組まれ方が変わります。1.2.8 で、本文が 1 画面より長い
縦書きの段組み (下の「実際の値」と同じ頁) を測ると、フラグ無しでは行が左へ 3,444px まで並び、
フラグ有りでは幅 601px の中に 18 列が上から下へ積まれました。`--enable-experimental-web-platform-features`
を付けたときも、組まれ方は `--enable-blink-features=CJKVerticalColumnFragmentation` と同じでした。
全文字の位置まで一致しています。
本文が短く列が 1 画面に収まる頁では、3 つの組まれ方は同じでした。

## 返るもの

すべて **content px** (レイアウト座標。ページの拡大率を掛ける前の値) です。

| 名前 | 型 | 意味 |
|---|---|---|
| `stride` | number | 列 1 つ分の送り幅。使われた列幅 + 使われた列間。列は行の方向 (縦書きでは上から下) へ並ぶので、上下の量です |
| `originX` | number | 先頭行の右端 X。列は上下に積まれるので、どの列の先頭行も同じ X です |
| `columnCount` | number | 列の数 |
| `lineCount` | number | 本文行の総数 |
| `contentWidth` | number | 列の並ぶ方向 (縦書きでは上下) の総量。`stride × columnCount` |
| `hasBoundaries` | boolean | 列境界を導出できるか (`stride > 0` かつ `columnCount > 0`) |
| `boundaries` | null | 下記参照。現状はつねに `null` |
| `generation` | number | レイアウト世代。値が変わっていなければ再計算は不要 |
| `lines` | Array | 行ごとの実測値 (下記) |

### 列の境界

**`boundaries` は現状つねに `null` です。** CSS の段組みは構造上つねに等間隔
(同じ列幅 + 同じ列間) なので、配列を持つ必要がありません。境界は割り算で
出せます。

```js
// n 番目 (0 起点、上から) の列の上端。段組みの要素の上端からの距離
const columnTop = n => m.stride * n;
```

以前のこの頁では、列が右から左へ並ぶとして `originX - stride * n` を列の右端としていましたが、
1.2.8 で測ると列は上下に積まれています。列 0・1・2 の最初の行はどれも `blockOffset` 573 で、
各列の最初の文字の上端は要素の上端から 0・211・422 px でした (`stride` は 211)。

将来 `column-span` などで不等間隔が生じる形を扱うことになれば、そのときに
実測の配列を載せます。**`hasBoundaries` を見てから使ってください。**

### `lines` の各要素

| 名前 | 型 | 意味 |
|---|---|---|
| `inlineSize` | number | **その行が実際に占めた量**。使える幅ではありません |
| `blockOffset` | number | 行の送り方向の位置 (縦書きでは X) |
| `columnIndex` | number | その行が属する列。**エンジンの事実値**で、座標比較の結果ではありません |
| `hasHanging` | boolean | 行末にぶら下げがあるか。**量は残らない**ので真偽値だけです |

`inlineSize` が「占めた量」であることが要点です。行が容量まで詰まっているか
どうかは、これと `contentWidth` を比べれば分かります。

## 実際の値

出荷物で実測した例です (2026-12-22 採取、BlinkGTK 1.2.8・Chromium 159.0.8154.58)。ウィンドウは 900x640 です。
`<html style="writing-mode: vertical-rl">` の中の要素に `column-width: 11em`、`column-gap: 2em`、
`font: 16px/1.75 serif` を指定し、本文は 4,140 文字です。値は本文・フォント・ウィンドウの大きさで変わるので、
実際の値は下の API で実行時に取得してください。

```json
{
  "stride": 211,
  "originX": 601,
  "columnCount": 18,
  "lineCount": 378,
  "contentWidth": 3798,
  "hasBoundaries": true,
  "boundaries": null,
  "generation": 2,
  "lines": [
    { "inlineSize": 176, "blockOffset": 573, "columnIndex": 0, "hasHanging": false },
    { "inlineSize": 176, "blockOffset": 545, "columnIndex": 0, "hasHanging": false }
  ]
}
```

読み方: 列は 18、送り幅 211px で、上から下へ積まれています。行は 378 行あり、最初の 2 行は
どちらも 1 列目 (`columnIndex: 0`) で、X は 573 と 545 (行送り 28px)。どちらも 176px (11em) を占めています。

## 気をつけること

- **レイアウトを起こしません。** 確定済みの結果を読むだけです。呼んでも
  再レイアウトは走りませんが、逆に**まだレイアウトされていない要素では
  `null` が返ります**。読み込み直後は 1 フレーム待ってから呼んでください
- **`generation` で無駄な再計算を避けられます。** 前回と同じなら版面は
  変わっていません
- 座標はページの拡大率を掛ける前の値です。画面上の位置と比べるときは
  `window.devicePixelRatio` ではなく、ページの zoom を考慮してください

## 関連

- [C API リファレンス](./c-api-reference-ja.md) — `blink_web_view_execute_javascript()`
- [環境変数](./environment-variables-ja.md)
