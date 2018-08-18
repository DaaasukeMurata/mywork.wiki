<!-- TOC -->

- [環境準備](#%E7%92%B0%E5%A2%83%E6%BA%96%E5%82%99)
    - [VS Code install](#vs-code-install)
    - [Java Install](#java-install)
    - [Graphviz install](#graphviz-install)
    - [VS Codeの PlantUML extension(jebbs.planuml) install](#vs-code%E3%81%AE-plantuml-extensionjebbsplanuml-install)
- [使い方](#%E4%BD%BF%E3%81%84%E6%96%B9)
    - [プレビュー表示](#%E3%83%97%E3%83%AC%E3%83%93%E3%83%A5%E3%83%BC%E8%A1%A8%E7%A4%BA)
    - [画像として出力](#%E7%94%BB%E5%83%8F%E3%81%A8%E3%81%97%E3%81%A6%E5%87%BA%E5%8A%9B)
- [記述方法](#%E8%A8%98%E8%BF%B0%E6%96%B9%E6%B3%95)
    - [クラス図のレイアウト指定](#%E3%82%AF%E3%83%A9%E3%82%B9%E5%9B%B3%E3%81%AE%E3%83%AC%E3%82%A4%E3%82%A2%E3%82%A6%E3%83%88%E6%8C%87%E5%AE%9A)

<!-- /TOC -->

- [ref] [Visual Studio Code][Windows] PlantUMLの環境を設定する  
https://qiita.com/koara-local/items/e7a7a7d68a4f99a91ab1

- [ref] Visual Studio Code で UML を描こう！  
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

1. Graphviz(<http://www.graphviz.org/>) - Graph Visualization Software を開く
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
