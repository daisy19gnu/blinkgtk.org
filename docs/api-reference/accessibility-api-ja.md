# BlinkGTK アクセシビリティ API リファレンス

**バージョン**: 1.2.8-build5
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

**Orca で読み上げて確かめたこと (2026-12-23、Fedora 45、GNOME、Orca 51.2、1.2.8-build4 で実測)**

- 頁を開くと、Orca は頁の題名を読みます。見出しは「見出しの文字列」「見出し 1」のように、文字列と見出しの段を読み、続けて段落を読みます
- 縦書き (`writing-mode: vertical-rl`) の頁も、横書きと同じ順で見出しと段落を読みます
- ルビは親文字だけを読みます (「漢字を読みます。」)。ルビの文字 (`<rt>`) は AT-SPI に出ていません。同じ頁を Chromium 159 で開いても同じ形で、上流の Chromium の出し方です
- Orca は BlinkGTK のアプリを、ブラウザではない Chromium 系のアプリ (Electron のアプリなど) と同じに扱います。そのため、頁に入ると固定のフォーカスモード (「Focus mode is sticky」) になります。Chromium のブラウザでは閲覧モード (「Browse mode」) になります。固定のフォーカスモードでは、矢印キーで読み進める・H キーで見出しへ移るといった閲覧モードの操作が使えません。Orca の閲覧モードとフォーカスモードの切り替えのキー (既定は Orca キー + A) で、閲覧モードに移れます。また、Orca の設定の「Automatic sticky focus mode for web applications」(日本語の表示では訳された名前) を外すと、この自動の切り替えは起きません
- 日本語を読ませるには、音声合成に日本語の声が要ります。Fedora の標準の espeak-ng では漢字を読めないため、確認には OpenJTalk を speech-dispatcher に組み込んで使いました

**確かめていないこと**
- 一度スクリーンリーダなどがページの構造を読んだ後に `FALSE` にした場合。Chromium は、支援技術が使った分の設定を持ち続けることがあり、その場合は `FALSE` の後も有効のままになることがあります
