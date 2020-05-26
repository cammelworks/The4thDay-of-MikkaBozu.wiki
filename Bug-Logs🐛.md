## コチラに記載されているIssueは全て解決済みのものです
- [Android Buildできない問題](https://github.com/cammelworks/The4thDay-of-MikkaBozu/issues/4)
- [iOSでexceptionが発生した場合フリーズするバグ](https://github.com/cammelworks/The4thDay-of-MikkaBozu/issues/42)
- [ログインした後のメールアドレスとサインアウトボタンが表示されなくなる](https://github.com/cammelworks/The4thDay-of-MikkaBozu/issues/44)

---

## Tips
### iOS実機へのビルド

  Flutter version `1.12.3+hotfix.9`だとビルドする際に以下のエラーが出る場合があります。[参考記事](https://qiita.com/qst_exe/items/b5cf125e44d4dd51335c)
  ```
  Building for iOS, but the linked and embedded framework 'App.framework' was built for iOS Simulator. (in target 'Runner' from project 'Runner')
  ```
  Flutterのバージョンを上げる以外に以下のコマンドで`App.framework`を消してあげると良さそうです。[参考Issue](https://github.com/flutter/flutter/issues/50568#issuecomment-584996079)
  ```
  rm -rf ios/Flutter/App.framework
  ```
