# ソースコードからのビルド #
## Python 環境の準備 ##

pip install ができる環境を用意してください。

ほとんどのツールセットは Python 3 に対応していますが、 trainsifex-client がまだ Python 3 に対応していないので、 Python 2 で virtualenv を作ることをお勧めします。

## チェックアウト ##

Python 3.3 の翻訳は BitBucket 上で管理しています。

```
$ hg clone ssh://hg@bitbucket.org/pydocja/cpython-ja
$ cd cpython-ja
$ hg up -r 3.3
```

終わったら、 Doc ディレクトリ内に用意した requirements.txt を使って必要なツールをインストールします。

```
$ cd Doc
$ pip install -r requirements.txt
```

## po のダウンロード ##

**po ファイルは自動化されています**

transifex アカウントを取得しているはずなので、 ~/.transifexrc ファイルを作成します。

```
[https://www.transifex.com]
hostname = https://www.transifex.com
username = <ユーザー名>
password = <パスワード>
```

あとは transifex-client で po をダウンロードします。

```
$ tx pull -l ja
```

hg にコミットして bitbucket に push します。

```
$ hg add locale/ja
$ hg commit locale/ja
```

## ビルド ##

po ファイルを mo にコンパイルしてから、欲しい出力をビルドします。

```
$ sphinx-intl build
$ make html
```
