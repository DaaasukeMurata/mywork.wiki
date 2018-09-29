- [TensorFlow lite for iOS Demo](#tensorflow-lite-for-ios-demo)
- [Formatter](#formatter)
- [Install app in actual equipment without Apple Developer Program lisence](#install-app-in-actual-equipment-without-apple-developer-program-lisence)
- [Theme color](#theme-color)


# TensorFlow lite for iOS Demo

- [ref] TensorFlow GUIDE iOS demo app
  <https://www.tensorflow.org/lite/demo_ios>  
の通りに実施。

- Xcode 10の環境でbuild errが出る。xCode tfcode_camera_exampleのproject - build settingで、Xcodeに促される通りに修正するとbuild成功。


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
