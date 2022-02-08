# 翻訳環境の準備、作成

## 設計

2022/2/7 時点での翻訳プロジェクトの責務は次の2点。

* カタログテンプレート (.pot ファイル) の生成、翻訳サービスへのアップロード、履歴管理
* カタログ (.po ファイル) の翻訳サービスからの取得と [python-docs-ja](https://github.com/python/python-docs-ja) への push

翻訳サービスは引き続き Transifex を利用する。
CI/CD サービスは [github actions](https://docs.github.com/ja/actions) を利用する。

## ワークフロー概要

### 新バージョンが出たときの対応

### それ以外のときのジョブ