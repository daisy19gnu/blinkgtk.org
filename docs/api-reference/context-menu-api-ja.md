# BlinkGTK 右クリックメニュー API リファレンス

**バージョン**: 1.2.8-build4
**最終更新**: 2026-11-27
**言語**: 日本語 |

[English](./context-menu-api-en.md)

---

## このページについて

`BlinkWebView` の上で右クリックしたときに出るメニュー (コンテキストメニュー) の説明です。
アプリが何もしなくても、場面に合った標準の項目が出ます。
アプリは `context-menu` シグナルで、項目を足す・消す・並べ替えるか、メニューを自前のものに替えることができます。

**シグナルと関数は 1.2.8 から使えます。**

## 標準の項目

右クリックした場所によって、次の項目が出ます。押せない項目 (戻る履歴が無いときの「戻る」など) は、灰色で表示されます。

| 右クリックした場所 | 項目 |
|---|---|
| リンクの上 | リンクのアドレスをコピー / 戻る・進む・再読み込み / すべて選択 |
| 画像の上 | 画像をコピー・画像のアドレスをコピー / 戻る・進む・再読み込み / すべて選択 |
| 入力欄の中 | 元に戻す・やり直す / 切り取り・コピー・貼り付け・削除 / すべて選択 |
| それ以外 | 戻る・進む・再読み込み / すべて選択 (文字を選んでいれば、先頭に「コピー」) |

- 表示の言語は、環境変数 `LANG` などの言語の設定に合わせます (日本語・英語)
- 見た目は、GTK のテーマ (明暗・配色・フォント) に合わせます
- コンテンツ保護 ([Settings API](./settings-api-ja.md)) に従います

| コンテンツ保護 | メニューへの影響 |
|---|---|
| `BLINK_CONTENT_POLICY_NO_CONTEXT_MENU` | メニューを出しません。`context-menu` シグナルも出ません |
| `BLINK_CONTENT_POLICY_NO_COPY` | 切り取り・コピー・リンクのアドレスをコピー・画像をコピー・画像のアドレスをコピーを出しません |
| `BLINK_CONTENT_POLICY_NO_PASTE` | 貼り付けを出しません |
| `BLINK_CONTENT_POLICY_NO_IMAGE_SAVE` | 画像をコピー・画像のアドレスをコピーを出しません |
| `BLINK_CONTENT_POLICY_NO_SELECTION` | すべて選択を出しません |

## メニューを変える

`context-menu` シグナルは、メニューを出す直前に出ます。
`blink_context_menu_get_menu()` が返す `GMenu` を変えると、変えた後のメニューが出ます。

```c
static gboolean
on_context_menu (BlinkWebView *view, BlinkContextMenu *menu, gpointer user_data)
{
  /* リンクの上なら、「新しいウィンドウで開く」を先頭に足す */
  if (blink_context_menu_get_context (menu) & BLINK_CONTEXT_MENU_CONTEXT_LINK) {
    GMenu *section = g_menu_new ();
    g_menu_append (section, "新しいウィンドウで開く", "win.open-link-in-new-window");
    g_menu_prepend_section (blink_context_menu_get_menu (menu), NULL,
                            G_MENU_MODEL (section));
    g_object_unref (section);
  }
  return FALSE;  /* BlinkGTK がメニューを出す */
}

/* BlinkWebView を作った後で */
g_signal_connect (view, "context-menu", G_CALLBACK (on_context_menu), NULL);
```

- 項目には、アプリのアクション (`win.…` や `app.…`) をそのまま使えます。メニューは `BlinkWebView` の入ったウィンドウに出るので、ウィンドウやアプリに登録したアクションが見つかります
- 上の例の `win.open-link-in-new-window` は、アプリの側で用意するアクションです。リンクのアドレスは、シグナルの中で `blink_context_menu_get_link_uri()` で取っておきます
- `menu` (`BlinkContextMenu`) は、シグナルのハンドラの中でだけ使えます。後で使う値は、ハンドラの中でコピーしてください

### メニューを自前のものに替える

ハンドラから `TRUE` を返すと、BlinkGTK はメニューを出しません。アプリが自分のメニューを出す場合に使います。

```c
static gboolean
on_context_menu (BlinkWebView *view, BlinkContextMenu *menu, gpointer user_data)
{
  int x, y;
  blink_context_menu_get_position (menu, &x, &y);
  show_my_own_menu (GTK_WIDGET (view), x, y);  /* アプリのメニューを (x, y) に出す */
  return TRUE;  /* BlinkGTK はメニューを出さない */
}
```

### 標準の項目のアクション

標準の項目は、次の名前のアクションです。`context-menu` のハンドラの中で項目を並べ替えるときに、この名前で探せます。アクションはこのメニューの中にだけあり、メニューの外 (ツールバーのボタンなど) からは呼べません。

| アクション | 動き |
|---|---|
| `blink.back` / `blink.forward` / `blink.reload` | 戻る・進む・再読み込み |
| `blink.undo` / `blink.redo` | 入力欄で元に戻す・やり直す |
| `blink.cut` / `blink.copy` / `blink.paste` / `blink.delete` | 切り取り・コピー・貼り付け・削除 |
| `blink.select-all` | すべて選択 |
| `blink.copy-link` | リンクのアドレスをクリップボードにコピー |
| `blink.copy-image` / `blink.copy-image-address` | 画像・画像のアドレスをクリップボードにコピー |

## シグナル

### `context-menu`

```c
gboolean (*context_menu) (BlinkWebView     *web_view,
                          BlinkContextMenu *menu,
                          gpointer          user_data);
```

右クリックメニューを出す直前に出ます。

- 戻り値: `TRUE` = アプリが引き取った (BlinkGTK はメニューを出さない)。`FALSE` = BlinkGTK が (変えた後の) メニューを出す
- ハンドラが複数あるときは、どれかが `TRUE` を返した時点で止まります
- `BLINK_CONTENT_POLICY_NO_CONTEXT_MENU` を設定しているときは出ません

## 関数

### `blink_context_menu_get_menu()`

```c
GMenu *blink_context_menu_get_menu (BlinkContextMenu *menu);
```

出す予定のメニューを返します。標準の項目が、区切り線ごとのセクションに入っています。返り値は BlinkGTK が持っているので、解放しないでください。

### `blink_context_menu_get_context()`

```c
BlinkContextMenuContext blink_context_menu_get_context (BlinkContextMenu *menu);
```

右クリックした場所を、次のフラグの組み合わせで返します。

| フラグ | 意味 |
|---|---|
| `BLINK_CONTEXT_MENU_CONTEXT_DOCUMENT` | いつも付く |
| `BLINK_CONTEXT_MENU_CONTEXT_LINK` | リンクの上 |
| `BLINK_CONTEXT_MENU_CONTEXT_IMAGE` | 画像の上 |
| `BLINK_CONTEXT_MENU_CONTEXT_EDITABLE` | 入力欄の中 |
| `BLINK_CONTEXT_MENU_CONTEXT_SELECTION` | 文字を選んでいる |

### `blink_context_menu_get_link_uri()`

```c
const char *blink_context_menu_get_link_uri (BlinkContextMenu *menu);
```

リンクのアドレスを返します。リンクの上でなければ `NULL` です。

### `blink_context_menu_get_image_uri()`

```c
const char *blink_context_menu_get_image_uri (BlinkContextMenu *menu);
```

画像のアドレスを返します。画像の上でなければ `NULL` です。

### `blink_context_menu_get_selected_text()`

```c
const char *blink_context_menu_get_selected_text (BlinkContextMenu *menu);
```

選んでいる文字 (UTF-8) を返します。選んでいなければ `NULL` です。

### `blink_context_menu_get_position()`

```c
void blink_context_menu_get_position (BlinkContextMenu *menu, int *x, int *y);
```

右クリックした位置を、`BlinkWebView` の座標で返します。不要なほうは `NULL` で構いません。

## WebKitGTK から乗り換える場合

| WebKitGTK | BlinkGTK |
|---|---|
| `WebKitWebView::context-menu` シグナル | `BlinkWebView::context-menu` シグナル (戻り値 `TRUE` で既定のメニューを止める、は同じ) |
| `WebKitContextMenu` と `WebKitContextMenuItem` | `GMenu` (GTK 標準)。項目はアクションで指定する |
| `WebKitHitTestResult` (リンク・画像・入力欄) | `blink_context_menu_get_context()`・`get_link_uri()`・`get_image_uri()` |
| `WebKitContextMenuAction` の標準の動き | `blink.copy` などのアクション (上の表) |

## 関連

- [Signals API](./signals-api-ja.md) — ほかのシグナル
- [Settings API](./settings-api-ja.md) — コンテンツ保護
- [C API リファレンス](./c-api-reference-ja.md) — 全 API の一覧
