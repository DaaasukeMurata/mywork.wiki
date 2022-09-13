
# 環境install

## for windows (not WSL)

https://www.rust-lang.org/ja/learn/get-started

https://tech.isid.co.jp/entry/2022/03/07/Windows10で動くVSCodeにRustの開発環境を作る

https://docs.microsoft.com/ja-jp/windows/dev-environment/rust/setup

rustup-init.exeを実行して、Visual Studioのinstallが要求される。C++ Build環境などが必要とのこと。
vscodeを使いたいので、VisualStudioはinstallせず、下記からC++ Build toolsをinstallし、manual installを選択。

https://visualstudio.microsoft.com/visual-cpp-build-tools/


## VSCode拡張機能

rust-analyzerをinstall。無印のRust（こっちが本家？）の拡張機能もあるが、duplicated。

## cargo build で、link.exeのエラー

C++ Build toolが入っていない。install時に✓がいる。

![img/rust_c++buildtools.png](img/rust_c++buildtools.png)


# 実行

```rustc hello.rs```

hello.exeが生成。

# Syntax


