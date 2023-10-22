# install Package Control

ref: https://webkaru.net/dev/sublime-text-package-control/

view -> Show Console を選択し、

https://packagecontrol.io/installation

の文字列をpaste & 実行。

# Shift JIS 文字化け

ref: https://qiita.com/yuji0602/items/8b317680231060db20b8

# 日本語入力のインライン表示

- Package Control: Install Packageから、「IMESupport」をインストール

# Settings

```
{
	"font_size": 12,

	// 最後に開いていたファイルが勝手に開かれるのを抑制
	"hot_exit": false,

	// 自動改行なし
	"word_wrap": false,

	// ステータスバーに、encodingと改行コード表示
	"show_encoding": true,
	"show_line_endings": true
}
```

# Auto Backup

https://madeinpc.blog.fc2.com/blog-entry-1171.html

- 基本設定→Package Controlと進む。

- 表示された枠に『Install』と入力し、実行。

- 導入するプラグイン一覧が表示されるので、枠に『Backup』と入力。

- 該当する名前のプラグインが表示されるので、『AutoBackups』を選択。

- 基本設定→Package Settingと進み、『AutoBackups』の中にある『Setting-Default』を選択。

- 記事のトップにある画像と同じような保存先等々の記されたテキストファイルが出てくるので、保存先のドライブやフォルダを自分のPC環境に合ったものにする。※
Sublime Textを再起動して、何らかのファイルを編集し保存してみる。

- ファイルの保存後、6で指定した先にファイルを開いたときのものと保存したときのものバックアップファイルが作成されていたら成功。