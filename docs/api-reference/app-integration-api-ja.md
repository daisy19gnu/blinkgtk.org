# BlinkGTK アプリ連携 API リファレンス — カスタムスキーム・メッセージング・スクリプト注入

**バージョン**: 1.2.8-build5
**最終更新**: 2026-07-30

[English](./app-integration-api-en.md)

---

## このページについて

アプリと Web ページを **双方向に接続する** API です。次のことができます。

- **独自の URL スキームを作る** — `ebook://book/chapter1.html` のような URL に
  アプリがコンテンツを返す。電子書籍リーダーなら、暗号化された EPUB の中身を
  復号してページに渡す、といった使い方ができます
- **ページとメッセージをやり取りする** — ページ内の JavaScript から C の
  コールバックを呼び、C からページ内の JavaScript を呼ぶ
- **すべてのページにスクリプト・CSS を注入する** — ページ側を書き換えずに
  アプリ側の JavaScript や独自スタイルを差し込む

各 API の説明には、シグネチャに加えて**動作の詳細** (どのスレッドで・いつ・
誰がメモリを解放するか・エッジケースで何が起きるか) を記します。これらは
現行バージョンの実装を確認して書かれた記述で、将来のバージョンで改善される
可能性のある点は「現在の実装では」と明示しています。

### 使い方

```c
/* "app" スキームを登録。app://... へのアクセスにアプリが応答する */
static char* on_app_scheme(BlinkWebView *view, const char *uri, gpointer data) {
    return g_strdup("<html><body><h1>アプリが返したページ</h1></body></html>");
}

blink_web_view_register_custom_scheme(view, "app", on_app_scheme, NULL);
blink_web_view_load_uri(view, "app://home/");
```

### 一覧

| したいこと | API |
|---|---|
| 独自スキームを登録 (テキスト応答) | `blink_web_view_register_custom_scheme()` |
| 独自スキームを登録 (バイナリ応答 + MIME 指定) | `blink_web_view_register_custom_scheme_full()` |
| JS → C のメッセージを受け取る | `blink_web_view_register_message_handler()` |
| メッセージを GObject シグナルで受け取る (多重購読) | `message-received` シグナル |
| メッセージハンドラを解除 | `blink_web_view_unregister_message_handler()` |
| C → JS へメッセージを送る | `blink_web_view_send_message_to_page()` |
| C から JavaScript を実行する | `blink_web_view_execute_javascript()` |
| スクリプトを注入 | `blink_web_view_inject_user_script()` |
| CSS を注入 | `blink_web_view_inject_user_stylesheet()` |
| 注入したものを全解除 | `blink_web_view_remove_all_user_scripts()` |

### `execute_javascript()` の結果の受け取り方

コールバックの `result` は **JSON 文字列**です。

```c
static void on_js(const char *result, gpointer user_data) {
  /* result は NULL になりません */
  if (result[0] == '\0') {
    /* 実行できなかった (WebContents / main frame が無い) */
    return;
  }
  /* ここから JSON として読む。値が JSON にできなかったときは "null" が来ます */
}
blink_web_view_execute_javascript(BLINK_WEB_VIEW(view), "1+1", on_js, NULL);
```

**注意: `result` は NULL になりません。** 実行できなかったときは**空文字列**、
値を JSON にできなかったときは `null` の 4 文字が来ます。
NULL 検査だけを書くと、どちらも素通りします。

**`JSON.parse("")` は例外になります。** 空文字列の判定を先に置いてください。

文字列を返すスクリプトの結果は `"..."` と引用符で括られます
(JSON なので当然ですが、`strcmp` で素の文字列と比べると一致しません)。

`callback` に `NULL` を渡すと、結果を受け取らずに実行だけします。

---

## カスタム URL スキーム

![独自 URL スキームの流れ。ページの遷移を BlinkGTK が登録済みスキームと照合し、C コールバックの返した内容がページとして表示される。](./assets/fig-custom-scheme-ja.svg)

### まず知っておく 3 つの事実

1. **スキーム名は事前登録制です。** 使えるのは組み込みの 5 つ —
   `app` / `blinkgtk` / `res` / `resource` / `ebook` — と、事前に追加した
   名前だけです。追加は `blink_gtk_init()` の前の
   `blink_gtk_register_scheme()` (1.2.3-build2 以降) か、環境変数
   `BLINKGTK_EXTRA_SCHEMES` (カンマ区切り) で行います。
   URL のスキーム分類はエンジン起動シーケンスの早期に確定するため、
   `register_custom_scheme()` で任意の名前を後から増やすことはできません
   (詳細は後述の「使えるスキーム名」)
2. **あらゆる読み込みで発火します。** トップレベルのナビゲーションだけでなく、
   ページ内の `<img src="app://...">` などのサブリソース、そして JavaScript の
   `fetch()` / XHR でもコールバックが呼ばれます。だからカスタムスキームの上で
   SPA (単一ページアプリ) を丸ごと動かせます
3. **コールバックは GTK メインスレッドで同期実行されます。** ハンドラが返る
   まで UI は止まります。大きなファイルの復号やネットワーク待ちをハンドラ内で
   行うと、その間ウィンドウが固まります。重い準備は事前に済ませ、ハンドラでは
   メモリ上のデータを返すだけにするのが定石です

### blink_web_view_register_custom_scheme()

URI スキームを登録します。登録したスキームの URL への読み込みが発生すると、
ネットワークアクセスの代わりにコールバックが呼ばれ、返した文字列が応答に
なります。

**シグネチャ**:
```c
typedef char* (*BlinkCustomSchemeCallback)(BlinkWebView* web_view,
                                           const char* uri,
                                           gpointer user_data);

void blink_web_view_register_custom_scheme(BlinkWebView* web_view,
                                           const char* scheme,
                                           BlinkCustomSchemeCallback callback,
                                           gpointer user_data);
```

- 返す文字列は `g_strdup()` などで確保します。**所有権はエンジンに移り**、
  エンジン側が `g_free()` します。応答本文は内部でコピーされるため、
  コールバックから返った後にアプリ側のバッファを再利用しても安全です
- 応答は C 文字列なので **最初の `0x00` で切れます**。画像などのバイナリは
  `register_custom_scheme_full()` を使ってください
- `NULL` を返すと **空のページ (HTTP 200・本文 0 バイト) になります**。
  現在の実装に 404 などのステータスコードを返す手段はありません。
  「見つからない」をページとして表現したい場合は、エラー内容を書いた HTML を
  返してください
- `callback` に `NULL` を渡すと、そのスキームの登録を解除します

### blink_web_view_register_custom_scheme_full()

バイナリを返せる版です。画像・音声・フォントなど、`0x00` を含みうるデータは
こちらを使います。

**シグネチャ**:
```c
typedef GBytes* (*BlinkCustomSchemeBytesCallback)(BlinkWebView* web_view,
                                                  const char* uri,
                                                  char** out_mime,
                                                  gpointer user_data);

void blink_web_view_register_custom_scheme_full(BlinkWebView* web_view,
                                                const char* scheme,
                                                BlinkCustomSchemeBytesCallback callback,
                                                gpointer user_data);
```

- 応答は `GBytes` で返します (長さを自身で持つためバイナリ安全)。
  エンジンが `g_bytes_unref()` します
- `out_mime` には `g_strdup("image/jpeg")` のように Content-Type を設定します。
  `"text/html; charset=utf-8"` のように引数を付けても構いません (1.2.3 以降。
  1.2.2 までは引数付きの HTML が `<pre>` のテキストとして表示されました)。
  エンジンが `g_free()` します。`NULL` のままにすると URI の拡張子から推定
  されます (下記の推定表)
- `NULL` を返した場合はテキスト版と同じく空ページ (200) です

**例: 画像をアプリから供給する**

```c
static GBytes* on_ebook_scheme(BlinkWebView *view, const char *uri,
                               char **out_mime, gpointer data) {
    if (g_str_has_suffix(uri, "/cover.jpg")) {
        gsize len = 0;
        gchar *bytes = NULL;
        if (g_file_get_contents("/path/to/cover.jpg", &bytes, &len, NULL)) {
            *out_mime = g_strdup("image/jpeg");
            return g_bytes_new_take(bytes, len);
        }
    }
    return NULL;  /* 空ページ (200) になる */
}
```

### URI はどう渡ってくるか — パースはハンドラの責務

コールバックには `ebook://book/chapter1.xhtml?page=2` のような **URI 全体**が
渡ります。ホスト部・パス部の分解、クエリの解釈はハンドラの責務です。
実アプリで踏みやすい点が 3 つあります。

1. **percent-decode が必要です。** 日本語などの非 ASCII ファイル名は
   `%E8%A1%A8%E7%B4%99.xhtml` のようにエンコードされて届きます。
   `g_uri_unescape_string()` で復元しないと、実ファイルと突き合わせたときに
   「あるはずのファイルが 404」になります
2. **パストラバーサルを拒否してください。** ファイルシステムと対応づける場合、
   `..` を含むパスをそのまま通すと配信ルートの外を読まれます。
   判定は **percent-decode の後**で行います (`%2e%2e` 対策)
3. **クエリとフラグメントの扱いを決めてから削ってください。** パスだけで
   ルーティングするなら `?` 以降は除去しますが、検索などクエリを使う機能が
   あるなら先に保存しておきます

```c
static char* path_from_uri(const char *uri) {
    const char *p = strstr(uri, "://");
    if (!p) return NULL;
    const char *slash = strchr(p + 3, '/');          /* ホスト部を飛ばす */
    char *path = g_strdup(slash ? slash + 1 : "");
    char *q = strpbrk(path, "?#");                    /* クエリ・フラグメント除去 */
    if (q) *q = '\0';
    char *decoded = g_uri_unescape_string(path, NULL); /* 1: percent-decode */
    g_free(path);
    if (decoded && strstr(decoded, "..")) {           /* 2: traversal 拒否 */
        g_free(decoded);
        return NULL;
    }
    return decoded;  /* 配信ルートからの相対パス */
}
```

### 使えるスキーム名

| スキーム | 由来 |
|---|---|
| `app` | 汎用 (アプリ本体のコンテンツ) |
| `ebook` | 電子書籍リーダー向け |
| `res` / `resource` | 汎用リソース |
| `blinkgtk` | 内部リソース参照 |
| (任意の名前) | `blink_gtk_init()` の前に `blink_gtk_register_scheme("myapp")` (1.2.3-build2 以降)、または起動前に `BLINKGTK_EXTRA_SCHEMES=myapp,plugin` で追加 |

**なぜ事前登録制か**: スキームには 2 つの分類が要ります。
「standard scheme (`scheme://host/path` の構造を持ち、相対 URL が解決できる)」と
「secure context (HTTPS 相当)」です。**この分類は、エンジン起動シーケンスの
早い段階でしか登録できません**。
`register_custom_scheme()` は起動後に呼ばれるため、名前の追加はできず、
事前登録済みの名前に**ハンドラを割り当てる**操作になっています。

名前を足すには、`blink_gtk_init()` より前に `blink_gtk_register_scheme()` を
呼びます (1.2.3-build2 以降)。環境変数 `BLINKGTK_EXTRA_SCHEMES` に書くのと
同じ効果で、環境変数を用意できないアプリでもコードの中で済みます。

```c
#include <blink_gtk/blink_gtk.h>
#include <gtk/gtk.h>
#include <string.h>

/* myapp:// の読み込みごとに呼ばれる */
static GBytes* on_myapp(BlinkWebView* view, const char* uri,
                        char** out_mime, gpointer user_data) {
  static const char html[] = "<!doctype html><title>myapp</title><p>hello</p>";
  *out_mime = g_strdup("text/html");
  return g_bytes_new_static(html, strlen(html));
}

int main(int argc, char** argv) {
  if (!blink_gtk_register_scheme("myapp")) return 1;   /* init の前に呼ぶ */ /* 無ければ FALSE と警告 */
  if (!blink_gtk_init(&argc, &argv)) return 1;
  GtkWidget* window = gtk_window_new();
  GtkWidget* view = blink_web_view_new();
  gtk_window_set_child(GTK_WINDOW(window), view);
  blink_web_view_register_custom_scheme_full(BLINK_WEB_VIEW(view), "myapp",
                                             on_myapp, NULL);
  blink_web_view_load_uri(BLINK_WEB_VIEW(view), "myapp://app/index.html");
  gtk_window_present(GTK_WINDOW(window));
  blink_gtk_run_main_loop();
  blink_gtk_shutdown();
  return 0;
}
```

- 戻り値は `gboolean` です。`blink_gtk_init()` の後に呼んでも登録されず、警告を出して
  `FALSE` を返します。スキーム名に使えない文字 (英字で始まり、英数字と
  `+` `-` `.` のみ) を含む場合も `FALSE` です
- 名前は小文字にそろえて登録されます

**`BLINKGTK_EXTRA_SCHEMES` と `fetch()`**: 1.2.3 以降は、環境変数で追加した
スキームでもページ内の `fetch()` が使えます。1.2.2 までは renderer 側の制限で
弾かれていました (`<img>` などのサブリソースとナビゲーションは動いていました)。
1.2.2 以前を対象にする場合は、組み込み 5 種のいずれかを使ってください。

### なぜ file:// ではなくカスタムスキームか

ローカルコンテンツは `file://` でも表示できますが、`file://` のページでは
`fetch()` が使えず、origin も特殊です。カスタムスキームは
**secure context (HTTPS 相当) の実 origin** として扱われるため、
`fetch()`・Service Worker・secure context 限定の Web API がそのまま動きます。
実際に、BlinkGTK を組み込んだある EPUB リーダーは、Readium の SPA と書籍データ全体を
`ebook://` で配信することで、`file://` では動かなかった `fetch()` ベースの
アプリケーションをそのまま動かしています。

### 動作の詳細

| 項目 | 現在の実装 |
|---|---|
| 発火する読み込み | ナビゲーション / サブリソース (`<img>` 等) / `fetch()` / XHR |
| コールバックのスレッド | GTK メインスレッド。**同期実行** (返るまで UI が止まる) |
| 呼ばれるプロセス | アプリ (ブラウザ) プロセス。レンダラは別プロセスのまま |
| 戻り値の所有権 | エンジンに移る (`g_free()` / `g_bytes_unref()` される) |
| Content-Type | `out_mime` 指定が最優先。無指定なら拡張子から推定 |
| 拡張子推定 | `.html/.htm`→text/html、`.css`、`.js/.mjs`、`.json`、`.svg`、`.png`、`.jpg/.jpeg`、`.webp`、`.txt`。**未知の拡張子は text/html** |
| charset | テキスト系 MIME には常に `utf-8` が付く (変更手段なし) |
| `NULL` 返却 | 空ページ (HTTP 200・0 バイト)。404 にはならない |
| ステータスコード | 常に 200。指定手段なし |
| リダイレクト | 不可 (3xx を返す手段なし)。誘導したい場合は本文の HTML/JS で行う |
| 同一スキームの再登録 | 黙って上書き (後勝ち) |
| 登録の範囲 | **プロセス全体**。複数 WebView が同じスキームを登録すると最後の登録が全 WebView に適用される |

**複数 WebView での注意**: 登録の実体はプロセス全体で 1 つです。WebView ごとに
違う内容を返したい場合は、URI のホスト名やパス (`app://reader/...` と
`app://settings/...` など) で区別するか、スキーム名を分けてください。コールバックの
第 1 引数 `web_view` は登録したときの WebView で、要求を出した WebView ではないため、
分岐には使えません。また、現在の実装では WebView を破棄しても登録は
自動解除されません。**破棄する前に `callback=NULL` で解除**してください
(解除しないと、破棄済み WebView を指すハンドラが残ります)。

**セキュリティの注意**: 現在の実装は、要求の発行元 (どのページからの
サブリソース要求か) を検査しません。秘匿性の高いデータを返すハンドラでは、
外部コンテンツを同じ WebView に表示しない設計にするか、URI を厳密に検査して
ください。

---

## JS ↔ C メッセージング

ページ内の JavaScript に `window.blinkgtk` オブジェクトが用意されます。

![ページの JavaScript と C アプリのメッセージング。postMessage を C のハンドラで受け、send_message_to_page を addMessageHandler で受ける双方向。](./assets/fig-js-bridge-ja.svg)

| 方向 | JavaScript 側 | C 側 |
|---|---|---|
| JS → C | `window.blinkgtk.postMessage('name', data)` | `blink_web_view_register_message_handler()` で受信 |
| C → JS | `window.blinkgtk.addMessageHandler('name', fn)` で受信 | `blink_web_view_send_message_to_page()` |

### まず知っておく 3 つの事実

1. **`window.blinkgtk` はページ自身のスクリプトより先に用意されます**
   (1.2.3-build2 以降)。ページ先頭のインラインスクリプトから使えます。
   1.2.3-build1 以前は読み込み完了 (onload) の後に現れたので、古い版も
   対象にする場合は `window.addEventListener('load', ...)` の後に初期化するか、
   存在を確認してから使ってください
2. **JS 側のハンドラ登録はページ遷移で消えます** (新しいドキュメントでは
   `window` が作り直されるため)。ページ側は**遷移のたびに**
   `addMessageHandler` を呼び直します。一方 **C 側のハンドラは WebView に
   属し、ナビゲーションを跨いで生存**します — 再登録は不要です
3. **C 側に届く `data` は Base64 のバイト列です。** `g_base64_decode()` で
   復元してください。逆方向 (C → JS) は Base64 化されず生文字列が渡る
   非対称な設計です

### TypeScript で使う

`window.blinkgtk` の型定義 [`blinkgtk.d.ts`](https://blinkgtk.org/docs/api-reference/blinkgtk.d.ts) を用意しています (1.2.8 の実装と照らして書き、TypeScript 5.9 の `--strict` で確かめました)。ダウンロードしてプロジェクトに置き、`tsconfig.json` の `files` か `include` に入れます。ブラウザで中身を読むときは [`blinkgtk.d.ts.txt`](https://blinkgtk.org/docs/api-reference/blinkgtk.d.ts.txt) を開いてください (中身は同じです)。プロジェクトに置くと、引数の誤りや、BlinkGTK の外 (普通のブラウザ) では `window.blinkgtk` が無いことを型で知らせます。

```ts
const bridge = window.blinkgtk;   // 型は BlinkGtkBridge | undefined
if (bridge) {
  bridge.addMessageHandler("c2js", (data) => {   // data は string
    bridge.postMessage("echo", data);
  });
  bridge.postMessage("ready", JSON.stringify({ ok: true }));
}
```

1.2.8 までは、送り方に注意が 2 つあります。どちらも次の版で直します。1.2.8 でも動かす場合は、次のようにしてください。

- `postMessage` にオブジェクトを渡すと JSON にして送りますが、日本語などを含むと `InvalidCharacterError` になります。`JSON.stringify()` で文字列にしてから渡してください (文字列なら日本語も届きます)
- C から `blink_web_view_send_message_to_page()` で送るデータに改行が入っていると、ページに届きません (ページ側で SyntaxError になります)。改行を含まない形 (改行のない JSON など) で送ってください

### blink_web_view_register_message_handler()

JS → C のメッセージ受信ハンドラを登録します。

**シグネチャ**:
```c
typedef void (*BlinkMessageCallback)(const char* name,
                                     const guint8* data,
                                     gsize length,
                                     gpointer user_data);

void blink_web_view_register_message_handler(BlinkWebView* web_view,
                                             const char* name,
                                             BlinkMessageCallback callback,
                                             gpointer user_data);
```

- `name` はチャネル名です。**空でなく、`:` を含まない名前**にしてください
  (`-`・`_`・`.` は使えます)。受け取る側は最初の `:` で名前とデータを分けます。
  1.2.8 から、この規則を守らない名前は警告を出して登録しません (1.2.7 までは
  登録されても、メッセージは届きませんでした)
- コールバックは GTK メインスレッドで呼ばれます。GTK API を直接呼べます
- 同名チャネルへの再登録は**上書き**です (C 側・JS 側とも 1 チャネル
  1 ハンドラ)。複数箇所で受けたい場合は下記の `message-received`
  シグナルを使ってください
- `user_data` の寿命管理はアプリの責務です (解放通知はありません)。
  WebView より長生きするデータを渡すか、`unregister` 時に自分で解放して
  ください

**JavaScript 側から渡せるデータ** (`postMessage(name, data)` の `data`):

| JS 側の型 | 挙動 |
|---|---|
| 文字列 | UTF-8 として Base64 化。日本語も安全 |
| `ArrayBuffer` | バイナリのまま Base64 化 (バイト列が透過) |
| `Uint8Array` などの TypedArray | **`ArrayBuffer` と見なされず**、JSON 文字列化 (`{"0":72,...}`) になります。`.buffer` を渡してください |
| object / 配列 / 数値 | `JSON.stringify` して Base64 化。ただし **JSON に非 ASCII 文字が含まれると例外**になり届きません。日本語を含む object は自分で `JSON.stringify` して文字列として渡してください |
| `null` / `undefined` | 空データ (length 0) |

### message-received シグナル (多重購読)

チャネル別コールバックとは別に、**全メッセージ**が GObject シグナル
`message-received` としても発火します。`g_signal_connect()` は何個でも
接続できるため、ログ記録のような横断的な購読に向きます。

```c
/* name: チャネル名、data: Base64 文字列 */
static void on_any_message(BlinkWebView *view, const char *name,
                           const char *data, gpointer user_data) {
    g_print("message on channel '%s'\n", name);
}
g_signal_connect(view, "message-received", G_CALLBACK(on_any_message), NULL);
```

シグナルはチャネル名でフィルタされません。購読側で `name` を判定して
ください。

### blink_web_view_unregister_message_handler()

登録したハンドラを解除します。

**シグネチャ**:
```c
void blink_web_view_unregister_message_handler(BlinkWebView* web_view,
                                               const char* name);
```

**解除後の挙動に注意**: 解除したチャネル (および最初から未登録のチャネル)
へのメッセージは、エラーにならず**黙って捨てられます**。開発中に
「メッセージが届かない」ように見えたら、まずチャネル名の一致と登録の有無を
疑ってください。なお `message-received` シグナルは解除の影響を受けず
発火し続けます。

### blink_web_view_send_message_to_page()

C からページ内の JavaScript へメッセージを送ります。

**シグネチャ**:
```c
void blink_web_view_send_message_to_page(BlinkWebView* web_view,
                                         const char* name,
                                         const char* data);
```

ページ側は先にハンドラを登録しておきます。

```html
<script>
window.addEventListener('load', function () {
  window.blinkgtk.addMessageHandler('page-turn', function (data) {
    console.log('アプリからの指示:', data);
  });
});
</script>
```

**届かない条件に注意**: この関数は**キューを持ちません**。ページの読み込みが
完了する前、またはページ側が `addMessageHandler` を呼ぶ前に送ったメッセージは
**黙って捨てられます** (戻り値もエラーもありません)。確実に届けるには、
**ページ側から準備完了を通知させてから送る**のが定石です:

```c
/* ページ側: 準備ができたら ready を送る
 *   window.blinkgtk.postMessage('ready', '');
 * C 側: ready を受けてから送信を始める */
static void on_ready(const char *name, const guint8 *data,
                     gsize length, gpointer user_data) {
    BlinkWebView *view = BLINK_WEB_VIEW(user_data);
    blink_web_view_send_message_to_page(view, "config",
                                        "{\"theme\":\"dark\"}");
}
blink_web_view_register_message_handler(BLINK_WEB_VIEW(view), "ready",
                                        on_ready, view);
```

### 動作の詳細

| 項目 | 現在の実装 |
|---|---|
| `window.blinkgtk` の出現時期 | 各ページのスクリプトより先 (document_start、1.2.3-build2 以降。1.2.3-build1 以前は onload 完了後) |
| C コールバックのスレッド | GTK メインスレッド |
| C ハンドラの寿命 | WebView と同じ。ナビゲーションを跨いで生存 |
| JS ハンドラの寿命 | ドキュメントと同じ。**遷移ごとに再登録が必要** |
| JS → C の符号化 | Base64 (C 側で `g_base64_decode()`) |
| C → JS の符号化 | なし (生文字列が渡る) |
| ロード完了前の送信 (C → JS) | 黙って破棄 (キューなし) |
| 未登録チャネルへの送信 (JS → C) | 黙って破棄 |
| 同名チャネルの再登録 | 上書き (両方向とも) |
| サイズ制限 | エンジン側の明示的な制限なし。Base64 で約 1.33 倍に膨らむため、大きなデータはカスタムスキームでの配信を検討 |
| iframe | `window.blinkgtk` はメインフレームにのみ注入。same-origin の iframe からは `parent.blinkgtk` で到達可能 |

**セキュリティの注意**: `postMessage` はページ内の**あらゆる**スクリプトから
呼べます (発行元の検証はありません)。外部のコンテンツや第三者スクリプトを
表示する WebView では、受信データを信頼せず、C 側で必ず検証してください。

---

## スクリプト・CSS の注入

### blink_web_view_inject_user_script()

JavaScript をページに注入します。

**シグネチャ**:
```c
void blink_web_view_inject_user_script(BlinkWebView* web_view,
                                       const char* script,
                                       gboolean inject_at_document_start);
```

- `inject_at_document_start=FALSE`: 現在のページで**即時に 1 回**実行されます
  (`blink_web_view_execute_javascript()` と同等)。以後のページには適用され
  ません
- `inject_at_document_start=TRUE`: 登録したスクリプトを保持し、以後の各ページで
  **ページ自身の `<script>` より先に**実行します (1.2.0-build6 以降)。
  スクリプトは描画プロセスの起動時に渡すため、次の 2 点に注意してください
  - **最初の `blink_web_view_load_uri()` より前に登録してください。**
    描画プロセスが既に動いている時に追加したスクリプトは、そのプロセスには
    届きません。次に描画プロセスを起動するページから実行されます
    (この場合はログに警告が出ます)
  - 同じ描画プロセスが受け持つ `BlinkWebView` の間で共有されます。
    2 つのビューが別のスクリプトを登録すると、両方のビューで両方が走ります
  - **Windows 版 (BlinkGTK for Windows 1.2.8-build3 で実測) では、`TRUE` で登録したスクリプトが頁の最初の
    スクリプトから見えませんでした** (呼び出しは成功します)。頁より先に入ることを前提にしないでください。
    `FALSE` (今の頁で即時に実行) は Windows でも動きます

- 実行はページ本体と同じ変数空間 (main world) で行われます。ページの変数を
  読み書きできる反面、ページ側からも注入スクリプトの変数に触れます。
  名前空間の衝突を避けたい場合は即時関数で包んでください

### blink_web_view_inject_user_stylesheet()

CSS を現在のページと以後のページに注入します。

**シグネチャ**:
```c
void blink_web_view_inject_user_stylesheet(BlinkWebView* web_view,
                                           const char* css);
```

読書アプリの「ダークテーマ」「行間の調整」のように、コンテンツ側を
書き換えずに見た目を変える用途に使えます。動作の詳細:

- 現在のページには即時、以後のページには **onload 完了後**に適用されます。
  そのため新しいページでは、**適用前のスタイルが一瞬見える**ことがあります
  (構造上避けられません。初期表示から適用したいスタイルは、コンテンツ側の
  CSS か、カスタムスキームで配信する HTML に直接書くのが確実です)
- 実装はページへの `<style>` 要素の追加です。ページ自身のスタイルより
  **後に追加される**ため、同じ詳細度ならこちらが勝ちます
- 同じ CSS を 2 回 inject すると 2 回追加されます (重複判定はありません)。
  設定変更のたびに呼ぶ用途では、古いものを取り除くスクリプトと組み合わせて
  ください:

```c
/* 冪等な差し替え: 前回の注入分を取り除いてから注入し直す */
blink_web_view_execute_javascript(view,
    "var e = document.getElementById('myapp-style'); if (e) e.remove();",
    NULL, NULL);
char *js = g_strdup_printf(
    "var s = document.createElement('style');"
    "s.id = 'myapp-style'; s.textContent = '%s';"
    "document.head.appendChild(s);", escaped_css);
blink_web_view_execute_javascript(view, js, NULL, NULL);
g_free(js);
```

### blink_web_view_remove_all_user_scripts()

登録済みのスクリプトとスタイルシートを**すべて** (関数名は scripts ですが
CSS も対象) 解除します。

**シグネチャ**:
```c
void blink_web_view_remove_all_user_scripts(BlinkWebView* web_view);
```

**効果は「以後のページに適用しない」ことです。** 現在表示中のページに
既に注入された `<style>` は取り除かれません。即時に外したい場合は、上の
冪等パターンのように `id` を付けて注入しておき、`execute_javascript()` で
`remove()` してください。

---

## C から JavaScript を実行する

### blink_web_view_execute_javascript()

現在のページのメインフレームで JavaScript を実行します。

**シグネチャ**:
```c
typedef void (*BlinkJavaScriptCallback)(const char* result, gpointer user_data);

void blink_web_view_execute_javascript(BlinkWebView* web_view,
                                       const char* script,
                                       BlinkJavaScriptCallback callback,
                                       gpointer user_data);
```

動作の詳細:

- `callback` を渡すと、式の評価結果が文字列で返ります。`NULL` なら
  実行しっぱなし (fire-and-forget) です
- 結果は**値を JSON にした文字列**で渡ります。1.2.8 で測った例を下に示します。
  文字列は引用符付きで届くので、素の文字列と `strcmp` で比べると一致しません

| スクリプト | `result` |
|---|---|
| `'abc'` | `"abc"` (引用符付き) |
| `42` | `42` |
| `true` | `true` |
| `({a: 1, b: 'x'})` | `{"a":1,"b":"x"}` |
| `[1, 2]` | `[1,2]` |
| `undefined`、例外を投げたスクリプト | `null` |
| Promise、`document` などの DOM のオブジェクト | `{}` |

- オブジェクトは、そのまま返せば JSON で届きます。`JSON.stringify()` した文字列を
  返すと、JSON の中に JSON の文字列が入った形 (`"{\"t\":\"q\"}"`) になります:

```c
blink_web_view_execute_javascript(view,
    "({title: document.title, y: window.scrollY})",
    on_result, NULL);   /* result は {"title":"...","y":0} */
```

- **Promise は解決されません** (`{}` が届きます)。`async` 関数や `fetch()` の結果を返り値では
  受け取れません。非同期の結果は、完了時にページ側から
  `window.blinkgtk.postMessage()` で送ってください
- 実行はメインフレームのみ、変数空間はページ本体と同じ (main world) です
- ページの読み込みが始まっていれば、`load-changed` の
  `BLINK_LOAD_COMMITTED` 以降いつでも呼べます。エラー時 (WebView 破棄後など)
  は結果に空文字列が渡ります

---

## 完全な例: 独自スキーム + 双方向メッセージング

`app://home/` をアプリが供給し、ページの準備完了 (ready) を受けてから設定を
送り、ボタン押下の通知を受け取ります。

```c
#include <blink_gtk/blink_gtk.h>
#include <gtk/gtk.h>

static char* on_app_scheme(BlinkWebView *view, const char *uri, gpointer data) {
    return g_strdup(
        "<html><body>"
        "<h1>アプリ供給ページ</h1>"
        "<button onclick=\"window.blinkgtk.postMessage('clicked','hello')\">"
        "C 側へ通知</button>"
        "<script>"
        "window.addEventListener('load', function () {"
        "  window.blinkgtk.addMessageHandler('config', function (d) {"
        "    document.body.style.background = d;"
        "  });"
        "  window.blinkgtk.postMessage('ready', '');"  /* 準備完了を通知 */
        "});"
        "</script>"
        "</body></html>");
}

static void on_message(const char *name, const guint8 *data,
                       gsize length, gpointer user_data) {
    if (g_strcmp0(name, "ready") == 0) {
        /* ページの準備ができた — ここからは send が確実に届く */
        blink_web_view_send_message_to_page(BLINK_WEB_VIEW(user_data),
                                            "config", "#fffbe6");
        return;
    }
    gsize out_len = 0;
    guchar *decoded = g_base64_decode((const gchar *)data, &out_len);
    g_print("ページから '%s': %.*s\n", name, (int)out_len, decoded);
    g_free(decoded);
}

int main(int argc, char **argv) {
    blink_gtk_init(&argc, &argv);

    GtkWidget *win = gtk_window_new();
    gtk_window_set_default_size(GTK_WINDOW(win), 800, 600);

    GtkWidget *view = blink_web_view_new();
    gtk_window_set_child(GTK_WINDOW(win), view);

    blink_web_view_register_custom_scheme(BLINK_WEB_VIEW(view), "app",
                                          on_app_scheme, NULL);
    blink_web_view_register_message_handler(BLINK_WEB_VIEW(view), "ready",
                                            on_message, view);
    blink_web_view_register_message_handler(BLINK_WEB_VIEW(view), "clicked",
                                            on_message, view);

    gtk_window_present(GTK_WINDOW(win));
    blink_web_view_load_uri(BLINK_WEB_VIEW(view), "app://home/");

    int rc = blink_gtk_run_main_loop();
    blink_gtk_shutdown();  /* メインループが戻ったら片づけてから終わる */
    return rc;
}
```

ビルド:

```sh
cc -o app-integration app-integration.c $(pkg-config --cflags --libs blinkgtk-0.1)
```

---

## 実戦での構成例: EPUB リーダー

BlinkGTK を組み込んだある EPUB リーダーは、このページの API だけで
「Web アプリを GTK アプリの中で製品として動かす」構成を実現しています。
設計の参考になる要点:

- **アプリ全体を 1 つのスキームで配信** — リーダー UI (SPA) も書籍データ
  (XHTML・画像・音声) も `ebook://` のハンドラが返します。SPA からの
  `fetch()` が同一 origin として動くため、Web アプリ側の変更はほぼ不要です
- **バイナリは `register_custom_scheme_full()`** — 表紙画像や朗読音声は
  `GBytes` + MIME 指定で返します
- **URI 処理は「decode → 検証 → ルーティング」の順** — percent-decode
  してから `..` を拒否し、パスの先頭セグメントで機能 (本文・本棚・書店) に
  振り分けます
- **メッセージチャネルは機能ごとに分割** — `readium` (リーダー操作)・
  `shelf` (本棚)・`store` (書店) のようにチャネルを分けると、C 側の
  ハンドラが単機能に保たれ、追加・削除も安全になります

---

## 制限事項 (現在のバージョン)

| 制限 | 回避策 |
|---|---|
| カスタムスキームのステータスコードは常に 200 | エラーは本文の HTML で表現 |
| リダイレクト不可 | 本文の HTML / JS で誘導 |
| C → JS 送信はロード完了前は破棄 | ready ハンドシェイク (上記) |
| スキーム登録がプロセス全体で共有 | WebView ごとに内容を変えるなら URI のホスト名・パスか、別のスキーム名で区別する (`web_view` 引数は登録した WebView で、要求元ではない)。破棄前に解除 |

---

## 関連

- [逆引きリファレンス](./howto-index-ja.md) — 目的から関数を探す
- [Signals API](./signals-api-ja.md) — `load-changed` などのシグナル
- [Settings API](./settings-api-ja.md) — JavaScript の有効/無効など
- [C API リファレンス](./c-api-reference-ja.md) — 全関数索引

## 変更履歴

| バージョン | 変更 |
|---|---|
| v1.1.0 (2026-07-30) | 実装検証に基づき全面加筆 — スレッド・タイミング・所有権・エッジケースの「動作の詳細」、ready ハンドシェイク等の実践パターン、既知の制限を明記。旧版の「NULL で 404」は実装と異なっていたため是正 (実際は空ページ 200) |
| v1.1.0 | 本ページ初版 (バイナリ対応スキームは v1.1.0、他は v1.0 系から提供) |
