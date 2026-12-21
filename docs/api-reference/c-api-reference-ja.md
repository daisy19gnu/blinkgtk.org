# BlinkGTK C API リファレンス（日本語版）

**作成者**: BlinkGTK Development Team
**作成日**: 2026-03-07
**対象バージョン**: BlinkGTK v1.1.0 以降
**更新履歴**:
- 全関数索引 (機械生成・90 種) と機能別ページへの分冊化。陳腐化注記を撤去 (2026-07-30)
- 新API追加（load_html, Getter群, 非同期スクリーンショット, load-failedシグナル, NULLガード, スレッド安全性ポリシー, deprecated API整理）
- 初版作成（入力イベントAPI追加）

---

> **このページの位置づけ（2026-07-30 更新）**
>
> スレッド安全性・NULL ガード・メモリ管理などの**共通ポリシー**と、公開ヘッダの
> **全関数索引**（ヘッダから機械生成）をまとめたページです。
> 個々の API の使い方と完全なコード例は[機能別のページ](./00-index-ja.md)に、
> 目的から関数を探すには[逆引きリファレンス](./howto-index-ja.md)にあります。
> 記載されている API が配布物のヘッダと共有ライブラリに実在することは機械検証されています。

---

## 概要

BlinkGTK の C API は `blink_gtk/blink_gtk.h` で定義されています。
WebKitGTK と同様の設計思想で、C 言語から直接使用できる API を提供します。

### スレッド安全性ポリシー
全ての BlinkGTK 公開 API 関数は **GTK メインスレッドからのみ呼び出し可能** です。
ワーカースレッドやバックグラウンドスレッドから呼び出した場合の動作は未定義です。
GTK メインスレッド外から操作を行う必要がある場合は `g_idle_add()` を使用して
メインスレッドにディスパッチしてください。

```c
/* ワーカースレッドからの安全な呼び出し例 */
static gboolean load_on_main_thread(gpointer data) {
    const char* uri = (const char*)data;
    blink_web_view_load_uri(BLINK_WEB_VIEW(g_web_view), uri);
    return G_SOURCE_REMOVE;
}

/* ワーカースレッド内 */
g_idle_add(load_on_main_thread, "https://example.com");
```

### NULL ガードポリシー
v1.1.0 以降、全ての公開 API 関数は `g_return_if_fail()` / `g_return_val_if_fail()` による
NULL チェックを行います。NULL ポインタを渡した場合、GLib の警告メッセージが出力され、
関数は安全にリターンします（クラッシュしません）。

```c
/* NULL を渡した場合の動作 */
blink_web_view_load_uri(BLINK_WEB_VIEW(NULL), "https://example.com");
/* 出力: (process:PID): BlinkGTK-CRITICAL **: blink_web_view_load_uri: assertion 'web_view != NULL' failed */
```

インクルードパスの設定:

```bash
pkg-config --cflags blinkgtk-0.1
```

```c
#include <blink_gtk/blink_gtk.h>
```

---

## 型定義

### BlinkWebView

```c
G_DECLARE_FINAL_TYPE(BlinkWebView, blink_web_view, BLINK, WEB_VIEW, GtkWidget)
```

GtkWidget を継承した GObject の型です。BlinkGTK の中心となる型で、Blink エンジンで Web のページを表示するウィジェットです。`GtkWidget*` から `BLINK_WEB_VIEW()` で型を変えて使います。`GtkWidget` の別名 (typedef) ではありません。

---

### BlinkLoadEvent

```c
typedef enum {
  BLINK_LOAD_STARTED    = 0,  /* load_uri() / load_html() を呼んだとき */
  BLINK_LOAD_COMMITTED  = 1,  /* 表示するページが決まったとき */
  BLINK_LOAD_FINISHED   = 2,  /* メインフレームの読み込みが終わったとき */
  BLINK_LOAD_REDIRECTED = 3   /* 予約。今の版では来ない */
} BlinkLoadEvent;
```

値は定数の名前で比べてください。過去の版では並びが違ったので、数字で比べると誤ります。各値がいつ来るかは [シグナル API](./signals-api-ja.md#各値の実際の意味) にあります。

---

### BlinkLoadError

```c
typedef enum {
  BLINK_LOAD_ERROR_NETWORK,      /* ネットワークエラー */
  BLINK_LOAD_ERROR_CANCELLED,    /* キャンセルされた */
  BLINK_LOAD_ERROR_INVALID_URL   /* 無効なURL */
} BlinkLoadError;
```

---

## 初期化・終了 API

### blink_gtk_init(&argc, &argv)

```c
gboolean blink_gtk_init(int* argc, char*** argv);
```

BlinkGTK を初期化します。ウィジェット作成前に必ず呼ぶ必要があります。

| パラメータ | 型 | 説明 |
|-----------|-----|------|
| `argc` | `int*` | `main()` の `argc` のアドレス（NULL 可） |
| `argv` | `char***` | `main()` の `argv` のアドレス（NULL 可） |

**戻り値**: 初期化成功なら `TRUE`、失敗なら `FALSE`

**スレッド安全性**: メインスレッドからのみ呼び出し可能。

**使用例**:

```c
int main(int argc, char* argv[]) {
    if (!blink_gtk_init(&argc, &argv)) {
        g_critical("BlinkGTK initialization failed");
        return 1;
    }
    /* ... */
}
```

---

### blink_gtk_init_with_sandbox()

```c
gboolean blink_gtk_init_with_sandbox(int* argc, char*** argv, void* sandbox_info);
```

`blink_gtk_init()` と同じ初期化に、OS のサンドボックスの情報を添えて渡します。Linux・Windows で同じコードを書くときに使います (1.2.2 から)。

| パラメータ | 型 | 説明 |
|-----------|-----|------|
| `argc` | `int*` | `blink_gtk_init()` と同じ |
| `argv` | `char***` | `blink_gtk_init()` と同じ |
| `sandbox_info` | `void*` | Windows では `blink_gtk_sandbox_init()` が返した値。Linux では `NULL` |

**戻り値**: 初期化に成功すれば `TRUE`、失敗すれば `FALSE`

| 版 | 対応 |
|---|---|
| Linux | 対応 (1.2.2 から)。`sandbox_info` には `NULL` を渡します。サンドボックスはライブラリの中で扱われ、`blink_gtk_init()` と同じに動きます |
| Windows | 対応。`blink_gtk_sandbox_init()` の値を渡します。この関数は devel の ZIP の静的ライブラリ `blinkgtk_sandbox` にあり、アプリの実行ファイルにリンクします (詳しくは BlinkGTK for Windows の文書) |
| macOS | 準備中 |

`blink_gtk_sandbox_init()` は Linux のライブラリには入っていません。Linux で呼ぶとリンクできないので、両方で使うコードでは `#ifdef G_OS_WIN32` で囲みます。

```c
#ifdef G_OS_WIN32
    void* sandbox = blink_gtk_sandbox_init();
#else
    void* sandbox = NULL;
#endif
    if (!blink_gtk_init_with_sandbox(&argc, &argv, sandbox)) {
        return 1;
    }
```

---

### blink_gtk_run_main_loop()

```c
int blink_gtk_run_main_loop(void);
```

Chromium のメインループを開始します。`blink_gtk_quit_main_loop()` が呼ばれるまでブロックします。

**戻り値**: 終了コード（通常 0）

**注意**: GTK の `g_application_run()` ではなく Chromium の `base::RunLoop` を使用しています。

---

### blink_gtk_quit_main_loop()

```c
void blink_gtk_quit_main_loop(void);
```

`blink_gtk_run_main_loop()` で開始したメインループを終了します。

---

### blink_gtk_shutdown()

```c
void blink_gtk_shutdown(void);
```

BlinkGTK をシャットダウンします。アプリケーション終了時に呼び出します。

子プロセスを終わらせてから戻ります。1.2.8 で、ウィンドウを閉じて `blink_gtk_application_run()` が戻った後にこの関数を呼び、子プロセスも含めてプロセスが残らないことを確かめています。

### blink_gtk_is_sandboxed()

```c
int blink_gtk_is_sandboxed(void);
```

Chromium の sandbox が**実際に有効になっているか**を返します
(`1` = 有効 / `0` = 無効)。設定値ではなく**実測**です。

**信頼できないコンテンツを読ませる前に、この値を確認してください。**
`0` のときは、renderer が乗っ取られた場合にプロセス境界で被害を止められません。
遠隔のページを開く、利用者が持ち込んだ文書を開く、といった用途では、
`0` なら読み込まない・警告する、といった判断が要ります。

`0` になる主な場合:

- 起動時に `--no-sandbox` を渡した (または `BLINKGTK_NO_SANDBOX=1`)
- 実行環境が user namespace を許していない (一部のコンテナ等)。
  この場合エンジンは起動できるように `--no-sandbox` を補います

**`blink_gtk_init()` より前に呼ぶと `0` を返します** (まだ決まっていないため)。
判定は `blink_gtk_init()` の中で行われます。

```c
if (!blink_gtk_init(&argc, &argv)) { return 1; }

if (!blink_gtk_is_sandboxed()) {
    g_warning("sandbox が無効です。信頼できない内容は開かないでください");
    /* 遠隔の URL を開かない、等の判断をここで行う */
}
```

Since: 1.2.0

---

## BlinkWebView 作成 API

### blink_web_view_new()

```c
BlinkWebView* blink_web_view_new(void);
```

新しい BlinkWebView ウィジェットを作成します。

**戻り値**: 新しい BlinkWebView ウィジェット（所有権あり）

**戻り値が NULL の場合**: `blink_gtk_init(&argc, &argv)` が呼ばれていないか、初期化に失敗しています。

**使用例**:

```c
BlinkWebView* web_view = BLINK_WEB_VIEW(blink_web_view_new());
if (!web_view) {
    g_critical("Failed to create BlinkWebView");
    blink_gtk_shutdown();
    return 1;
}
g_object_ref_sink(web_view);  /* floating reference を所有権に変換 */
```

---

## ナビゲーション API

### blink_web_view_load_uri()

```c
void blink_web_view_load_uri(BlinkWebView* web_view, const char* uri);
```

指定した URI を BlinkWebView にロードします。

| パラメータ | 型 | 説明 |
|-----------|-----|------|
| `web_view` | `BlinkWebView*` | 対象の BlinkWebView |
| `uri` | `const char*` | ロードする URI 文字列 |

**対応 URI スキーム**:
- `https://` / `http://` — 通常の Web ページ
- `file://` — ローカルファイル

**インライン HTML の読み込み**:

インライン HTML を表示する場合は `blink_web_view_load_html()` を使用してください
（data:URL→load_html()移行）。

```c
blink_web_view_load_uri(BLINK_WEB_VIEW(web_view), "https://www.google.com");

/* data:URL→load_html()移行 — インライン HTML は load_html() を使用 */
blink_web_view_load_html(BLINK_WEB_VIEW(web_view),
    "<!DOCTYPE html><html><body style='margin:0'>"
    "<div style='display:block;background:#0000ff;width:800px;height:200px'>BLUE</div>"
    "</body></html>", NULL);
```

**注意**: `blink_web_view_load_html()` ではプレーン HTML をそのまま渡せるため、
`data:` URL のエンコーディング（`%23` 等）は不要です。`#ffe` 等の CSS 色指定もそのまま使用可能です。
DOCTYPE を含めてください。ないと quirks モードになり、div がインライン要素として扱われます。

---

### blink_web_view_load_html()

```c
void blink_web_view_load_html(BlinkWebView* web_view,
                              const char* html,
                              const char* base_uri);
```

**1.0.0 から** -- HTML 文字列を直接読み込みます。WebKitGTK の
`webkit_web_view_load_html()` と互換性のある API です。

| パラメータ | 型 | 説明 |
|-----------|-----|------|
| `web_view` | `BlinkWebView*` | 対象の BlinkWebView |
| `html` | `const char*` | ロードする HTML 文字列 |
| `base_uri` | `const char*` | 相対 URL の解決に使用するベース URI（NULL 可） |

`base_uri` が NULL の場合、`about:blank` がベース URI として使用されます。

**使用例**:

```c
/* 基本的な使用 */
blink_web_view_load_html(BLINK_WEB_VIEW(web_view),
    "<!DOCTYPE html><html><body><h1>Hello</h1></body></html>",
    NULL);

/* ベース URI を指定して相対パスの画像を解決 */
blink_web_view_load_html(BLINK_WEB_VIEW(web_view),
    "<!DOCTYPE html><html><body><img src='logo.png'></body></html>",
    "https://example.com/");
```

**blink_web_view_load_uri() との違い**:

| API | 用途 |
|-----|------|
| `blink_web_view_load_uri()` | URL を指定してネットワーク経由でページを読み込む |
| `blink_web_view_load_html()` | HTML 文字列を直接レンダリングする（ネットワーク不要） |

---

### blink_web_view_go_back()

```c
void blink_web_view_go_back(BlinkWebView* web_view);
```

履歴の前のページに戻ります。

---

### blink_web_view_go_forward()

```c
void blink_web_view_go_forward(BlinkWebView* web_view);
```

履歴の次のページに進みます。

---

### blink_web_view_reload()

```c
void blink_web_view_reload(BlinkWebView* web_view);
```

現在のページをリロードします。

---

### blink_web_view_stop()

```c
void blink_web_view_stop(BlinkWebView* web_view);
```

進行中のロードを停止します。

---

### blink_web_view_can_go_back()

```c
gboolean blink_web_view_can_go_back(BlinkWebView* web_view);
```

**戻り値**: 履歴に前のページがあれば `TRUE`

---

### blink_web_view_can_go_forward()

```c
gboolean blink_web_view_can_go_forward(BlinkWebView* web_view);
```

**戻り値**: 履歴に次のページがあれば `TRUE`

---

## コンテンツ情報 API

### blink_web_view_get_uri()

```c
const char* blink_web_view_get_uri(BlinkWebView* web_view);
```

**戻り値**: 現在アクティブな URI（転送なし、NULL の場合あり）

---

### blink_web_view_get_title()

```c
const char* blink_web_view_get_title(BlinkWebView* web_view);
```

**戻り値**: 現在のページタイトル（転送なし、NULL の場合あり）

---

### blink_web_view_get_estimated_load_progress()

```c
gdouble blink_web_view_get_estimated_load_progress(BlinkWebView* web_view);
```

**戻り値**: ロード進捗（0.0〜1.0、1.0 = 完了）

同じ値をプロパティ `estimated-load-progress` (読み取り専用) でも読めます。値が変わるたびに
`notify::estimated-load-progress` が届きます (v1.2.8 以降。v1.2.7 まではプロパティが登録されておらず、
通知は届きませんでした)。

```c
static void on_progress(GObject* view, GParamSpec* pspec, gpointer user_data) {
    g_print("progress %.0f%%\n", 100.0 * blink_web_view_get_estimated_load_progress(BLINK_WEB_VIEW(view)));
}
g_signal_connect(view, "notify::estimated-load-progress", G_CALLBACK(on_progress), NULL);
```

---

### blink_web_view_is_loading()

```c
gboolean blink_web_view_is_loading(BlinkWebView* web_view);
```

**戻り値**: ロード中なら `TRUE`

---

## WebPreferences Getter API
現在の WebPreferences の設定値を取得する関数です (1.0.0 から)。
対応する Setter API（`blink_web_view_set_javascript_enabled()` 等）と対で使用します。

### blink_web_view_get_javascript_enabled()

```c
gboolean blink_web_view_get_javascript_enabled(BlinkWebView* web_view);
```

**戻り値**: JavaScript が有効なら `TRUE`、無効なら `FALSE`

---

### blink_web_view_get_images_enabled()

```c
gboolean blink_web_view_get_images_enabled(BlinkWebView* web_view);
```

**戻り値**: 画像の読み込みが有効なら `TRUE`、無効なら `FALSE`

---

### blink_web_view_get_local_storage_enabled()

```c
gboolean blink_web_view_get_local_storage_enabled(BlinkWebView* web_view);
```

**戻り値**: localStorage が有効なら `TRUE`、無効なら `FALSE`

---

### blink_web_view_get_default_font_size()

```c
int blink_web_view_get_default_font_size(BlinkWebView* web_view);
```

**戻り値**: デフォルトフォントサイズ（ピクセル単位、通常 16）

---

### blink_web_view_get_default_encoding()

```c
const char* blink_web_view_get_default_encoding(BlinkWebView* web_view);
```

**戻り値**: デフォルト文字エンコーディング文字列（例: `"UTF-8"`）。戻り値は内部バッファへのポインタであり、呼び出し元で `g_free()` しないでください。

**使用例**:

```c
/* 現在の設定を表示 */
printf("JavaScript: %s\n",
       blink_web_view_get_javascript_enabled(BLINK_WEB_VIEW(view)) ? "enabled" : "disabled");
printf("Images: %s\n",
       blink_web_view_get_images_enabled(BLINK_WEB_VIEW(view)) ? "enabled" : "disabled");
printf("LocalStorage: %s\n",
       blink_web_view_get_local_storage_enabled(BLINK_WEB_VIEW(view)) ? "enabled" : "disabled");
printf("Font size: %d\n",
       blink_web_view_get_default_font_size(BLINK_WEB_VIEW(view)));
printf("Encoding: %s\n",
       blink_web_view_get_default_encoding(BLINK_WEB_VIEW(view)));
```

---

## スクリーンショット API

### blink_web_view_capture_screenshot()

```c
gboolean blink_web_view_capture_screenshot(BlinkWebView* web_view,
                                           const char* filename);
```

現在のレンダリングフレームを PNG 形式で保存します。

| パラメータ | 型 | 説明 |
|-----------|-----|------|
| `web_view` | `BlinkWebView*` | 対象の BlinkWebView |
| `filename` | `const char*` | 保存先のファイルパス（`.png` 拡張子推奨） |

**戻り値**: キャプチャ開始に成功したら `TRUE`

**注意**: 非同期処理です。ファイルが書き込まれるまでに時間がかかる場合があります。

**推奨タイミング**: ナビゲーション完了後 30 秒以上待機してからキャプチャしてください。
Renderer 初期化に約 25 秒かかります。

**使用例**:

```c
/* 30秒後にスクリーンショット撮影 */
static gboolean take_screenshot(gpointer data) {
    BlinkWebView* view = (BlinkWebView*)data;
    blink_web_view_capture_screenshot(BLINK_WEB_VIEW(view), "/tmp/blinkgtk_screenshot.png");
    return G_SOURCE_REMOVE;
}
g_timeout_add_seconds(30, take_screenshot, web_view);
```

---

### blink_web_view_capture_screenshot_async()

```c
typedef void (*BlinkScreenshotCallback)(gboolean success,
                                        const char* filename,
                                        gpointer user_data);

void blink_web_view_capture_screenshot_async(BlinkWebView* web_view,
                                             const char* filename,
                                             BlinkScreenshotCallback callback,
                                             gpointer user_data);
```

**1.0.0 から** -- 非同期スクリーンショットをコールバック方式で取得します。
`blink_web_view_capture_screenshot()` の非同期版で、完了時にコールバックが呼ばれます。

| パラメータ | 型 | 説明 |
|-----------|-----|------|
| `web_view` | `BlinkWebView*` | 対象の BlinkWebView |
| `filename` | `const char*` | 保存先のファイルパス（`.png` 拡張子推奨） |
| `callback` | `BlinkScreenshotCallback` | 完了時に呼ばれるコールバック関数 |
| `user_data` | `gpointer` | コールバックに渡すユーザーデータ |

**コールバックのパラメータ**:

| パラメータ | 型 | 説明 |
|-----------|-----|------|
| `success` | `gboolean` | 保存成功なら `TRUE` |
| `filename` | `const char*` | 保存先のファイルパス |
| `user_data` | `gpointer` | `blink_web_view_capture_screenshot_async()` に渡した user_data |

**使用例**:

```c
static void on_screenshot_done(gboolean success,
                               const char* filename,
                               gpointer user_data) {
    if (success) {
        printf("Screenshot saved: %s\n", filename);
    } else {
        printf("Screenshot failed: %s\n", filename);
    }
}

blink_web_view_capture_screenshot_async(BLINK_WEB_VIEW(web_view),
                                        "/tmp/blinkgtk_async.png",
                                        on_screenshot_done,
                                        NULL);
```

---

## テスト・デバッグ API

### blink_web_view_inject_test_input()

```c
void blink_web_view_inject_test_input(BlinkWebView* web_view,
                                      double mouse_x,
                                      double mouse_y);
```

**1.0.0 から** — テスト用の入力イベントを Renderer に直接インジェクトします。

マウスクリック（左ボタン Down/Up）と キーボードイベント（'A' Down/Up）を
`ForwardMouseEvent()` / `ForwardKeyboardEvent()` 経由で Renderer に送信します。

| パラメータ | 型 | 説明 |
|-----------|-----|------|
| `web_view` | `BlinkWebView*` | 対象の BlinkWebView |
| `mouse_x` | `double` | マウスクリックの X 座標（ピクセル） |
| `mouse_y` | `double` | マウスクリックの Y 座標（ピクセル） |

**注意**: このAPIはデバッグ・テスト専用です。GTK ジェスチャイベントパイプラインを
バイパスして Chromium の入力ルーティングを直接テストします。

**使用例**:

```c
/* ページロード後 10 秒で入力テスト */
static gboolean test_input(gpointer data) {
    BlinkWebView* view = (BlinkWebView*)data;
    /* (400, 100) にマウスクリック + キー 'A' 送信 */
    blink_web_view_inject_test_input(BLINK_WEB_VIEW(view), 400.0, 100.0);
    return G_SOURCE_REMOVE;
}
g_timeout_add_seconds(10, test_input, web_view);
```

### blink_gtk_trace_mark()

```c
void blink_gtk_trace_mark(const char* name);
```

**v1.2.3 以降** — トレースに目印を打ちます。「読み込み完了から静止まで」のように、
測りたい区間の両端で呼ぶと、トレースをその時刻で切れます。

- カテゴリは `blink.user_timing` (Web の `performance.mark()` と同じ場所) です。
  捕まえるには起動時にカテゴリを足します
- **イベント名が `name` そのもの**になり、引数 `name` にも同じ名前が入ります。
  トレースの設定で動的なイベント名を伏せている場合は、イベント名が固定の
  `blink_gtk_trace_mark` になり、名前は引数 `name` にだけ入ります
- 名前は複製されるので、呼び出し側で保持する必要はありません
- カテゴリを足していなければ何もしません。`blink_gtk_init()` より前に呼んでも
  落ちませんが、記録されません

**使用例**:

```c
/* 起動: --trace-startup=toplevel,blink.user_timing
 *       --trace-startup-format=json --trace-startup-file=/tmp/t.json */
blink_gtk_trace_mark("workload_ready");
/* ... 測りたい区間 ... */
blink_gtk_trace_mark("idle_static_ready");
```

### blink_gtk_set_update_check()

```c
void blink_gtk_set_update_check(gboolean enabled);
```

**v1.2.4 以降** — 新しい版が出ていたら、ログに英語と日本語の 2 行で知らせます。
**既定はオフです。** BlinkGTK は他の製品に組み込まれるため、アプリが明示したときだけ
外へ確かめに行きます。

- **`blink_gtk_init()` より前に呼んでください。** 後から呼んでも反映されません
- オンのとき、起動の 5 秒後に 1 回、配布のリポジトリの版の一覧 (GitHub の API) を
  読みます。添付ファイルは取得しません。確かめるのは 1 日 1 回までです
- 通信できないときは何も案内せず、起動も待たせません
- 利用者が `BLINKGTK_UPDATE_CHECK=0` を設定していれば、この関数でオンにしても
  確かめません (利用者の指定が優先)。詳しくは
  [環境変数リファレンス](./environment-variables-ja.md) を参照

**使用例**:

```c
blink_gtk_set_update_check(TRUE);   /* blink_gtk_init() の前 */
blink_gtk_init(&argc, &argv);
/* ログの例:
 * [BlinkGTK update] A newer version is available: ... */
```

### blink_gtk_has_typesetting_feature()

```c
gboolean blink_gtk_has_typesetting_feature(const char* name);
```

**v1.2.4 以降** — 組版の機能がこのライブラリに入っているかを返します。
`CSS.supports()` や計算値は、プロパティを受け付けるだけで組版が入っていない版でも
true や値を返すことがあるので、組版が入ったかの判定にはこの関数を使ってください。

- **`blink_gtk_init()` より前でも呼べます**
- いま知っている名前は `"hanging-punctuation:allow-end"` (行末の句点・読点のぶら下げ。既定で有効)
- 知らない名前、空の文字列、`NULL` には `FALSE` を返します
- 組版が入っているかを答える関数です。利用者が `--disable-blink-features=CSSHangingPunctuation`
  で無効にしたかどうかは反映しません
- 上流の Chromium の実装に切り替わった後も、同じ名前で判定できます

**使用例**:

```c
if (blink_gtk_has_typesetting_feature("hanging-punctuation:allow-end")) {
  /* 本文に hanging-punctuation: allow-end を指定する */
}
```

---

## シグナル

BlinkWebView は GObject シグナルを使用して非同期イベントを通知します。
`g_signal_connect()` で接続してください。

### "load-changed" シグナル

```c
void on_load_changed(BlinkWebView* web_view,
                     BlinkLoadEvent load_event,
                     gpointer user_data);
```

ロード状態が変化したときに発火します。`load_event` で状態を判定できます。

---

### "title-changed" シグナル

```c
void on_title_changed(BlinkWebView* web_view,
                      gpointer user_data);
```

ページのタイトルが変わったときに発火します。タイトルは引数では渡りません。ハンドラの中で `blink_web_view_get_title()` で読みます。

---

### "uri-changed" シグナル

```c
void on_uri_changed(BlinkWebView* web_view,
                    gpointer user_data);
```

表示する URL が変わったときに発火します。URL は引数では渡りません。ハンドラの中で `blink_web_view_get_uri()` で読みます。

---

### "load-failed" シグナル
```c
void on_load_failed(BlinkWebView* web_view,
                    int error_code,
                    const char* failing_uri,
                    gpointer user_data);
```

**1.0.0 から** -- ページの読み込みが、ページを表示しないまま終わったときに発火します。いつ来るかは [シグナル API の load-failed の節](./signals-api-ja.md#load-failed) にあります。

| パラメータ | 型 | 説明 |
|-----------|-----|------|
| `web_view` | `BlinkWebView*` | 対象の BlinkWebView |
| `error_code` | `int` | エラーコード（`BlinkLoadError` の値） |
| `failing_uri` | `const char*` | ロードに失敗した URI |
| `user_data` | `gpointer` | `g_signal_connect()` で渡したユーザーデータ |

**使用例**:

```c
static void on_load_failed(BlinkWebView* view,
                           int error_code,
                           const char* failing_uri,
                           gpointer user_data) {
    fprintf(stderr, "Load failed: error=%d uri=%s\n", error_code, failing_uri);
}

g_signal_connect(web_view, "load-failed",
                 G_CALLBACK(on_load_failed), NULL);
```

---

### blink_gtk_set_gpu_mode()

```c
void blink_gtk_set_gpu_mode(BlinkGpuMode mode);
```

描画経路を選びます。**`blink_gtk_init()` より前に呼んでください。**

経路は `blink_gtk_init()` の中で確定します。GPU プロセスに渡す設定 (そもそも
dmabuf を作れるかどうか) がそこで決まるため、**後から変えることはできません。**
初期化の後に呼んだ場合は警告を出すだけで、経路は変わりません。

環境変数 `BLINKGTK_GPU_MODE` を起動前に設定するのと同じことです。

```c
blink_gtk_set_gpu_mode(BLINK_GPU_MODE_EGL);   /* init より前 */
if (!blink_gtk_init(&argc, &argv)) { return 1; }

/* 実際に使われている経路を読み返す */
BlinkGpuMode m = blink_web_view_get_gpu_mode(view);
```

**`blink_web_view_new_with_gpu_mode()` は初期化の後に呼ぶことになるため、
経路の選択には使えません** (v1.2.2-build4 まで、黙って別の経路で描いていました)。
指定が反映されない場合は警告が出ます。起動ログの `描画経路=<mode>` でも確かめられます。

## profile (設定の置き場) API

### blink_gtk_get_profile_path()

```c
const char* blink_gtk_get_profile_path(void);
```

エンジンが**実際に採用した** profile の置き場を返します (絶対パス)。

置き場は次の順で決まります。先に決まったものが採られます。

| 順 | 指定 |
|---|---|
| 1 | `--user-data-dir=DIR` (コマンドライン) |
| 2 | `BLINKGTK_PROFILE_DIR` (環境変数) |
| 3 | `~/.blink_gtk` (既定) |

相対パスは受け付けません。実行時の作業ディレクトリで置き場が変わると、
分離したつもりで共有する事故が起きるためです。

`blink_gtk_init()` より前に呼ぶと空文字列を返します。戻り値はエンジンが
所有します。**解放しないでください。**

**`blink_gtk_get_profile_source()` と対で使ってください。** この関数だけでは
「指定が反映されたか」が分かりません。

### blink_gtk_get_profile_source()

```c
const char* blink_gtk_get_profile_source(void);
```

置き場が**何で決まったか**を返します。

| 戻り値 | 意味 |
|---|---|
| `"--user-data-dir"` | コマンドラインの指定が使われた |
| `"BLINKGTK_PROFILE_DIR"` | 環境変数の指定が使われた |
| `"default"` | どちらも指定が無く、既定を使った |
| `"default(fallback)"` | **指定はあったが使えず、既定へ戻した** |
| `"unknown"` | `blink_gtk_init()` より前 |

**`"default(fallback)"` は見逃さないでください。** 置き場を分けたつもりで、
実際には既定を共有している状態です。指定した場所が作れない (権限が無い、
親ディレクトリが存在しない等) ときに起きます。

```c
if (!blink_gtk_init(&argc, &argv)) { return 1; }

const char* path = blink_gtk_get_profile_path();
const char* src  = blink_gtk_get_profile_source();
g_message("profile: %s (%s)", path, src);

if (g_str_equal(src, "default(fallback)")) {
    g_warning("指定した置き場を使えませんでした。既定を共有しています");
}
```

## Cookie API

配布ヘッダ `blink_gtk.h` に実在する 3 関数（2026-07-28 時点で機械照合済）。

### blink_web_view_get_cookies()

```c
typedef void (*BlinkCookieCallback)(const char* cookies, gpointer user_data);

void blink_web_view_get_cookies(BlinkWebView* web_view,
                                const char* url,
                                BlinkCookieCallback callback,
                                gpointer user_data);
```

指定 URL の Cookie を非同期で取得します。`callback` には `"a=1; b=2"` 形式の
文字列が渡されます。

### blink_web_view_set_cookie()

```c
typedef void (*BlinkSetCookieCallback)(gboolean success, gpointer user_data);

void blink_web_view_set_cookie(BlinkWebView* web_view,
                               const char* url,
                               const char* cookie_line,
                               BlinkSetCookieCallback callback,
                               gpointer user_data);
```

`cookie_line` は `Set-Cookie` ヘッダと同じ書式です（例:
`"session=abc123; Path=/; Max-Age=3600"`）。

保存前に妥当性が検証され、**書式を解釈できない場合や Cookie ストアが拒否した
場合は `callback` に `FALSE`** が渡ります。`callback` は `NULL` 可。

```c
static void on_set(gboolean success, gpointer user_data) {
    g_print("cookie: %s\n", success ? "OK" : "rejected");
}

blink_web_view_set_cookie(BLINK_WEB_VIEW(web_view),
                          "https://example.com",
                          "session=abc123; Path=/; Max-Age=3600",
                          on_set, NULL);
```

### blink_web_view_delete_all_cookies()

```c
void blink_web_view_delete_all_cookies(BlinkWebView* web_view);
```

ブラウザコンテキスト内の全 Cookie を削除します。

---

## PDF の書き出し

表示中のページを PDF ファイルに書き出します (1.2.3-build2 以降)。

```c
static void on_pdf(gboolean ok, const char* path, const char* error, gpointer data) {
  if (ok) g_print("書き出しました: %s\n", path);
  else    g_print("書き出せませんでした: %s\n", error ? error : "(理由なし)");
}

static void save_as_a4(BlinkWebView* view) {
  BlinkPdfOptions* o = blink_pdf_options_new();
  blink_pdf_options_set_paper_size(o, 8.27, 11.69);    /* A4 (インチ) */
  blink_pdf_options_set_margins(o, 0.5, 0.5, 0.5, 0.5);
  blink_pdf_options_set_print_background(o, TRUE);
  blink_web_view_print_to_pdf_with_options(view, "/tmp/page.pdf", o, on_pdf, NULL);
  blink_pdf_options_free(o);   /* 呼んだ直後に解放してよい (中で写している) */
}
```

- **callback は、PDF をファイルに書き終えてから呼ばれます。** 作れない・書けないときは
  `FALSE` と理由が渡ります。
- 長さの単位はインチです。指定しなかった項目は既定になります
  (US Letter・縦向き・余白 10 mm・背景なし・全ページ)。
- 横向きにするには `blink_pdf_options_set_landscape(o, TRUE)` を呼びます。
- ページ範囲は `blink_pdf_options_set_page_ranges(o, "1-3,5")` のように指定します。
- `blink_pdf_options_set_prefer_css_page_size(o, TRUE)` にすると、ページの CSS の
  `@page` の大きさを使います。
- `BLINK_CONTENT_POLICY_NO_PRINT` のビューでは書き出さず、`FALSE` を返します。
- ヘッダ・フッタ (日付・URL・ページ番号の行) は出しません。印刷ダイアログもありません。
- 既存の `blink_web_view_print_to_pdf()` も、1.2.3-build2 から実際に PDF を書きます。
  1.2.3-build1 までは、`window.print()` を呼んで直後に成功を返すだけで、ファイルを
  書いていませんでした。
- PDF の書き出しには CUPS のライブラリ (`libcups.so.2`) が要ります (1.2.3-build2 以降)。
  RPM・DEB では依存として入ります。tarball ではインストールガイドの手順で入れてください。

**縦書きのページについて (2026-09-25 に測ったこと)**: 縦組み・ルビ・傍点・縦中横は
PDF でも組まれます。`html` に `writing-mode: vertical-rl` を指定したページは、複数のページに
分けて書き出されます (60 段落の本文が 4 ページに入った)。ただし、**スクロールする容器
(`overflow: auto` など) の中にある本文は、ページに分けられません。** 容器に見えている分だけが
1 ページに入ります。本文を容器に入れて横にスクロールさせる作りのページを PDF にする場合は、
印刷用の CSS (`@media print`) で容器の `overflow` と高さの指定を外してください。

## 廃止予定の API

以下は動作しますが、**新しく書くコードでは使わないでください**。
コンパイル時に警告が出ます。

### blink_web_view_load_url()

`blink_web_view_load_uri()` を使ってください。
`G_DEPRECATED_FOR(blink_web_view_load_uri)` が付いています。

### blink_web_view_get_url()

`blink_web_view_get_uri()` を使ってください。
`G_DEPRECATED_FOR(blink_web_view_get_uri)` が付いています。
戻り値は呼び出し側が `g_free()` で解放します (`get_uri()` の戻り値は解放しません)。

既存のコードは急いで書き換える必要はありません。これらを削除する予定が
立った場合は、事前にリリースノートでお知らせします。

## 完全なサンプルプログラム

```c
#include <blink_gtk/blink_gtk.h>
#include <gtk/gtk.h>
#include <stdio.h>
#include <unistd.h>

static BlinkWebView* g_web_view = NULL;

static gboolean quit_timer(gpointer data) {
    printf("Auto-quit after 45 seconds\n");
    blink_gtk_quit_main_loop();
    return G_SOURCE_REMOVE;
}

static gboolean screenshot_timer(gpointer data) {
    if (g_web_view) {
        blink_web_view_capture_screenshot(BLINK_WEB_VIEW(g_web_view), "/tmp/blinkgtk.png");
        printf("Screenshot captured\n");
    }
    return G_SOURCE_REMOVE;
}

int main(int argc, char* argv[]) {
    /* 初期化 */
    if (!blink_gtk_init(&argc, &argv)) {
        fprintf(stderr, "Failed to initialize BlinkGTK\n");
        return 1;
    }

    /* BlinkWebView 作成 */
    g_web_view = BLINK_WEB_VIEW(blink_web_view_new());
    if (!g_web_view) {
        fprintf(stderr, "Failed to create BlinkWebView\n");
        blink_gtk_shutdown();
        return 1;
    }
    g_object_ref_sink(g_web_view);

    /* data:URL→load_html()移行 — インライン HTML ロード */
    blink_web_view_load_html(BLINK_WEB_VIEW(g_web_view),
        "<!DOCTYPE html><html>"
        "<body style='background:#00ff00'>Hello BlinkGTK</body></html>", NULL);

    /* タイマー設定 */
    g_timeout_add_seconds(30, screenshot_timer, NULL);  /* 30秒後スクリーンショット */
    g_timeout_add_seconds(45, quit_timer, NULL);         /* 45秒後終了 */

    /* メインループ */
    int status = blink_gtk_run_main_loop();

    /* クリーンアップ */
    if (g_web_view) {
        g_object_unref(g_web_view);
        g_web_view = NULL;
    }
    blink_gtk_shutdown();

    return status;
}
```

---

## 環境変数

### BLINKGTK_GPU_MODE

GPU 描画モードを制御する環境変数です。未設定の場合は `software` モードで動作します。

| 値 | 動作 | 用途 |
|----|------|------|
| `software`（デフォルト） | ソフトウェア描画（`--disable-gpu-compositing`） | 仮想環境、ヘッドレス、安定性重視 |
| `swiftshader` | SwiftShader GL エミュレーション | GPU 非搭載環境での GL 利用 |
| `egl` | ネイティブ EGL | 実 GPU 搭載環境での高速描画 |

**使用例**:

```bash
# デフォルト（ソフトウェア描画）
./blinkgtk_browser

# SwiftShader GL エミュレーション
BLINKGTK_GPU_MODE=swiftshader ./blinkgtk_browser

# ネイティブ EGL（実 GPU 必要）
BLINKGTK_GPU_MODE=egl ./blinkgtk_browser
```

**注意**: `egl` モードは実際の GPU ハードウェアが必要です。仮想環境や Weston headless では
`software` または `swiftshader` を使用してください。

---

## 関連ドキュメント

- [blink-web-view-ja.md](./blink-web-view-ja.md) - BlinkWebView ウィジェット詳細
- [navigation-api-ja.md](./navigation-api-ja.md) - ナビゲーション API 詳細
- [signals-api-ja.md](./signals-api-ja.md) - シグナル一覧

---

*このドキュメントは BlinkGTK Development Team が作成・管理しています。*
*最終更新: 2026-03-25*

<!-- FUNCTION-INDEX:BEGIN -->
<!-- ヘッダから自動で生成した索引。手で編集しない -->
## 全関数索引

ヘッダ `blink_gtk.h` の公開関数の完全な一覧です (全 163 種、ヘッダから機械生成)。詳細ページがあるものはリンクし、
本ページで説明しているものは「本ページ」と記します。

| 関数 | 詳細 |
|---|---|
| `blink_web_view_get_type()` | [blink-web-view-ja.md](./blink-web-view-ja.md) |
| `blink_web_view_new_container()` | [01-overview-lifecycle-ja.md](./01-overview-lifecycle-ja.md) |
| `blink_load_event_get_type()` | 内部・実験的 (doc 対象外) |
| `blink_load_error_get_type()` | 内部・実験的 (doc 対象外) |
| `blink_gpu_mode_get_type()` | 内部・実験的 (doc 対象外) |
| `blink_gtk_init()` | [01-overview-lifecycle-ja.md](./01-overview-lifecycle-ja.md) |
| `blink_gtk_sandbox_init()` | 内部・実験的 (doc 対象外) |
| `blink_gtk_init_with_sandbox()` | 内部・実験的 (doc 対象外) |
| `blink_gtk_run_main_loop()` | [01-overview-lifecycle-ja.md](./01-overview-lifecycle-ja.md) |
| `blink_gtk_quit_main_loop()` | [01-overview-lifecycle-ja.md](./01-overview-lifecycle-ja.md) |
| `blink_gtk_application_run()` | 本ページ |
| `blink_gtk_shutdown()` | [01-overview-lifecycle-ja.md](./01-overview-lifecycle-ja.md) |
| `blink_gtk_set_devtools_locale()` | [01-overview-lifecycle-ja.md](./01-overview-lifecycle-ja.md) |
| `blink_gtk_get_devtools_locale()` | [01-overview-lifecycle-ja.md](./01-overview-lifecycle-ja.md) |
| `blink_gtk_set_icu_data_path()` | [01-overview-lifecycle-ja.md](./01-overview-lifecycle-ja.md) |
| `blink_gtk_set_resources_path()` | [01-overview-lifecycle-ja.md](./01-overview-lifecycle-ja.md) |
| `blink_web_view_new()` | [01-overview-lifecycle-ja.md](./01-overview-lifecycle-ja.md) |
| `blink_web_view_new_with_profile()` | [01-overview-lifecycle-ja.md](./01-overview-lifecycle-ja.md) |
| `blink_gtk_set_gpu_mode()` | [01-overview-lifecycle-ja.md](./01-overview-lifecycle-ja.md) |
| `blink_web_view_new_with_gpu_mode()` | [01-overview-lifecycle-ja.md](./01-overview-lifecycle-ja.md) |
| `blink_web_view_get_gpu_mode()` | [01-overview-lifecycle-ja.md](./01-overview-lifecycle-ja.md) |
| `blink_web_view_load_uri()` | [01-overview-lifecycle-ja.md](./01-overview-lifecycle-ja.md) |
| `blink_web_view_attach_to_external_surface()` | 内部・実験的 (doc 対象外) |
| `blink_web_view_load_html()` | [01-overview-lifecycle-ja.md](./01-overview-lifecycle-ja.md) |
| `blink_web_view_set_gl_widget()` | 内部・実験的 (doc 対象外) |
| `blink_web_view_get_uri()` | [01-overview-lifecycle-ja.md](./01-overview-lifecycle-ja.md) |
| `blink_web_view_get_title()` | [01-overview-lifecycle-ja.md](./01-overview-lifecycle-ja.md) |
| `blink_web_view_go_back()` | [navigation-api-ja.md](./navigation-api-ja.md) |
| `blink_web_view_go_forward()` | [navigation-api-ja.md](./navigation-api-ja.md) |
| `blink_web_view_reload()` | [navigation-api-ja.md](./navigation-api-ja.md) |
| `blink_web_view_stop()` | [navigation-api-ja.md](./navigation-api-ja.md) |
| `blink_web_view_can_go_back()` | [navigation-api-ja.md](./navigation-api-ja.md) |
| `blink_web_view_can_go_forward()` | [navigation-api-ja.md](./navigation-api-ja.md) |
| `blink_web_view_get_estimated_load_progress()` | 本ページ |
| `blink_web_view_is_loading()` | [blink-web-view-ja.md](./blink-web-view-ja.md) |
| `blink_web_view_capture_screenshot()` | [01-overview-lifecycle-ja.md](./01-overview-lifecycle-ja.md) |
| `blink_web_view_capture_screenshot_async()` | [environment-variables-ja.md](./environment-variables-ja.md) |
| `blink_web_view_inject_test_input()` | 本ページ |
| `blink_content_policy_get_type()` | 内部・実験的 (doc 対象外) |
| `blink_web_view_set_content_policy()` | [settings-api-ja.md](./settings-api-ja.md) |
| `blink_web_view_get_content_policy()` | [settings-api-ja.md](./settings-api-ja.md) |
| `blink_web_view_execute_javascript()` | [app-integration-api-ja.md](./app-integration-api-ja.md) |
| `blink_web_view_set_canvas_size()` | 本ページ |
| `blink_web_view_set_zoom_level()` | [blink-web-view-ja.md](./blink-web-view-ja.md) |
| `blink_web_view_get_zoom_level()` | [page-search-zoom-ja.md](./page-search-zoom-ja.md) |
| `blink_web_view_set_javascript_dialog_handler()` | [ui-handlers-api-ja.md](./ui-handlers-api-ja.md) |
| `blink_web_view_set_file_chooser_handler()` | [ui-handlers-api-ja.md](./ui-handlers-api-ja.md) |
| `blink_web_view_file_chooser_response()` | [ui-handlers-api-ja.md](./ui-handlers-api-ja.md) |
| `blink_gtk_register_scheme()` | [app-integration-api-ja.md](./app-integration-api-ja.md) |
| `blink_web_view_set_download_handler()` | [ui-handlers-api-ja.md](./ui-handlers-api-ja.md) |
| `blink_download_get_type()` | 内部・実験的 (doc 対象外) |
| `blink_download_get_uri()` | [ui-handlers-api-ja.md](./ui-handlers-api-ja.md) |
| `blink_download_get_destination()` | [ui-handlers-api-ja.md](./ui-handlers-api-ja.md) |
| `blink_download_get_received_bytes()` | [ui-handlers-api-ja.md](./ui-handlers-api-ja.md) |
| `blink_download_get_total_bytes()` | [ui-handlers-api-ja.md](./ui-handlers-api-ja.md) |
| `blink_download_get_state()` | [ui-handlers-api-ja.md](./ui-handlers-api-ja.md) |
| `blink_download_get_error_message()` | [ui-handlers-api-ja.md](./ui-handlers-api-ja.md) |
| `blink_download_cancel()` | [ui-handlers-api-ja.md](./ui-handlers-api-ja.md) |
| `blink_web_view_set_certificate_error_handler()` | [ui-handlers-api-ja.md](./ui-handlers-api-ja.md) |
| `blink_web_view_set_javascript_enabled()` | [navigation-api-ja.md](./navigation-api-ja.md) |
| `blink_web_view_set_images_enabled()` | [settings-api-ja.md](./settings-api-ja.md) |
| `blink_web_view_set_local_storage_enabled()` | [settings-api-ja.md](./settings-api-ja.md) |
| `blink_web_view_set_default_font_size()` | [page-search-zoom-ja.md](./page-search-zoom-ja.md) |
| `blink_web_view_set_default_encoding()` | [settings-api-ja.md](./settings-api-ja.md) |
| `blink_web_view_get_javascript_enabled()` | [settings-api-ja.md](./settings-api-ja.md) |
| `blink_web_view_get_images_enabled()` | [settings-api-ja.md](./settings-api-ja.md) |
| `blink_web_view_get_local_storage_enabled()` | [settings-api-ja.md](./settings-api-ja.md) |
| `blink_web_view_get_default_font_size()` | 本ページ |
| `blink_web_view_get_default_encoding()` | 本ページ |
| `blink_web_view_set_font_family()` | [settings-api-ja.md](./settings-api-ja.md) |
| `blink_web_view_get_font_family()` | [settings-api-ja.md](./settings-api-ja.md) |
| `blink_web_view_set_minimum_font_size()` | [settings-api-ja.md](./settings-api-ja.md) |
| `blink_web_view_get_minimum_font_size()` | [settings-api-ja.md](./settings-api-ja.md) |
| `blink_web_view_find_in_page()` | [page-search-zoom-ja.md](./page-search-zoom-ja.md) |
| `blink_web_view_stop_finding()` | [page-search-zoom-ja.md](./page-search-zoom-ja.md) |
| `blink_web_view_get_cookies()` | 本ページ |
| `blink_web_view_delete_all_cookies()` | 本ページ |
| `blink_permission_request_get_type_name()` | [signals-api-ja.md](./signals-api-ja.md) |
| `blink_permission_request_allow()` | [signals-api-ja.md](./signals-api-ja.md) |
| `blink_permission_request_deny()` | [signals-api-ja.md](./signals-api-ja.md) |
| `blink_permission_request_get_origin()` | [signals-api-ja.md](./signals-api-ja.md) |
| `blink_permission_request_get_embedding_origin()` | [signals-api-ja.md](./signals-api-ja.md) |
| `blink_permission_request_get_type_names()` | [signals-api-ja.md](./signals-api-ja.md) |
| `blink_permission_request_ref()` | [signals-api-ja.md](./signals-api-ja.md) |
| `blink_permission_request_unref()` | [signals-api-ja.md](./signals-api-ja.md) |
| `blink_permission_request_set_remember()` | [signals-api-ja.md](./signals-api-ja.md) |
| `blink_web_view_get_permission_state()` | [signals-api-ja.md](./signals-api-ja.md) |
| `blink_web_view_set_permission_state()` | [signals-api-ja.md](./signals-api-ja.md) |
| `blink_web_view_clear_permission_states()` | [signals-api-ja.md](./signals-api-ja.md) |
| `blink_navigation_decision_get_decision_type()` | [signals-api-ja.md](./signals-api-ja.md) |
| `blink_navigation_decision_get_uri()` | [signals-api-ja.md](./signals-api-ja.md) |
| `blink_navigation_decision_get_disposition()` | [signals-api-ja.md](./signals-api-ja.md) |
| `blink_navigation_decision_is_user_gesture()` | [signals-api-ja.md](./signals-api-ja.md) |
| `blink_navigation_decision_get_initiator_origin()` | [signals-api-ja.md](./signals-api-ja.md) |
| `blink_navigation_decision_use()` | [signals-api-ja.md](./signals-api-ja.md) |
| `blink_navigation_decision_ignore()` | [signals-api-ja.md](./signals-api-ja.md) |
| `blink_navigation_decision_open_external()` | [signals-api-ja.md](./signals-api-ja.md) |
| `blink_navigation_decision_open_in_view()` | [signals-api-ja.md](./signals-api-ja.md) |
| `blink_navigation_decision_create_view()` | [signals-api-ja.md](./signals-api-ja.md) |
| `blink_navigation_decision_ref()` | [signals-api-ja.md](./signals-api-ja.md) |
| `blink_navigation_decision_unref()` | [signals-api-ja.md](./signals-api-ja.md) |
| `blink_web_view_set_cookie()` | 本ページ |
| `blink_web_view_set_user_agent()` | [settings-api-ja.md](./settings-api-ja.md) |
| `blink_web_view_get_user_agent()` | [settings-api-ja.md](./settings-api-ja.md) |
| `blink_web_view_set_auth_handler()` | [ui-handlers-api-ja.md](./ui-handlers-api-ja.md) |
| `blink_web_view_auth_response()` | [ui-handlers-api-ja.md](./ui-handlers-api-ja.md) |
| `blink_web_view_auth_is_retry()` | [ui-handlers-api-ja.md](./ui-handlers-api-ja.md) |
| `blink_web_view_register_custom_scheme()` | [app-integration-api-ja.md](./app-integration-api-ja.md) |
| `blink_web_view_register_custom_scheme_full()` | [01-overview-lifecycle-ja.md](./01-overview-lifecycle-ja.md) |
| `blink_web_view_inject_user_script()` | [app-integration-api-ja.md](./app-integration-api-ja.md) |
| `blink_web_view_inject_user_stylesheet()` | [app-integration-api-ja.md](./app-integration-api-ja.md) |
| `blink_presentation_policy_get_type()` | 内部・実験的 (doc 対象外) |
| `blink_web_view_set_presentation_policy()` | 本ページ |
| `blink_web_view_remove_all_user_scripts()` | [app-integration-api-ja.md](./app-integration-api-ja.md) |
| `blink_web_view_print_to_pdf()` | 本ページ |
| `blink_pdf_options_get_type()` | 内部・実験的 (doc 対象外) |
| `blink_pdf_options_new()` | 本ページ |
| `blink_pdf_options_free()` | 本ページ |
| `blink_pdf_options_set_landscape()` | 本ページ |
| `blink_pdf_options_set_print_background()` | 本ページ |
| `blink_pdf_options_set_paper_size()` | 本ページ |
| `blink_pdf_options_set_margins()` | 本ページ |
| `blink_pdf_options_set_page_ranges()` | 本ページ |
| `blink_pdf_options_set_prefer_css_page_size()` | 本ページ |
| `blink_web_view_print_to_pdf_with_options()` | 本ページ |
| `blink_web_view_set_fullscreen_handler()` | [ui-handlers-api-ja.md](./ui-handlers-api-ja.md) |
| `blink_web_view_exit_fullscreen()` | [ui-handlers-api-ja.md](./ui-handlers-api-ja.md) |
| `blink_web_view_is_fullscreen()` | [ui-handlers-api-ja.md](./ui-handlers-api-ja.md) |
| `blink_web_view_open_devtools()` | [devtools-api-ja.md](./devtools-api-ja.md) |
| `blink_web_view_close_devtools()` | [devtools-api-ja.md](./devtools-api-ja.md) |
| `blink_web_view_get_devtools_url()` | [devtools-api-ja.md](./devtools-api-ja.md) |
| `blink_web_view_queue_draw()` | 内部・実験的 (doc 対象外) |
| `blink_web_view_set_frame_data()` | 内部・実験的 (doc 対象外) |
| `blink_web_view_register_message_handler()` | [01-overview-lifecycle-ja.md](./01-overview-lifecycle-ja.md) |
| `blink_web_view_unregister_message_handler()` | [app-integration-api-ja.md](./app-integration-api-ja.md) |
| `blink_web_view_send_message_to_page()` | [app-integration-api-ja.md](./app-integration-api-ja.md) |
| `blink_gtk_get_version()` | [01-overview-lifecycle-ja.md](./01-overview-lifecycle-ja.md) |
| `blink_gtk_get_chromium_version()` | [01-overview-lifecycle-ja.md](./01-overview-lifecycle-ja.md) |
| `blink_gtk_get_build()` | [01-overview-lifecycle-ja.md](./01-overview-lifecycle-ja.md) |
| `blink_gtk_get_version_full()` | [01-overview-lifecycle-ja.md](./01-overview-lifecycle-ja.md) |
| `blink_gtk_set_update_check()` | [environment-variables-ja.md](./environment-variables-ja.md) |
| `blink_gtk_has_typesetting_feature()` | 本ページ |
| `blink_gtk_get_profile_path()` | [signals-api-ja.md](./signals-api-ja.md) |
| `blink_gtk_get_profile_source()` | 本ページ |
| `blink_gtk_get_im_module()` | [environment-variables-ja.md](./environment-variables-ja.md) |
| `blink_gtk_trace_mark()` | 本ページ |
| `blink_gtk_is_sandboxed()` | [environment-variables-ja.md](./environment-variables-ja.md) |
| `blink_web_view_switch_render_path()` | [render-path-handoff-ja.md](./render-path-handoff-ja.md) |
| `blink_web_view_get_render_path()` | [render-path-handoff-ja.md](./render-path-handoff-ja.md) |
| `blink_web_view_export_handoff_meta()` | [render-path-handoff-ja.md](./render-path-handoff-ja.md) |
| `blink_web_view_import_handoff_meta()` | [render-path-handoff-ja.md](./render-path-handoff-ja.md) |
| `blink_handoff_meta_serialize()` | [render-path-handoff-ja.md](./render-path-handoff-ja.md) |
| `blink_handoff_meta_deserialize()` | [render-path-handoff-ja.md](./render-path-handoff-ja.md) |
| `blink_handoff_meta_free()` | [render-path-handoff-ja.md](./render-path-handoff-ja.md) |
| `blink_gtk_set_accessibility_enabled()` | [accessibility-api-ja.md](./accessibility-api-ja.md) |
| `blink_gtk_get_accessibility_enabled()` | [accessibility-api-ja.md](./accessibility-api-ja.md) |
| `blink_web_view_get_accessibility_enabled()` | [accessibility-api-ja.md](./accessibility-api-ja.md) |
| `blink_context_menu_get_menu()` | [context-menu-api-ja.md](./context-menu-api-ja.md) |
| `blink_context_menu_get_context()` | [context-menu-api-ja.md](./context-menu-api-ja.md) |
| `blink_context_menu_get_link_uri()` | [context-menu-api-ja.md](./context-menu-api-ja.md) |
| `blink_context_menu_get_image_uri()` | [context-menu-api-ja.md](./context-menu-api-ja.md) |
| `blink_context_menu_get_selected_text()` | [context-menu-api-ja.md](./context-menu-api-ja.md) |
| `blink_context_menu_get_position()` | [context-menu-api-ja.md](./context-menu-api-ja.md) |
<!-- FUNCTION-INDEX:END -->
