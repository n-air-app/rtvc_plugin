# rtvc_plugin

vvfx ライブラリーを N Air のソース入力としてプラグインするための実装です。

音声入力は WASAPI の通知ごとに、溜まっているパケットをすべて読み取ります。OBS に渡す音声のタイムスタンプには、ブロック先頭のサンプルの取得時刻にボイスチェンジャーの変換遅延を加えた値を使います。

[obs-plugintemplate](https://github.com/obsproject/obs-plugintemplate) を参考に実装され、`thirdparty` 以下にはビルドに必要な生成物が同梱されています。

## 実行環境

Windows (x86-64bit)

## ビルド方法

ビルドには Visual Studio C++ が必要です。

`git clone` して `nair-rtvc-source.sln` ソリューションを開いてビルドしてください。
