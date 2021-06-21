# Welcome !

azureml-cheatsheets は Markdown ベースで作成される静的サイトです。翻訳作業も基本的には Markdown 上で行います。

## 0 Required Software
- Docker Desktop
- Visual Studio Code
- Remote Container 拡張機能
- GitHub アカウント

## 1. コードを Clone

```bash
git clone -b japanese-contrib-markdown https://github.com/konabuta/azureml-cheatsheets.git
```

## 2. Remote Container 接続
パレットより `Remote-Containers: Open Folder in Containers ...`  を選択し Remote Container に接続

内部的には `.devcontainer/devcontainer.json` の `postCreateComand` にあるように `website` フォルダの `package.json` を見て必要なパッケージをインストールしています。

## 3. 開発サーバーの起動
Docusaurus の開発サーバーは単一のロケールでしか起動できません。(本番は複数ロケールに対応)

```bash
cd website
