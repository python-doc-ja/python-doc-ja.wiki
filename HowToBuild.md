# ソースコードからのビルド #

ここの解説は Python 3.6 のドキュメント向けに書きますが、別のバージョンでは 3.6 や 36 などのバージョン番号を適宜読み替えて手順を実行してください。

## Python 環境の準備 ##

pip install ができる環境を用意してください。

Python 2.7 および 3.6 の翻訳に使うツールはすべて Python 3 に対応しています。

## ディレクトリ構成 ##

```
cpython-doc-intl/         <- cpython-doc-intl をチェックアウトしたもの
   ...
   Doc/                   <- 原文に日本語版用の差分を加えたもの
      locale/             <- py36-locale をチェックアウトしたもの
         .tx/config       <- Transifex プロジェクトの設定ファイル
         ja/LC_MESSAGES/  <- Transifex からダウンロードした翻訳ファイル (.po ファイル)
   ...
```

## チェックアウト ##

Python 3.6 の翻訳環境は Github 上で管理しています。

```
$ git clone https://github.com/python-doc-ja/cpython-doc-intl
$ cd cpython-doc-intl
$ git checkout intl-3.6
```

ドキュメントのビルドに必要なツールをインストールします。

```
$ pip install sphinx
$ pip install blurb
$ pip install transifex-client
```

## 翻訳済みリソースをTransifexからダウンロードする ##

transifex アカウントを取得して、 `~/.transifexrc` ファイルを作成します。
`token = ` の部分は必要なので省略しないでください。

```ini
[https://www.transifex.com]
hostname = https://www.transifex.com
token =
username = <ユーザー名>
password = <パスワード>
```

GitHub で管理している Transifex プロジェクトの設定ファイルを取得し、 transifex-client で .po ファイルをダウンロードします。
ダウンロードした .po ファイルは Doc/locale/ja/LC_MESSAGES/ に保存されます。

```
$ cd Doc
$ git clone https://github.com/python-doc-ja/py36-locale locale
$ cd locale
$ tx pull -l ja
```

## ビルド ##

最後に翻訳を適用してドキュメントをビルドします。
ビルド結果は Doc/build/html 以下に出力されます。

```
## Doc ディレクトリに戻る
$ cd ..
$ sphinx-build -j4 -D language=ja -D locale_dirs=locale -D gettext_compact=0 -A versionswitcher=1 -E -d build/doctrees . build/html
```

自分が翻訳した結果をビルドして読みたい場合は、 Doc/locale/ja/LC_MESSAGES/ 以下にある .po ファイルを編集してから再度ビルドしてください。