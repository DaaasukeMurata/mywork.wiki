<!-- TOC -->

- [環境準備](#環境準備)
    - [VS Code install](#vs-code-install)
    - [Java Install](#java-install)
    - [Graphviz install](#graphviz-install)
    - [VS Codeの PlantUML extension(jebbs.planuml) install](#vs-codeの-plantuml-extensionjebbsplanuml-install)
- [使い方](#使い方)
    - [プレビュー表示](#プレビュー表示)
    - [画像として出力](#画像として出力)
- [記述方法](#記述方法)
    - [クラス図のレイアウト指定](#クラス図のレイアウト指定)

<!-- /TOC -->
https://qiita.com/koara-local/items/e7a7a7d68a4f99a91ab1
https://qiita.com/couzie/items/9dedb834c5aff09ea7b2

# 環境準備

## VS Code install

## Java Install

1. java.com を開く
2. [無料Javaのダウンロード]ボタンを押す
3. [同意して無料ダウンロードを開始]を押し、インストーラーをダウンロードする
4. ダウンロードしたインストーラーを実行する（例）JavaSetup8u121.exe）

## Graphviz install

PlantUMLが描画に使用するソフト

1. Graphviz(http://www.graphviz.org/) - Graph Visualization Software を開く
2. 左側のバーから Download を選択
3. Download ページの Stable and development Install packages をクリックする

## VS Codeの PlantUML extension(jebbs.planuml) install

PlantUMLのバイナリも、extensionに含まれる。

# 使い方

## プレビュー表示

Alt + D

## 画像として出力

1. "command + P" で、コマンドパレットを開く
2. PlantUML:Export Current Diagram（カーソル位置のダイアグラムをエクスポート）選択

# 記述方法

## クラス図のレイアウト指定

http://plantuml.com

矢印の間に、right, left, up, downを記載することで指定可

"<-left-" は、 "<-l-"と省略も可

```wsd
Class1 <-left- Class2
```
