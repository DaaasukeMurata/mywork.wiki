# Arduino library


## The Arduino libraries uses a UppercaseUppercase convention for Library names, and lowercaseUppercase naming convention for the functions.

library名は、大文字。関数名は小文字のキャメル。

## keywords.txt

クラス名は、KEYWORD1

methodは、KEYWORD2


## ライブラリ変更時

NOTE: After making library changes, before recompiling, you may need to delete the <LibName>.o file which can be found by searching, or in a file similar to: c:\Documents and Settings\Administrator\Local Settings\Temp\build3998508668703718780.tmp

ライブラリの、cppやhを変更した後、*.oを削除しないとエラーになる時がある。
ライブラリの*.oは、tempファイル内に保存されるっぽい。ArduinoIDEを終了 -> 再起動で消えるっぽい。

## ライブラリのアンインストール

Arduinoのワークスペース、/libraries/


## reference:

http://playground.arduino.cc/Code/Library
