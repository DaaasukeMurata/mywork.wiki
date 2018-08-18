- [使用環境](#%E4%BD%BF%E7%94%A8%E7%92%B0%E5%A2%83)
- [環境設定](#%E7%92%B0%E5%A2%83%E8%A8%AD%E5%AE%9A)
    - [C compiler, CMake](#c-compiler-cmake)
        - [install MSYS2](#install-msys2)
        - [setting MSYS2（32bitの場合）](#setting-msys232bit%E3%81%AE%E5%A0%B4%E5%90%88)
        - [install MinGW(C compiler) and CMake on MSYS2](#install-mingwc-compiler-and-cmake-on-msys2)
    - [install VS Code](#install-vs-code)
        - [install C/C++ Extention](#install-cc-extention)
    - [setting VS Code](#setting-vs-code)
        - [create c_cpp_properties.json file](#create-ccpppropertiesjson-file)
        - [check include path of gcc](#check-include-path-of-gcc)
        - [update c_cpp_properties.json](#update-ccpppropertiesjson)
- [実行](#%E5%AE%9F%E8%A1%8C)
    - [compile & run](#compile--run)
    - [Debug](#debug)
    - [make, タスクランナー](#make-%E3%82%BF%E3%82%B9%E3%82%AF%E3%83%A9%E3%83%B3%E3%83%8A%E3%83%BC)

[ref] VSCodeでC/C++開発環境を整えてみる(MinGW(gcc)編)  
https://www.off-soft.net/ja/software/develop2/vscode-cpp-develop-mingw.html

# 使用環境

- VSCode
- MinGw
- CMake

# 環境設定

## C compiler, CMake

### install MSYS2

http://www.msys2.org/

[32bit用]
- msys2-i686-20161025.exe

[64bit用]
- msys2-x86_64-20161025.exe

をDL、exe実行し、install.

### setting MSYS2（32bitの場合）

環境変数`path`に、以下追加(32bitの場合)
```
C:\msys32\mingw32\bin
C:\msys32\usr\bin
```

PacmanのDL先を、32bitのみに編集
C:\msys32\etc\pacman.conf の、mingw64をコメントアウト
```conf
[mingw32]
Include = /etc/pacman.d/mirrorlist.mingw32

[mingw64]
# Include = /etc/pacman.d/mirrorlist.mingw64
```

### install MinGW(C compiler) and CMake on MSYS2

コマンドプロンプトで、以下実行。
Pacmanは、MSYS2で使用されているpackage管理。

```
# packageの同期
> pacman -Syu

# install GCC
> pacman -S mingw-w64-i686-toolchain

# install CMake
> pacman -S mingw-w64-i686-cmake
```



## install VS Code

https://code.visualstudio.com/download


### install C/C++ Extention

install後、拡張機能「C/C++」をinstall

https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools


## setting VS Code

以下のCファイル用意

```c
#include <stdio.h>

int main()
{
    int num = 10;

    printf("Hello world");

    num = num + 10;
    printf("num : %d",num);
    return 0;
}
```


### create c_cpp_properties.json file

VS Codeで、Cファイルのディレクトリを開き、

Ctrl + Shift + Pでコマンドパレットを開き、"C/CPP:Edit COnfigurations..."選択

![c_vscode_01](https://github.com/DaaasukeMurata/mywk/raw/images/c_vscode_01.png)

`c_cpp_properties.json`が作成される。



### check include path of gcc

コマンドプロンプトで、`gcc -xc++ -E -v -`実行。gccのinclude pathを確認。

```
> gcc -xc++ -E -v -

Using built-in specs.
COLLECT_GCC=C:\msys32\mingw32\bin\gcc.exe
Target: i686-w64-mingw32
 .
 .
 .

#include "..." search starts here:
#include <...> search starts here:
 C:/msys32/mingw32/bin/../lib/gcc/i686-w64-mingw32/7.3.0/../../../../include/c++/7.3.0
 C:/msys32/mingw32/bin/../lib/gcc/i686-w64-mingw32/7.3.0/../../../../include/c++/7.3.0/i686-w64-mingw32
 C:/msys32/mingw32/bin/../lib/gcc/i686-w64-mingw32/7.3.0/../../../../include/c++/7.3.0/backward
 C:/msys32/mingw32/bin/../lib/gcc/i686-w64-mingw32/7.3.0/include
 C:/msys32/mingw32/bin/../lib/gcc/i686-w64-mingw32/7.3.0/../../../../include
 C:/msys32/mingw32/bin/../lib/gcc/i686-w64-mingw32/7.3.0/include-fixed
 C:/msys32/mingw32/bin/../lib/gcc/i686-w64-mingw32/7.3.0/../../../../i686-w64-mingw32/include
```

最後に出てくる、`#include <...> search starts here:`以降が、include path.


### update c_cpp_properties.json

`c_cpp_properties.json`の、include pathを、上で確認したinclude pathに変更。

[c_cpp_properties.json]

```json
   .
   .
   .
        },
        {
            "name": "Win32",
            "includePath": [
                "C:/msys32/mingw32/bin/../lib/gcc/i686-w64-mingw32/7.3.0/../../../../include/c++/7.3.0",
                "C:/msys32/mingw32/bin/../lib/gcc/i686-w64-mingw32/7.3.0/../../../../include/c++/7.3.0/i686-w64-mingw32",
                "C:/msys32/mingw32/bin/../lib/gcc/i686-w64-mingw32/7.3.0/../../../../include/c++/7.3.0/backward",
                "C:/msys32/mingw32/bin/../lib/gcc/i686-w64-mingw32/7.3.0/include",
                "C:/msys32/mingw32/bin/../lib/gcc/i686-w64-mingw32/7.3.0/../../../../include",
                "C:/msys32/mingw32/bin/../lib/gcc/i686-w64-mingw32/7.3.0/include-fixed",
                "C:/msys32/mingw32/bin/../lib/gcc/i686-w64-mingw32/7.3.0/../../../../i686-w64-mingw32/include",
                "${workspaceRoot}"
            ],
            "defines": [
                "_DEBUG",
                "UNICODE"
            ],
            "intelliSenseMode": "msvc-x64",
            "browse": {
                "path": [
                    "C:/msys32/mingw32/bin/../lib/gcc/i686-w64-mingw32/7.3.0/../../../../include/c++/7.3.0",
                    "C:/msys32/mingw32/bin/../lib/gcc/i686-w64-mingw32/7.3.0/../../../../include/c++/7.3.0/i686-w64-mingw32",
                    "C:/msys32/mingw32/bin/../lib/gcc/i686-w64-mingw32/7.3.0/../../../../include/c++/7.3.0/backward",
                    "C:/msys32/mingw32/bin/../lib/gcc/i686-w64-mingw32/7.3.0/include",
                    "C:/msys32/mingw32/bin/../lib/gcc/i686-w64-mingw32/7.3.0/../../../../include",
                    "C:/msys32/mingw32/bin/../lib/gcc/i686-w64-mingw32/7.3.0/include-fixed",
                    "C:/msys32/mingw32/bin/../lib/gcc/i686-w64-mingw32/7.3.0/../../../../i686-w64-mingw32/include",
                    "${workspaceRoot}"
                ],
                "limitSymbolsToIncludedHeaders": true,
                "databaseFilename": ""
            }
        }
    ],
    "version": 3
}
```

`#include <stdio.h>`の行から、警告の波線が消えていればOK。


# 実行

## compile & run

hello_world.cを用意

```c
#include <stdio.h>

int main()
{
    int num = 10;

    printf("Hello world");

    num = num + 10;
    printf("num : %d",num);
    return 0;
}
```


VS Codeで、"ctrl + @"を押下し、統合ターミナル表示。gccでコンパイル & 実行。


```
> gcc -o hello_world.exe .\hello_world.c
> ./hello_world.exe
Hello world
```

## Debug

VS Codeの、debug Tabから、構成がありませんの右の歯車アイコン押下、C++(GDB/LLDB)を選択。

![c_vscode_debug](https://github.com/DaaasukeMurata/mywk/raw/images/c_vscode_02_debug.png)

launch.jsonが生成される。


launch.jsonの、
 - "program"を、debugしたいファイル
 - "miDebuggerPath"を、GDBの実行ファイル
に編集。

pathは、"/（スラッシュ）"で記載必要なことに注意。

[launch.json]
```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "(gdb) Launch",
            "type": "cppdbg",
            "request": "launch",
            "program": "${workspaceFolder}/test/hello_world.exe",
            "args": [],
            "stopAtEntry": false,
            "cwd": "${workspaceFolder}",
            "environment": [],
            "externalConsole": true,
            "MIMode": "gdb",
            "miDebuggerPath": "C:/msys32/mingw32/bin/gdb.exe",
            "setupCommands": [
                {
                    "description": "Enable pretty-printing for gdb",
                    "text": "-enable-pretty-printing",
                    "ignoreFailures": true
                }
            ]
        }
    ]
}
```


デバッグシンボルつきで、コンパイル。

```
> gcc -g3 -O0 -o hello_world.exe .\hello_world.c
> ./hello_world.exe
Hello world
```

VS Code上で、break / step実行 / ウォッチができればOK


## make, タスクランナー

T.B.D.
