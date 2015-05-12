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

## 原文の更新 ##

**この手順は管理者が行うものです。**

まずはソースを本家から取得します。
hg pull で本家のソースを取り込み、たぶん分岐しているはずなのでマージしてコミットします。

```
$ hg pull http://hg.python.org/cpython/
$ hg merge
$ hg commit
```

pot を作り直して、 transifex に push します。

```
$ make gettext
$ tx push -s
```

## 新バージョン対応 ##

Python の新しいバージョン (執筆時点では次は 3.4) が出た時に行う手順です。

**この手順は管理者が行うものです**

### Transifex にプロジェクトを作る ###

プロジェクトの名前空間が無いので、 Python 本家で翻訳が始まった時に邪魔しないように、 python-33-ja のようなプロジェクト名を利用します。

python-doc-ja という組織でプロジェクトを作成後、組織の管理画面で翻訳メモリの共有を行い、プロジェクトの管理画面で翻訳メモリから自動で翻訳文を埋める設定をします。これで、前のバージョンから変わってない部分が自動で埋められるようになります。

### カスタマイズ部分のマージ ###

日本語プロジェクト向けにテンプレート等をカスタマイズしているので、それを取り込みます。

```
$ hg pull http://hg.python.org/cpython/
$ hg up -r 3.4
$ hg merge -r 3.3
$ hg commit
$ make gettext
```

### .tx/config の設定 ###

.tx/config の内容が前のバージョンのままになっているので、作り直します。

```
$ rm -rf .tx
$ sphinx-intl --transifex-project-name=python-34-ja create-txconfig
$ sphinx-intl --transifex-project-name=python-34-ja update-txconfig-resources
```

### transifex への push ###

作成したリソースをアップロードします。
本来、存在しないリソースをアップロードすると自動で生成されるはずなのですが、 transifex-client 0.10 にはバグがあるので、次のバージョンがリリースされるまでは github から最新版をインストールして使ってください。

```
$ tx push -s
```