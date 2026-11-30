# Canoe Training Manager - GitHub Pages用ファイル

## 公開ファイル
- index.html : アプリ本体（v3.4.2をベースにPWA対応を追加）
- manifest.webmanifest : ホーム画面追加用設定
- service-worker.js : アプリ本体のキャッシュ
- icons/ : アプリアイコン

## GitHub Pagesでの公開
1. GitHubで新しいPublic repositoryを作成（例: canoe-training-manager）
2. このZIPを解凍し、中のファイルとiconsフォルダをリポジトリ直下にアップロード
3. Repository Settings > Pages > Deploy from a branch > main > /(root) > Save
4. 公開URL: https://jg-canoetrainingteam.github.io/canoe-training-manager/

## 注意
- GitHub Pagesにアップロードするのはアプリのプログラムのみ。選手の記録やバックアップJSONはアップロードしない。
- 各端末の記録はブラウザ内に保存されるため、ブラウザデータ消去・機種変更に備えてJSONバックアップを定期的に取る。
- 同じ端末・同じブラウザ・同じURLで利用する。
- 公開前に学校の情報管理ルールを確認する。
