- [TensorFlow lite](#tensorflow-lite)
  - [iOS Demo](#ios-demo)
  - [build TensorFlow for iOS](#build-tensorflow-for-ios)
    - [error: possibly undefined macro: AC_PROG_LIBTOOL](#error-possibly-undefined-macro-acproglibtool)
    - [error: thread-local storage is not supported for the current target](#error-thread-local-storage-is-not-supported-for-the-current-target)
- [Formatter](#formatter)
- [Install app in actual equipment without Apple Developer Program lisence](#install-app-in-actual-equipment-without-apple-developer-program-lisence)
- [Theme color](#theme-color)


# TensorFlow lite

## iOS Demo

- [ref] TensorFlow GUIDE iOS demo app  
  <https://www.tensorflow.org/lite/demo_ios>  
  の通りに実施。

- Xcode 10の環境でbuild errが出た。xCode tfcode_camera_exampleのproject - build settingで、Xcodeに促される通りに修正するとbuild成功。

- コードを参考にするには、camera sampleより

  - `tensorflow/tensorflow/contrib/lite/examples/minimal/`

  - `tensorflow/contrib/lite/examples/ios/simple`

  の方が読みやすい。


## build TensorFlow for iOS

- [ref] Build TensorFlow Lite for iOS  
  <https://www.tensorflow.org/lite/ios>

- [ref] TensorFlowをiOSプロジェクトに導入する手順をやさしく解説する  
  <https://deepage.net/tensorflow/2017/02/22/tensorflow-ios.html>


### error: possibly undefined macro: AC_PROG_LIBTOOL

```
configure.ac:30: error: possibly undefined macro: AC_PROG_LIBTOOL
      If this token and others are legitimate, please use m4_pattern_allow.
      See the Autoconf documentation.
autoreconf: /usr/local/Cellar/autoconf/2.69/bin/autoconf failed with exit status: 1
```

`libtool`を再インストール

```
$ brew reinstall -s libtool
$ ./tensorflow/contrib/makefile/build_all_ios.sh
```


### error: thread-local storage is not supported for the current target

```
error: thread-local storage is not supported for the current target
  ...
+ echo 'i386 compilation failed.'
i386 compilation failed.
+ exit 1
```

- [ref] Failed to build for iOS using Xcode 9.3: thread-local storage is not supported for the current target #18356  
  <https://github.com/tensorflow/tensorflow/issues/18356>


`tensorflow/contrib/makefile/Makefile`のi386のCXXFLAGS設定を`-D__thread=thread_local \`から`-D__thread= \`に変更

```makefile
ifeq ($(TARGET),IOS)
  ...
    ifeq ($(IOS_ARCH),I386)
            CXXFLAGS += -mios-simulator-version-min=$(MIN_SDK_VERSION) \
              ...
            # -D__thread=thread_local \
            -D__thread= \
```


Makefileの変更だけだと、まだerrが出るため、`tensorflow/core/util/work_sharder.cc`の`thread_local`を`__thread`に変更。

```c
// /* ABSL_CONST_INIT */ thread_local int per_thread_max_parallism = 1000000;
/* ABSL_CONST_INIT */ __thread int per_thread_max_parallism = 1000000;
```


# Formatter

Swimatを使用。

- [ref]Xcodeで使えるSwiftコードフォーマッター「Swimat」をつかってみた  
  <https://qiita.com/toshi586014/items/1eab24c8e4b86fa10fb7>


# Install app in actual equipment without Apple Developer Program lisence

- [ref] 有料ライセンスなしでの実機インストール全工程解説  
  <https://dev.classmethod.jp/smartphone/run-on-devices-without-apple-developer-program-license/>

- projectの設定 -> SigningでAutomatically manage signingを設定

- keychainのpasswordは何回も聞かれるためAlways allowを選択

# Theme color

- [ref]Xcodeのカラーテーマをデフォルトから卒業する  
  <https://qiita.com/shiba1014/items/dec0faa46163ef9a2c5f>

Chalkboardがいい感じ。
