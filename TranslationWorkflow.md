# 翻訳のワークフロー

この文書では PEP 545 の accept に伴う新ワークフローの設計・運用について記述する。

## 設計

2017/12/22 時点での翻訳プロジェクトの責務は次の2点。

* カタログテンプレート (.pot ファイル) の生成、翻訳サービスへのアップロード、履歴管理
* カタログ (.po ファイル) の翻訳サービスからの取得と [python-docs-ja](https://github.com/python/python-docs-ja) への push

翻訳サービスは引き続き Transifex を利用する。

## ワークフロー概要

以下の順番で1日1回の頻度で実行する。
日次実行の仕組みは Travis CI の [cron job](https://docs.travis-ci.com/user/cron-jobs/) 機能を利用する。
(Circle CI も検討したが、1500h/month のビルド時間の制限に収まらなかったため断念した。)

1. カタログの更新と反映
1. カタログテンプレートの生成、 Transifex へのアップロード、履歴管理

この順序にした理由は、カタログテンプレートのアップロードで翻訳率が下がる可能性があるため。

## カタログテンプレートの生成、 Transifex へのアップロード、履歴管理

https://github.com/python/cpython を fork した https://github.com/python-doc-ja/cpython-doc-catalog レポジトリで管理する。

* cpython レポジトリ
  * 2.7 ブランチ
  * 3.6 ブランチ
* cpython-doc-catalog レポジトリ
  * catalog-2.7 ブランチ (2.7 ブランチから分岐したブランチ)
  * catalog-3.6 ブランチ (3.6 ブランチから分岐したブランチ)

### ディレクトリ構成

```
python-doc-catalog # python-doc-catalog を clone
  `- Doc/
       `- locales/
            `- .tx/config # transifex-client のプロジェクト設定ファイル
            `- pot/       # カタログテンプレートのディレクトリ
```

### 運用手順

次の手順の CI ビルドを定期的に実行する。
（ここでは Python 3.6 を例に取る。）

1. cpython-doc-catalog レポジトリの catalog-3.6 ブランチを clone
1. 仮想環境を作成し、依存関係をインストール
1. cpython レポジトリの 3.6 ブランチを pull
1. カタログテンプレートを生成
1. Transifex の設定ファイルを作成
1. 生成したカタログテンプレートを Transifex の Python 3.6 プロジェクトにアップロード
1. 生成したカタログテンプレートを cpython-doc-catalog レポジトリの catalog-3.6 ブランチに push

### 実行頻度

1日に1回

## カタログの更新と反映

カタログは https://github.com/python/python-docs-ja レポジトリで管理する。

* python-docs-ja レポジトリ
  * 2.7 ブランチ
  * 3.6 ブランチ

### ディレクトリ構成

```
python-doc-catalog # python-doc-catalog を clone
  `- Doc/
       `- locales/
            `- .tx/config
            `- ja/LC_MESSAGES/ # python-docs-ja への symlink
python-docs-ja # python-docs-ja を clone
  `- about.po
     ...
```

### 運用手順

次の手順の CI ビルドを定期的に実行する。
（ここでは Python 3.6 を例に取る。）

1. python-doc-catalog レポジトリの catalog-3.6 ブランチを clone
1. python-docs-ja レポジトリの 3.6 ブランチを Doc/locales/ja/LC_MESSAGES に clone
1. 仮想環境を作成し、依存関係をインストール
1. Transifex の Python 3.6 プロジェクトからカタログをダウンロード
1. カタログを python-docs-ja レポジトリの 3.6 ブランチに push

### 実行頻度

1日に1回
