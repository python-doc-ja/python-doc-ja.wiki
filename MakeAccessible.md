# 和訳されたドキュメントはどのようにして読者のもとに届くのか

このプロジェクトが翻訳しているドキュメントがどこから来るのか、そしてどのように公開されるのかを解説します。

## 原文
Python ドキュメントのソースは [GitHub](https://github.com/) の [python/cpython リポジトリ](https://github.com/python/cpython/) にある [Doc フォルダ](https://github.com/python/cpython/tree/main/Doc) で管理されています。

ソースは reStructuredText というマークアップ言語 (.rst ファイル) で記述されています。
[reStructuredText入門](https://www.sphinx-doc.org/ja/master/usage/restructuredtext/basics.html) も参照してください。

## docsbuild-scripts による英語版のビルド
ドキュメントをビルドするために、[docsbuild-scripts](https://github.com/python/docsbuild-scripts) というスクリプトが定期的に実行されます。

docsbuild-scripts は [Sphinx](https://www.sphinx-doc.org/ja/master/) というツールを使って .rst ファイルを HTML などにビルドします。

ドキュメントの外観を決めるテーマは [python-docs-theme](https://pypi.org/project/python-docs-theme/) です。

ビルドされたドキュメントは https://docs.python.org/ で公開されています。

## 翻訳プロジェクト
Python ドキュメントの翻訳については、[PEP 545 – Python Documentation Translations](https://peps.python.org/pep-0545/) で定められています。

Python Developer’s Guide の [Translating](https://devguide.python.org/documentation/translating/) に各言語への翻訳プロジェクトが並んでいます。

日本語に翻訳しているのがこの [Python ドキュメント日本語訳プロジェクト](https://github.com/python-doc-ja/python-doc-ja) です。
[メーリングリスト](https://groups.google.com/g/python-doc-jp) と [Discord](https://www.python.jp/discord/index.html) で連絡を行っています。

## GitHub Actions による原文の登録
日々更新される原文を翻訳できるように準備する仕事は、[GitHub Actions](https://github.com/python/python-docs-ja/actions) によって自動化されています。一日一回実行される設定です。

GitHub Actions は、python/cpython からソースを取得してきて、Sphinx で .rst ファイルから翻訳作業に使う .pot ファイルをビルドします。
.pot ファイルは「ソース中の出現箇所」と「原文」と「訳文を入力する欄」の組み合わせが列挙されているファイルです。

GitHub Actions は .pot ファイルを翻訳者が作業するサイト [Transifex](https://www.transifex.com/python-doc/) に登録します。

## 翻訳者による翻訳作業
Transifex に登録している翻訳者が翻訳作業を行います。

翻訳メモリや用語集、 [イシュートラッカー](https://github.com/python-doc-ja/python-doc-ja/issues) などの助けを借りながら翻訳します。

## GitHub Actions による訳文の取得
GitHub Actions は翻訳後の作業も自動化します。

GitHub Actions は [Transifex CLI](https://developers.transifex.com/docs/cli) を使い、日本語の訳文を Transifex から .po ファイルとして取得します。
.po ファイルは「ソース中の出現箇所」と「原文」と「訳文」の組み合わせが列挙されているファイルです。

最新バージョンの Python のドキュメントの訳文のうち、古いバージョンにも同じ原文があるものは、[pomerge](https://pypi.org/project/pomerge/) を使って古いバージョンの .po ファイルにマージされます。

.po ファイルは GitHub の [python/python-docs-ja](https://github.com/python/python-docs-ja) に保管されます。

## docsbuild-scripts による各言語版のビルド
docsbuild-scripts は、英語だけでなく各言語のドキュメントをビルドします。

Sphinx の国際化機能は、ソース (.rst) と翻訳 (.po) を組み合わせて翻訳されたドキュメントをビルドします。

日本語については、python/cpython のドキュメントと python/python-docs-ja の翻訳を組み合わせます。

ビルドされた日本語のドキュメントは  https://docs.python.org/ja/ で公開されています。
