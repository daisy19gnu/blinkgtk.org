# BlinkGTK API リファレンスマニュアル(目次)

**作成者**: BlinkGTK Project
**対象**: BlinkGTK API バージョン 0.1(製品バージョン v1.2 系)/ Chromium 154 baseline

[English](./00-index-en.md)

BlinkGTK を GTK4 アプリケーションに組み込むための API リファレンスです。
日本語版を正とし、英語版がこれに追随します。

> パス・パッケージ名中の `0.1` は **API バージョン**です(GTK4 の `gtk-4.0` と
> 同じ規約)。製品バージョン(v1.1.0 等)とは独立で、互換性のない API 変更時に
> のみ変わります。

## したいことから探す

| したいこと | ページ |
|---|---|
| **やりたいことから関数名を引く (逆引き)** | [逆引きリファレンス](./howto-index-ja.md) |
| ページを読み込む・戻る・進む | [Navigation API](./navigation-api-ja.md) |
| 読み込み完了・タイトル変更などを受け取る | [Signals API](./signals-api-ja.md) |
| 再起動せずに描画経路を切り替える | [描画経路のライブ切替と引き継ぎメタ](./render-path-handoff-ja.md) |
| 縦書きの版面 (列境界・行送り・行数) を読む | [縦書き multicol の版面メトリクス (verticalFlowMetrics)](./vertical-flow-metrics-ja.md) |
| JavaScript・画像・User-Agent・Cookie を設定する | [Settings API](./settings-api-ja.md) |
| GPU モード・コンテンツ保護 (コピー禁止など) | [Settings API — モードとポリシー](./settings-api-ja.md) |
| ページ内を検索する・表示を拡大する | [ページ内検索とズーム](./page-search-zoom-ja.md) |
| 独自 URL スキーム (`ebook://` 等) を作る | [アプリ連携 API](./app-integration-api-ja.md) |
| ページの JavaScript と C でメッセージをやり取りする | [アプリ連携 API](./app-integration-api-ja.md) |
| 全ページにスクリプト・CSS を注入する | [アプリ連携 API](./app-integration-api-ja.md) |
| ダイアログ・ファイル選択・ダウンロード・認証を自前 UI にする | [UI ハンドラ API](./ui-handlers-api-ja.md) |
| 右クリックメニューに項目を足す・自前のメニューに替える | [右クリックメニュー API](./context-menu-api-ja.md) |
| 位置情報・通知などの権限要求に応答する | [Signals API — permission-request](./signals-api-ja.md) |
| Chrome DevTools でデバッグする | [DevTools API](./devtools-api-ja.md) |
| スクリーンリーダ (Orca 等) から読めるようにする | [アクセシビリティ API](./accessibility-api-ja.md) |
| 環境変数で挙動を切り替える | [環境変数リファレンス](./environment-variables-ja.md) |
| ウィジェットとしての `BlinkWebView` | [BlinkWebView](./blink-web-view-ja.md) |
| 全 API を一覧で見る | [C API リファレンス](./c-api-reference-ja.md) |

## ページ一覧

| ページ | 内容 |
|---|---|
| [`01-overview-lifecycle-ja.md`](./01-overview-lifecycle-ja.md) | 概観とライフサイクル (初期化・メインループ・終了) |
| [`howto-index-ja.md`](./howto-index-ja.md) | 逆引き — 目的から関数を探す |
| [`navigation-api-ja.md`](./navigation-api-ja.md) | URL / HTML の読み込み、履歴、リロード |
| [`signals-api-ja.md`](./signals-api-ja.md) | GObject シグナル (load-changed / title-changed / permission-request 等) |
| [`render-path-handoff-ja.md`](./render-path-handoff-ja.md) | 描画経路のライブ切替 (BlinkShift) と引き継ぎメタ |
| [`vertical-flow-metrics-ja.md`](./vertical-flow-metrics-ja.md) | 縦書き multicol の版面メトリクス (verticalFlowMetrics) |
| [`settings-api-ja.md`](./settings-api-ja.md) | 実行時設定・GPU モード・コンテンツポリシー |
| [`page-search-zoom-ja.md`](./page-search-zoom-ja.md) | ページ内検索・ズーム |
| [`app-integration-api-ja.md`](./app-integration-api-ja.md) | カスタムスキーム・JS↔C メッセージング・スクリプト注入 |
| [`ui-handlers-api-ja.md`](./ui-handlers-api-ja.md) | JS ダイアログ・ファイル選択・ダウンロード・HTTP 認証・証明書 |
| [`context-menu-api-ja.md`](./context-menu-api-ja.md) | 右クリックメニュー (標準の項目・context-menu シグナル) |
| [`devtools-api-ja.md`](./devtools-api-ja.md) | Chrome DevTools 連携 |
| [`accessibility-api-ja.md`](./accessibility-api-ja.md) | アクセシビリティ (スクリーンリーダ・AT-SPI) |
| [`environment-variables-ja.md`](./environment-variables-ja.md) | 公開サポート環境変数の正リスト |
| [`blink-web-view-ja.md`](./blink-web-view-ja.md) | `BlinkWebView` ウィジェット |
| [`c-api-reference-ja.md`](./c-api-reference-ja.md) | 全 C API の一覧 |

各ページは日本語 (`-ja.md`) と英語 (`-en.md`) の対で提供されます。

## 起草予定

| 章 | 状態 |
|---|---|
| GObject Introspection / 言語バインディング (PyGObject / GJS / Vala) | 起草予定 |
| バージョニングと互換性 (SONAME / API 版数 / 安定性) | 起草予定 |

## 記載の正確性について

このリファレンスは機械検証されています。

- 記載されたすべての API が、配布物のヘッダと共有ライブラリに実在すること
- ヘッダのすべての公開 API が、いずれかのページに記載されていること
  (実験的 API は理由付きで除外リストに登録)
- 完全なコード例がコンパイルできること

## 関連

- インストール・依存: 配布物同梱の `INSTALL.md`、および blinkgtk-dist リポジトリ
- 環境変数は「公開サポート / エスケープハッチ / 内部診断」の 3 区分。内部診断 env は無保証・サポート対象外です。
