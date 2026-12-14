# マイステップガイド：Spec更新からmainマージまで

git＋Copilotは「コパ」と呼ぶ。

## 手順

1. Specを最新にする
   - `git switch Spec`
   - `git pull origin Spec`
   - `git status` で未コミットの変更がないか確認する

2. コパの指摘を確認する
   - GitHubのPull RequestでCopilotのレビューコメントを開く
   - 指摘ごとに「直す／直さない理由を残す」を決める

3. 修正してpushする
   - 対象ファイルを修正する
   - `git diff` で変更内容を確認する
   - `git add <対象ファイルのパス>` で対象ファイルを指定してステージし、`git commit`、`git push origin Spec` の順に実行する

4. 内容をチェックする
   - GitHubでPull Requestの「Files changed」を見る
   - コパの指摘が解消されているか確認する
   - 誤字、リンク切れ、書式崩れがないか確認する
   - 必要ならコパに再レビューを依頼する

5. mainにマージする
   - チェック完了後、Pull Requestをmainへマージする
   - ローカルで `git switch main`、`git pull origin main` を実行する
   - 次回更新時は、最新のmainからSpecを作り直すか、Specをmainに追随させる

## 定期更新

- この研究は週1回以上、同じ手順で更新する。
