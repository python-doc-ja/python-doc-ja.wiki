# ソースコードからのビルド #
## Python 環境の準備 ##

pip install ができる環境を用意してください。

ほとんどのツールセットは Python 3 に対応していますが、 trainsifex-client がまだ Python 3 に対応していないので、 Python 2 で virtualenv を作ることをお勧めします。

Python 3 を使うときは github の `transifex-client>=0.11b3` か `https://github.com/transifex/transifex-client/archive/master.zip#egg=transifex-client` を使います。 (`>` や `#` があるので bash などではシングルクォートで囲ってください).

## チェックアウト ##

Python 3 の翻訳は BitBucket 上で管理しています。

```
$ hg clone ssh://hg@bitbucket.org/pydocja/cpython-ja
$ cd cpython-ja
$ hg up -r 3.4
```

終わったら、 Doc ディレクトリ内に用意した requirements.txt を使って必要なツールをインストールします。

```
$ cd Doc
$ pip install -r requirements.txt
```

## ビルド ##

po ファイルを mo にコンパイルしてから、欲しい出力をビルドします。

```
$ sphinx-intl build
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

hg にコミットして bitbucket に push します。

```
$ hg add locale/ja
$ hg commit locale/ja
```