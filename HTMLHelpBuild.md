# 準備 #

HTML Help Workshop というツールが必要。

[Download Center - Microsoft](http://www.microsoft.com/download/en/details.aspx?DisplayLang=en&id=21138) からダウンロードできる。

Visual Studio にも付属している。

# ビルド #

Windows 上で HTML Help Workshop をインストールして
```
$ make htmlhelp
```
する。

Windows 以外の環境で make htmlhelp すると、build/htmlhelp に拡張子 hhp のファイルができる。
それを Windows 上で HTML Help WorkShop で開き [Compile](Compile.md) ボタンをクリックして、
chm ファイルが作成することもできる。