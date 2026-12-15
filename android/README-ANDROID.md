# 走り書きメモ Android版

PWA版（このリポジトリの `index.html`）をそのまま表示する WebView アプリです。
手書き入力などの本体機能はPWA版と同一で、ビルド時にリポジトリ直下の
`index.html` / `about.html` / `sw.js` をアプリ資産として同梱します
（`.github/workflows/android-build.yml` の「Web資産」ステップ）。
そのため、PWA版を更新してpushすれば、Android版も次回ビルドで同じ内容になります。

## 音声入力
- WebView内ではブラウザの音声認識（Web Speech API）が使えないため、
  🎤ボタンはAndroid標準の `SpeechRecognizer` に橋渡ししています
  （`window.HandwritingAndroid.startSpeech()` → 結果は
  `window.__onNativeSpeechResult(text)` でWeb側へ返ります）。
- 言語は設定→音声入力タブで指定でき（既定は日本語 ja-JP）、OS標準の認識サービス（通常はGoogleの音声入力）を使います。言語タグはハイフン形式（ja-JP）で渡します（ja_JP形式は認識エンジンに無視されローマ字書き取りになる場合があります）。
  APIキーやLLMは使いません。

## ビルド
- GitHub Actions の「Android APK」ワークフローが `android/**` や
  `index.html` 等のpushで自動実行され、成果物 `handwriting-debug-apk` に
  デバッグAPKが上がります。手動実行（workflow_dispatch）も可能です。
- 署名は `debug.keystore.b64` の固定デバッグ鍵（同期アラームと同じ鍵）を使うため、
  再ビルドしたAPKでそのまま上書きインストールできます。

## 既知の制限（v1.0）
- 画像の共有・保存（Web Share / ダウンロード）はWebViewでは一部動作が
  PWA版と異なる場合があります。
- データ（メモ・設定）はアプリ内のWebViewストレージに保存され、
  PWA版（ブラウザ）とは共有されません。

## 広告（AdMob・現在はテスト広告）

- v1.2 から画面下部に AdMob のバナー広告を表示します。現在は Google 公式のテスト用ID（アプリID・広告ユニットIDとも）を使っているため、収益は発生しません。
- 本番化の手順: AdMob にアプリを登録して自分のアプリIDと広告ユニットIDを取得し、`AndroidManifest.xml` の `com.google.android.gms.ads.APPLICATION_ID` と、`res/layout/activity_main.xml` の `ads:adUnitId` を差し替えるだけです。
- 自分の端末で自分の本番広告をタップすると不正トラフィックと判定される恐れがあるため、本番化後も自分の広告はタップしないでください。

## v1.3 の変更

- 基本設定（自動確定時間・余白・文字解像度・とめはね・文字の太さ）が端末に保存され、再起動後も保持されるようになりました（従来は保存されず初期値に戻っていました）。
- 文字の太さの初期値は画面解像度（物理ピクセル数）に比例します（4.5MP→9px、2px/MP、4〜40pxに制限）。ユーザーが設定で変更した値があればそちらが優先されます。
- 設定に「UI言語」を追加しました（システムの言語／日本語／English、既定はシステムの言語）。

## v1.4 の変更

- 設定に「同期」タブを追加。Googleアカウントでログインし、Googleドライブ内の専用フォルダ「走り書きメモ」に複数のメモを保存して、端末間で開いたり保存したりできます（1メモ=1ファイル、JSON形式）。
- アクセス範囲は drive.file スコープ（このアプリが作成したファイルのみ）。
- Android版の認証は Identity Authorization API（ネイティブ）でアクセストークンを取得してWeb側へ渡します。WebView内ではGoogleのOAuth画面がブロックされるためです。
- 利用にはGoogle Cloudプロジェクト側の初期設定が必要です：Drive APIの有効化、OAuth同意画面、Android用OAuthクライアント（パッケージ名 `com.pluteus.handwriting`、署名SHA-1は SHA1.txt 参照）の登録。Web版（PWA）にはウェブ用OAuthクライアント（承認済みJavaScript生成元 `https://pluteus.github.io`）も必要で、クライアントIDはアプリの同期タブに貼り付けます。

## v1.5 の変更

- 設定ウィンドウを全画面表示にし、「閉じる」「メモをクリア」ボタンを廃止して右上の✕ボタンで閉じる形にしました（設定の適用は✕で行われます）。同期の説明文はヘルプページ（about.html）へ移動しました。
- メモのデフォルトファイル名を年月日時刻（例: 2026-12-15_2307）にしました。
- メモ保存時に先頭ページのスクリーンショットをサムネイルとしてデータファイルに埋め込み、ドライブのメモ一覧でサムネイル表示から選べるようにしました。
