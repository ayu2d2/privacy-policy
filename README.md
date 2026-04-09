# プライバシーポリシー（GitHub Pages）

このリポジトリは、アプリ公開用のプライバシーポリシーを GitHub Pages で公開する最小構成です。

## ファイル構成

- `index.html`: プライバシーポリシー本文
- `privacy-en.html`: 英語版プライバシーポリシー本文
- `styles.css`: ページスタイル

## 公開手順

1. GitHub で新しいリポジトリを作成する（例: `privacy-policy`）。
2. このフォルダの内容をコミットして push する。
3. GitHub のリポジトリ画面で `Settings` -> `Pages` を開く。
4. `Source` を `Deploy from a branch` にする。
5. `Branch` を `main` / `/ (root)` にして `Save`。
6. 数分待つと公開 URL が表示される。

公開 URL 例:

- `https://<your-github-id>.github.io/privacy-policy/`

## App Store Connect 設定

- App Privacy またはアプリ情報のプライバシーポリシー URL に、上記の公開 URL を設定してください。
- アプリ内にも「プライバシーポリシー」リンクを設置してください。

## 先に編集すべき項目

- 必要であれば問い合わせ窓口（メールアドレス等）を `index.html` / `privacy-en.html` に追記する。
- 外部 SDK（解析・広告・クラッシュレポート等）を使う場合は、該当情報を追記する。
