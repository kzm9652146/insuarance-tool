# INSIGHT — Insurance Navigator / PWA

## iPhoneでホーム画面アプリとして使う手順

### 1. GitHubにアップロード
1. GitHubにログインし、右上の `+` → `New repository` を選択。
2. Repository nameを `insight-insurance-navigator` にする。
3. 公開設定は **Public** を選ぶ（GitHub Pagesの無料公開を簡単にするため）。
4. `Create repository` を押す。
5. このZIPを展開し、中にあるファイル・フォルダ一式（index.html、manifest.webmanifest、sw.js、icons）をリポジトリ直下へアップロードする。
   - GitHubの `Add file` → `Upload files` を選び、ファイルとiconsフォルダをまとめてドラッグ＆ドロップ。
6. `Commit changes` を押す。

### 2. GitHub Pagesを有効化
1. リポジトリの `Settings` → `Pages` を開く。
2. `Build and deployment` の `Deploy from a branch` を選ぶ。
3. Branchを `main`、Folderを `/(root)` にして `Save`。
4. 数分待つと `https://あなたのGitHubユーザー名.github.io/insight-insurance-navigator/` が公開される。

### 3. iPhoneに追加
1. iPhoneの **Safari** で上記URLを開く（ChromeではなくSafari推奨）。
2. 共有ボタン（四角から上矢印）をタップ。
3. `ホーム画面に追加` を選択。
4. 表示名がINSIGHTであることを確認して `追加`。
5. ホーム画面のINSIGHTアイコンから起動。

## このPWA版の機能
- iPhoneホーム画面からstandalone表示で起動
- Service Workerによる静的ファイルのキャッシュ（初回アクセス後の再表示補助）
- 顧客・契約・比較・簡易計算機能
- データは引き続き端末内ブラウザのlocalStorageに保存

## 大切なセキュリティ上の注意
この版にはログイン・クラウドDB・サーバー側アクセス制御がありません。データはこの端末・ブラウザ内だけに保存され、別端末とは同期されません。GitHub Pagesにアップロードするのはアプリのプログラムだけにしてください。顧客名、住所、電話番号、保険証券画像、健康情報など実顧客の情報をGitHubへアップロードしないでください。また、現段階では実顧客の個人情報をアプリに入力しないでください。

## 次の開発フェーズ
- Supabase Authによるログイン
- 顧客・契約データのクラウド保存とユーザー単位のアクセス制御（RLS）
- データのバックアップ・エクスポート・削除
- 正式な制度計算仕様の検証
- 契約比較項目の拡張、PDF出力

このPWAは現時点ではMVPです。制度計算は概算・ヒアリング補助に限定し、正式な顧客説明や契約判断の根拠として使用しないでください。
