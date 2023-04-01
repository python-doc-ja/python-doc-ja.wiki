# ソースコードからのビルド #

このページでは Python 3.11 のドキュメントをビルドする方法について解説します。別のバージョンでは 3.11 を適宜読み替えて手順を実行してください。

## ディレクトリ構成 ##

```
cpython/                   <- python/cpython をチェックアウトしたもの
   ...
   Doc/                    <- 原文
      locale/ja/           <- 新規に作成する
         LC_MESSAGES/      <- python/python-docs-ja をチェックアウトしたもの
            .tx/config     <- Transifex プロジェクトの設定ファイル
            c-api/         <- 翻訳ファイル (.po ファイル)
            ...
      build/html/          <- 出力されたファイル (任意の場所)
   ...
```

## Python 環境の準備 ##

Python の pip でドキュメントのビルドに必要なツールをインストールしておきます。

```Shell
$ pip install sphinx
$ pip install blurb
$ pip install python-docs-theme
```

## ドキュメントのクローン ##

ドキュメントは [Python GitHub organization](https://github.com/python/) で管理されています。

まずは原文を管理している python/cpython のリポジトリをクローンします。

```Shell
$ git clone https://github.com/python/cpython
$ cd cpython
$ git switch 3.11
```

次に訳文である python/python-docs-ja のリポジトリをクローンします。

このプロジェクトで扱う Sphinx の翻訳機能は `Doc/locale/<翻訳先言語コード>/LC_MESSAGES/` というディレクトリ構成の下にある翻訳済みファイルを利用します。

`python-docs-ja/` は `LC_MESSAGES/` に相当する構成なので、次のようにクローンしてください。

```Shell
$ cd Doc
$ git clone https://github.com/python/python-docs-ja locale/ja/LC_MESSAGES
$ cd locale/ja/LC_MESSAGES
$ git switch 3.11
```

## ビルド ##

最後に翻訳を適用してドキュメントをビルドします。

ビルド結果は `Doc/build/html` 以下に出力されます。
出力される場所を変更するには、最後の build/html の部分を変えてください。

```Shell
## Doc ディレクトリに戻る
$ cd ../../../
$ sphinx-build -j4 -D language=ja -D locale_dirs=locale -D gettext_compact=0 -E . build/html
```

自分が翻訳した結果をビルドして読みたい場合は、 `Doc/locale/ja/LC_MESSAGES/` 以下にある .po ファイルを編集してから再度ビルドしてください。

## 翻訳済みリソースをTransifexからダウンロードする ##

翻訳の成果は Transifex からもダウンロードできます。

## Transifex CLI ##

.po ファイルを一度にダウンロードするには Transifex CLI を使います。

https://developers.transifex.com/docs/cli に従ってバイナリをビルドするか、
https://github.com/transifex/cli/releases から適切なバイナリをダウンロードして PATH を通してください。

`~/.transifexrc` ファイルを以下のように作成します。

```ini
[https://www.transifex.com]
rest_hostname = https://rest.api.transifex.com
token = (API トークン)
```

Transifex 右上のユーザーアイコンから [ユーザー設定](https://www.transifex.com/user/settings/) に進み、[APIトークン](https://www.transifex.com/user/settings/api/) の「トークン生成」をクリックして生成された API トークンを設定ファイルに貼り付けてください。

Python 3.11 の .tx/config は既に設定されていますので、CLI のコマンドを使って .po ファイルをプルできます。

```Shell
cd Doc/locale/ja/LC_MESSAGES/
tx pull -l ja
```

## 自動ビルドに使用されているスクリプト ##
[python / docsbuild-scripts](https://github.com/python/docsbuild-scripts) は、Python ドキュメントを docs.python.org に自動でビルドするために使われているスクリプトです。
