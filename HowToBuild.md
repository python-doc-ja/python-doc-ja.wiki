# ソースコードからのビルド #
## Python 環境の準備 ##

pip install ができる環境を用意してください。

ほとんどのツールセットは Python 3 に対応していますが、 trainsifex-client がまだ Python 3 に対応していないので、 Python 2 で virtualenv を作ることをお勧めします。

Python 3 を使うときは github の `transifex-client>=0.11b3` か `https://github.com/transifex/transifex-client/archive/master.zip#egg=transifex-client` を使います。 (`>` や `#` があるので bash などではシングルクォートで囲ってください).

## チェックアウト ##

Python 3.5 の翻訳環境は Github 上で管理しています。

```
$ git clone https://github.com/python-doc-ja/cpython-doc-intl
$ git checkout intl-3.5
```

終わったら、 Doc ディレクトリ内に用意した requirements.txt を使って必要なツールをインストールします。

```
$ cd Doc
$ pip install -r requirements.txt
```

## ビルド ##

Sphinx が自動的に po ファイルを mo にコンパイルしてくれます。 (gettext 系のツールが必要)

```
$ make html
```

## 翻訳済みリソースをTransifexからダウンロードしてリポジトリに追加する ##

**このセクションの作業は自動化されています。手動で行わないでください。**

transifex アカウントを取得しているはずなので、 `~/.transifexrc` ファイルを作成します。
`token = ` の部分は必要なので省略しないでください。

```ini
[https://www.transifex.com]
hostname = https://www.transifex.com
token =
username = <ユーザー名>
password = <パスワード>
```

あとは transifex-client で po をダウンロードします。

```
$ tx pull -l ja
```