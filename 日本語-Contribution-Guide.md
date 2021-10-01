# Welcome !

azureml-cheatsheets は docusaurus で構築された静的サイトです。基本的には Markdown を編集して翻訳作業を行います。

<br>

## 開発環境の準備
### 0. Required Software
- Docker Desktop
- Visual Studio Code
- Remote Container 拡張機能
- GitHub アカウント


### 1. コードを Clone (japanese-contrib-markdown ブランチ)

```bash
git clone -b japanese-contrib-markdown https://github.com/konabuta/azureml-cheatsheets.git
```

### 2. Remote Container 接続
ローカルPCの Docker Desktop が起動していることを確認する。
次に、VSCode のパレットより `Remote-Containers: Open Folder in Containers ...`  から `azureml-cheatsheets` フォルダを選択し Remote Container に接続する。

- 内部的には `.devcontainer/devcontainer.json` の `image` の Dockerイメージからコンテナを作成し、postCreateComand` のコマンドを実行し `website` フォルダの `package.json` を見て必要なパッケージをインストールしています。

### 3. 開発サーバーの起動
Docusaurus の開発サーバーは単一のロケールでしか起動できません。(本番は複数ロケールに対応)

```bash
cd website
yarn run start -- --locale ja
```
<br>

## 翻訳対象ドキュメント
**各自担当するファイルの担当欄に名前を入れてください**
- パス : `azureml-cheatsheets/website/i18n/ja/docusaurus-plugin-content-docs/current/cheatsheets/python/v1`
- ファイル一覧

|  ファイル  |  コンテンツ  | 担当 |
| ---- | ---- | ---- |
|cheatsheet.md|Cheat Sheet|rsk800|
|workspace.md|Workspace|k14|
|installation.md|Installation|rsk800|
|script-run-config.md|Running Code in the Cloud|rsk800|
|compute-targets.md|Compute Target|konabuta|
|logging.md|Metrics|rsk800|
|environment.md|Environment|k14i|
|distributed-training.md|Distributed GPU Training|rsk800|
|run-history.md|Run History|k14i|
|ci-dev|Developing on Azure ML|konabuta|
|data|Data|rsk800|
|debugging|Debugging|rsk800|
|troubleshooting|Troubleshooting|rsk800|
|docker-build|Azure ML Containers|konabuta|

### Branch 戦略
(Translator)
- `japanese-contrib-markdown` をベースに各自開発を進める (新しいブランチを切りましょう)
- `japanese-contrib-markdown` に対して Pull request を送る

(Admin)
- `japanese-contrib-markdown` から不要なファイルを削除し、`japanese-contrib` にマージ。その後、本家 Azure/azureml-cheatsheeets に Pull Request を送る。
- `japanese-main` (forked from `japanese-contrib-markdown`) を日本語 Web サイトの一時的なホスト用ブランチにする。

### Pull Request のローカルでのチェックアウト

```shell
git fetch origin pull/ID/head:BRANCHNAME   # ID は Pull Request の番号
git checkout BRANCHNAME
```

※ 参考 : [プルリクエストをローカルでチェック アウトする](https://docs.github.com/ja/github/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/checking-out-pull-requests-locally)

<br>

## その他
- 基本的には[製品ドキュメント](https://docs.microsoft.com/ja-JP/azure/machine-learning/)の用語や言い回しと同等にする。
- 冒頭の`このコンテンツはお使いの言語では利用できません。`は削除する。
- 日本語と英語に間に半角スペースを入れる。(2021-06-29 追記)
