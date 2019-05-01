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