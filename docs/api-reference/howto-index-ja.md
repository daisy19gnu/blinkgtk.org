# 逆引きリファレンス — 「したいこと」から関数を探す

**作成者**: BlinkGTK Project

[English](./howto-index-en.md) | [API 目次](./00-index-ja.md)

やりたいことから関数名を引くための索引です。使い方・引数・完全なコード例は
「詳細」列のページを参照してください。記載されている関数はすべて、配布物の
ヘッダと共有ライブラリに実在することを機械検証しています。

## 起動と終了

| したいこと | 関数 | 詳細 |
|---|---|---|
| Chromium リソース (icudtl.dat 等) の場所を教える | `blink_gtk_set_resources_path()` / `blink_gtk_set_icu_data_path()` | [C API](./c-api-reference-ja.md) |
| エンジンを初期化する (GTK より先に呼ぶ) | `blink_gtk_init()` | [C API](./c-api-reference-ja.md#blink_gtk_initargc-argv) |
| メインループを回す・止める | `blink_gtk_run_main_loop()` / `blink_gtk_quit_main_loop()` | [C API](./c-api-reference-ja.md#blink_gtk_run_main_loop) |
| 終了処理をする | `blink_gtk_shutdown()` | [C API](./c-api-reference-ja.md#blink_gtk_shutdown) |
| BlinkGTK / Chromium のバージョンを調べる | `blink_gtk_get_version()` / `blink_gtk_get_chromium_version()` | [C API](./c-api-reference-ja.md) |
| 不具合報告に貼る版数を得る (build 番号込み) | `blink_gtk_get_version_full()` | [C API](./c-api-reference-ja.md) |

## 表示する

| したいこと | 関数 | 詳細 |
|---|---|---|
| WebView を作る | `blink_web_view_new()` | [C API](./c-api-reference-ja.md#blink_web_view_new) |
| 描画経路を指定する・調べる | `blink_gtk_set_gpu_mode()` (**init より前**) / `blink_web_view_get_gpu_mode()` | [Settings API](./settings-api-ja.md) |
| URL を開く | `blink_web_view_load_uri()` | [C API](./c-api-reference-ja.md#blink_web_view_load_uri) |
| HTML 文字列をそのまま表示する | `blink_web_view_load_html()` | [C API](./c-api-reference-ja.md#blink_web_view_load_html) |
| 戻る・進む (可否の確認も) | `blink_web_view_go_back()` / `blink_web_view_go_forward()` / `blink_web_view_can_go_back()` / `blink_web_view_can_go_forward()` | [Navigation API](./navigation-api-ja.md#blink_web_view_go_back) |
| 再読み込みする・読み込みを中止する | `blink_web_view_reload()` / `blink_web_view_stop()` | [Navigation API](./navigation-api-ja.md#blink_web_view_reload) |
| 現在の URL・タイトルを取る | `blink_web_view_get_uri()` / `blink_web_view_get_title()` | [C API](./c-api-reference-ja.md#blink_web_view_get_uri) |
| 読み込み中かどうか・進捗を知る | `blink_web_view_is_loading()` / `blink_web_view_get_estimated_load_progress()` | [C API](./c-api-reference-ja.md#blink_web_view_is_loading) |

## ページと対話する

| したいこと | 関数 | 詳細 |
|---|---|---|
| C から JavaScript を実行する | `blink_web_view_execute_javascript()` | [アプリ連携 API](./app-integration-api-ja.md#blink_web_view_execute_javascript) |
| ページの JavaScript から C にメッセージを受ける | `blink_web_view_register_message_handler()` / `blink_web_view_unregister_message_handler()` | [アプリ連携 API](./app-integration-api-ja.md#blink_web_view_register_message_handler) |
| C からページの JavaScript にメッセージを送る | `blink_web_view_send_message_to_page()` | [アプリ連携 API](./app-integration-api-ja.md#blink_web_view_send_message_to_page) |
| 全ページにスクリプト・CSS を注入する | `blink_web_view_inject_user_script()` / `blink_web_view_inject_user_stylesheet()` / `blink_web_view_remove_all_user_scripts()` | [アプリ連携 API](./app-integration-api-ja.md#blink_web_view_inject_user_script) |
| 独自 URL スキーム (`myapp://` 等) を作る | `blink_web_view_register_custom_scheme()` | [アプリ連携 API](./app-integration-api-ja.md#blink_web_view_register_custom_scheme) |
| 独自スキームでバイナリ (画像等) を MIME 付きで返す | `blink_web_view_register_custom_scheme_full()` | [アプリ連携 API](./app-integration-api-ja.md#blink_web_view_register_custom_scheme_full) |

## 見た目と操作

| したいこと | 関数 | 詳細 |
|---|---|---|
| 右クリックメニューに項目を足す / 自前のメニューに替える | `context-menu` シグナル / `blink_context_menu_get_menu()` / `blink_context_menu_get_context()` (1.2.8 以降) | [右クリックメニュー API](./context-menu-api-ja.md#context-menu) |
| 表示を拡大・縮小する | `blink_web_view_set_zoom_level()` / `blink_web_view_get_zoom_level()` | [ページ内検索とズーム](./page-search-zoom-ja.md#blink_web_view_set_zoom_level) |
| スクリーンリーダ (Orca 等) から頁を読めるようにする / 有効かを調べる | `blink_gtk_set_accessibility_enabled()` / `blink_gtk_get_accessibility_enabled()` / `blink_web_view_get_accessibility_enabled()` (1.2.8 以降) | [アクセシビリティ API](./accessibility-api-ja.md#blink_gtk_set_accessibility_enabled) |
| ページ内を検索する | `blink_web_view_find_in_page()` / `blink_web_view_stop_finding()` | [ページ内検索とズーム](./page-search-zoom-ja.md#blink_web_view_find_in_page) |
| 明朝・ゴシック・等幅の書体を変える / 最小文字サイズを決める | `blink_web_view_set_font_family()` / `blink_web_view_set_minimum_font_size()` (1.2.3-build2 以降) | [Settings API](./settings-api-ja.md#フォント) |
| 既定のフォントサイズ・エンコーディングを変える | `blink_web_view_set_default_font_size()` (1.2.3 以降) / `blink_web_view_set_default_encoding()` (1.2.3 以降。文字コードの指定も自動判定も無いページだけ) | [Settings API](./settings-api-ja.md#setter-の反映-122-までと-123-以降) |
| 全画面 (Fullscreen API) 要求に応答する | `blink_web_view_set_fullscreen_handler()` / `blink_web_view_exit_fullscreen()` / `blink_web_view_is_fullscreen()` | [UI ハンドラ API](./ui-handlers-api-ja.md#blink_web_view_set_fullscreen_handler) |
| 描画キャンバスの大きさを指定する | `blink_web_view_set_canvas_size()` | [C API](./c-api-reference-ja.md) |

## 設定を変える

| したいこと | 関数 | 詳細 |
|---|---|---|
| JavaScript を無効・有効にする | `blink_web_view_set_javascript_enabled()` / `blink_web_view_get_javascript_enabled()` (1.2.3 以降で反映) | [Settings API](./settings-api-ja.md#blink_web_view_set_javascript_enabled) |
| 画像の読み込みを止める・戻す | `blink_web_view_set_images_enabled()` / `blink_web_view_get_images_enabled()` (1.2.3 以降で反映) | [Settings API](./settings-api-ja.md#blink_web_view_set_images_enabled) |
| localStorage を無効・有効にする | `blink_web_view_set_local_storage_enabled()` / `blink_web_view_get_local_storage_enabled()` (1.2.3 以降で反映) | [Settings API](./settings-api-ja.md#blink_web_view_set_local_storage_enabled) |
| User-Agent を変える・調べる | `blink_web_view_set_user_agent()` / `blink_web_view_get_user_agent()` | [Settings API](./settings-api-ja.md#blink_web_view_set_user_agent) |
| Cookie を読む・書く・全部消す | `blink_web_view_get_cookies()` / `blink_web_view_set_cookie()` / `blink_web_view_delete_all_cookies()` | [C API](./c-api-reference-ja.md#blink_web_view_get_cookies) |

## UI を自前にする

| したいこと | 関数 | 詳細 |
|---|---|---|
| alert / confirm / prompt を自前ダイアログにする | `blink_web_view_set_javascript_dialog_handler()` | [UI ハンドラ API](./ui-handlers-api-ja.md#blink_web_view_set_javascript_dialog_handler) |
| ファイル選択 (`<input type="file">`) を自前 UI にする | `blink_web_view_set_file_chooser_handler()` / `blink_web_view_file_chooser_response()` | [UI ハンドラ API](./ui-handlers-api-ja.md#blink_web_view_set_file_chooser_handler) |
| ファイルをダウンロード・保存する / 進捗を出す / 取り消す | `blink_web_view_set_download_handler()` と `download-started` の `BlinkDownload` (`blink_download_cancel()` など、1.2.3-build2 以降) | [UI ハンドラ API — ダウンロード](./ui-handlers-api-ja.md#ダウンロード) |
| HTTP 認証 (Basic 等) に応答する | `blink_web_view_set_auth_handler()` + `blink_web_view_auth_response()` (1.2.3-build2 以降) | [UI ハンドラ API — HTTP 認証](./ui-handlers-api-ja.md#http-認証) |
| 証明書エラーの扱いを自分で決める | `blink_web_view_set_certificate_error_handler()` | [UI ハンドラ API](./ui-handlers-api-ja.md#blink_web_view_set_certificate_error_handler) |
| 位置情報・通知などの権限要求に応答する | `blink_permission_request_get_type_name()` / `blink_permission_request_allow()` / `blink_permission_request_deny()` | [Signals API](./signals-api-ja.md) |
| 権限要求に後から答える / 要求元を見る / 決定を覚える | `blink_permission_request_ref()` / `_get_origin()` / `_set_remember()` / `blink_web_view_get_permission_state()` (1.2.3-build2 以降) | [Signals API](./signals-api-ja.md#権限要求-permission-request) |
| リンクをシステムのブラウザで開く / 移動を止める / 新しいウィンドウを別のビューで開く | `decide-navigation` シグナルと `blink_navigation_decision_open_external()` / `blink_navigation_decision_ignore()` / `blink_navigation_decision_create_view()` (1.2.3-build2 以降) | [Signals API](./signals-api-ja.md#decide-navigation-v123-build2-以降) |

## 保存と出力

| したいこと | 関数 | 詳細 |
|---|---|---|
| ページを PDF にする | `blink_web_view_print_to_pdf_with_options()` (用紙・余白・範囲) / `blink_web_view_print_to_pdf()` (1.2.3-build2 以降) | [C API](./c-api-reference-ja.md) |
| 表示内容を PNG に保存する | `blink_web_view_capture_screenshot()` / `blink_web_view_capture_screenshot_async()` | [C API](./c-api-reference-ja.md#blink_web_view_capture_screenshot) |
| コピー・保存・印刷を禁止する (電子書籍・キオスク) | `blink_web_view_set_content_policy()` / `blink_web_view_get_content_policy()` | [Settings API](./settings-api-ja.md) |

## 開発とデバッグ

| したいこと | 関数 | 詳細 |
|---|---|---|
| Chrome DevTools を開く・閉じる | `blink_web_view_open_devtools()` / `blink_web_view_close_devtools()` | [DevTools API](./devtools-api-ja.md#blink_web_view_open_devtools) |
| DevTools の URL を取って別ブラウザから見る | `blink_web_view_get_devtools_url()` | [DevTools API](./devtools-api-ja.md#blink_web_view_get_devtools_url) |
| DevTools UI の言語を変える | `blink_gtk_set_devtools_locale()` / `blink_gtk_get_devtools_locale()` | [DevTools API](./devtools-api-ja.md#blink_gtk_set_devtools_locale--blink_gtk_get_devtools_locale) |
| テスト用にマウス入力を注入する | `blink_web_view_inject_test_input()` | [C API](./c-api-reference-ja.md#blink_web_view_inject_test_input) |
| 測りたい区間の両端にトレースの目印を打つ | `blink_gtk_trace_mark()` (v1.2.3 以降) | [C API](./c-api-reference-ja.md#blink_gtk_trace_mark) |

## この索引に載っていない関数

公開ヘッダの全関数 (非推奨・実験的なものを含む) は
[C API リファレンスの全関数索引](./c-api-reference-ja.md) にあります。
シグナル (load-changed / title-changed / permission-request 等) は
[Signals API](./signals-api-ja.md) を参照してください。

## 変更履歴

| 日付 | 内容 |
|---|---|
| 2026-07-30 | 初版 |
