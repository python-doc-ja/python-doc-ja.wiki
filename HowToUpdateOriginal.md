**この手順は管理者が行うものです。**

## 原文の更新

まずはソースを本家から取得します。
hg pull で本家のソースを取り込み、たぶん分岐しているはずなのでマージしてコミットします。

```
$ hg pull http://hg.python.org/cpython/
$ hg merge
$ hg commit
```

Python 3.5 の場合 (origin=github.com/python/cpython, intl=github.com/python-doc-ja/python-doc-intl):

```
$ git checkout 3.5
$ git pull origin 3.5
$ git checkout intl-3.5 
$ git merge 3.5
$ git push intl intl-3.5
```

pot を作り直して、 transifex に push します。

```
$ make gettext
$ tx push -s
```

pot も git 管理しているので push しておきます。

```
$ git commit locale/pot
$ git push intl intl-3.5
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
transifex-client の以前のバージョンにはバグがあったので、0.11 以降を使ってください。

```
$ tx push -s
```
