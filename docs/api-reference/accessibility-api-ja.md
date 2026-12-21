# BlinkGTK アクセシビリティ API リファレンス

**バージョン**: 1.2.8-build4
**最終更新**: 2026-11-26
**言語**: 日本語 |

[English](./accessibility-api-en.md)

---

## このページについて

スクリーンリーダ (Orca など) が Web ページの中身を読めるようにする API です。
BlinkGTK は、ページの構造 (見出し・段落・リンク・ボタンなど) を AT-SPI に出します。
支援技術はそれを読んで、読み上げや点字表示に使います。

**1.2.8 から使えます。**

### 何もしなくても有効になる場合

次のどちらかに当てはまれば、アプリが何もしなくても有効になります。

- スクリーンリーダが動いている (アプリの起動の後に起動した場合も含む)
- 環境変数 `BLINKGTK_A11Y=1` が付いている ([環境変数リファレンス](./environment-variables-ja.md))

既定で常に有効にしていないのは、有効にすると、すべてのページでアクセシビリティの情報を作る費用がかかるためです。

### この API を使う場面

- アプリの設定画面に「アクセシビリティを有効にする」のような項目を置きたい
- スクリーンリーダが動いているかどうかに関係なく、ページの構造を AT-SPI に出したい (支援技術の動作を試験するツールから読む場合など)
- 今アクセシビリティが有効かどうかを、アプリの画面に出したい

## 使い方

```c
/* blink_gtk_init() より前でも後でも呼べる */
blink_gtk_set_accessibility_enabled(TRUE);

if (!blink_gtk_init(&argc, &argv))
  return 1;

/* … ウィンドウと BlinkWebView を作る … */

/* 今、有効かを調べる (プロセス全体) */
if (blink_gtk_get_accessibility_enabled())
  g_print("アクセシビリティは有効です\n");

/* 表示中のページについて調べる */
if (blink_web_view_get_accessibility_enabled(BLINK_WEB_VIEW(view)))
  g_print("このページの構造は支援技術から読めます\n");

/* アプリの要求を取り下げる */
blink_gtk_set_accessibility_enabled(FALSE);
```

## 関数

### `blink_gtk_set_accessibility_enabled()`

```c
void blink_gtk_set_accessibility_enabled(gboolean enabled);
```

`TRUE` で、このプロセスのすべての `BlinkWebView` について、ページの構造を作って AT-SPI に出すよう求めます。スクリーンリーダが動いていなくても出ます。

- `blink_gtk_init()` より前に呼ぶと、起動のときから有効になります (`BLINKGTK_A11Y=1` と同じ効果)
- `blink_gtk_init()` の後に呼ぶと、開いているページにすぐ反映されます
- `FALSE` は、**この API で出した要求だけ**を取り下げます。`BLINKGTK_A11Y=1` が付いている間や、スクリーンリーダが動いている間は、有効のままです
- メインスレッド (GTK のスレッド) から呼んでください

### `blink_gtk_get_accessibility_enabled()`

```c
gboolean blink_gtk_get_accessibility_enabled(void);
```

このプロセスで、今アクセシビリティが有効かを返します。有効になった理由 (この API・`BLINKGTK_A11Y=1`・スクリーンリーダの検知) は問いません。

`blink_gtk_init()` より前に呼ぶと、起動のときに有効になるか (この API で `TRUE` にしたか、`BLINKGTK_A11Y=1` が付いているか) を返します。

### `blink_web_view_get_accessibility_enabled()`

```c
gboolean blink_web_view_get_accessibility_enabled(BlinkWebView *web_view);
```

`web_view` に表示しているページについて、構造が作られているかを返します。最初のページを読み込む前は `FALSE` です。

## 支援技術からの見え方

ページの構造は、アプリのウィンドウの木の中に出ます (ウィンドウ → ページ → 見出し・段落・リンク・ボタン)。スクリーンリーダが動いているときは、それに加えて、ページがアプリの直下にも出ます。

## 確かめたこと・確かめていないこと

**確かめたこと (2026-11-26、Fedora 45、at-spi2-core 2.62.1、仮想の表示)**

- 呼ばないとき: プロセス・ページとも無効のまま (常に有効にはなっていない)
- `blink_gtk_init()` の前に `TRUE`: 起動の後、プロセス・ページとも有効。`FALSE` で無効、`TRUE` で再び有効
- ページを読み込んだ後に `TRUE`: その場で有効になる
- `TRUE` のとき、スクリーンリーダが動いていなくても、ページの見出しの文字列が AT-SPI から読める
- `BLINKGTK_A11Y=1` が付いているときは、`FALSE` の後も有効のまま

この確認は、リリースの前に毎回、自動の検査で行っています。

**確かめていないこと**

- Orca に実際に読み上げさせた結果。AT-SPI に出ている内容までは確かめていますが、Orca の音声出力は確かめていません
- ルビ (`<ruby>`)・縦書きの頁の読み上げ
- 一度スクリーンリーダなどがページの構造を読んだ後に `FALSE` にした場合。Chromium は、支援技術が使った分の設定を持ち続けることがあり、その場合は `FALSE` の後も有効のままになることがあります
