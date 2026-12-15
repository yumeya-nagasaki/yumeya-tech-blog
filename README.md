# yumeya-tech-blog

## このリポジトリについて

Astro + GitHub Pagesを使って、Webサイトを公開したいと思って作りました。

## プログラミングの言語の基礎を学ぼう！

色々なプログラミング言語やフレームワークの基礎が分かるようなWebサイトを目指しています。

## 開発環境構築手順

### 1. devcontainer.json の準備

開発環境は Dev Container を使います。  
最初に `devcontainer.json` を作成しました。

nodeが入っているイメージを使用しています。

以下の拡張機能を導入しています。

- Astro
- Prettier

また、保存時に Prettier を使ってフォーマットする設定を入れています。

### 2. Astroの導入

以下のコマンドを実行して Astro を導入します。  
テンプレートは Starlight というテンプレートを使いました。  
Starlight は Astro 公式の技術ドキュメント用のテンプレートです。  
[Starlight公式サイト](https://starlight.astro.build/ja/)

> [!NOTE]  
> 最初に `.devcontainer` フォルダを作成しているため、直下にプロジェクトを作成できませんでした。`_temp_astro` フォルダ配下にプロジェクトを作成して、そのファイルをディレクトリ直下に移動させています。

```bash
npm create astro@latest _temp_astro -- --template starlight --install
shopt -s dotglob
mv _temp_astro/* .
rmdir _temp_astro
shopt -u dotglob
```

`npm` コマンドのパラメータは以下の通りです。

| パラメータ名            | 説明                                                                                      |
| :---------------------- | :---------------------------------------------------------------------------------------- |
| npm create astro@latest | Astro公式のプロジェクト作成パッケージの最新版を実行します。                               |
| \_temp_astro            | 新規プロジェクトを作成するフォルダ名です。                                                |
| --                      | npm自身に渡すオプションとその後に続くcreate-astroに渡す引数を区切るためのセパレータです。 |
| --template starlight    | テンプレートにStarlightを選択します。                                                     |
| --install               | プロジェクト作成後にnpm installを実行します。                                             |

`shopt` コマンドの各要素の意味は以下の通りです。

| パラメータ名 | 説明                                                         |
| :----------- | :----------------------------------------------------------- |
| shopt        | Bashのシェルオプションを表示・設定する組み込みコマンド       |
| -s           | オプションを有効にする(**set**)                              |
| dotglob      | ドットで始まるファイル名をパス名展開（グロブ）の結果に含める |

> [!NOTE]
> ファイルの移動が完了したら、以下のコマンドで設定を無効にしておきます。
>
> ```bash
> shopt -u dotglob
> ```

### 3. Astroの起動確認

以下のコマンドで開発サーバを起動します。  
`--host` を付けるのは、コンテナのポートフォワーディング経由からも接続可能にするためです。

```bash
npm run dev -- --host
```

起動したら、ポートフォワーディングされたURLにアクセスして、Astroの画面が表示されることを確認します。

### 4. サイト情報の設定

`astro.config.mjs` にサイトの情報を設定します。

- site: GitHubのリポジトリのURL(https://<アカウント名>.github.io)
- base: GitHubのリポジトリ名

### 5. GitHub Actionsの設定

`.github/workflows/deploy.yml` を作成し、ビルドとデプロイを自動化する処理を記載しました。  
`main` リポジトリにプッシュ時、ビルドとデプロイが実行されます。

```yaml
name: Deploy Astro to GitHub Pages

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: false

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout your repository using git
        uses: actions/checkout@v7
      - name: Install, build, and upload your site
        uses: withastro/action@v6

  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v5
```
