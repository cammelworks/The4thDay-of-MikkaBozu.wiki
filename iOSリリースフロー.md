# AndroidStudioでの操作
1. `master`ブランチ最新に更新
2. `Pubspec`に変更がある場合は、`Get dependencies`でパッケージを更新
3. リリースブランチを`master`から派生(例: `release_ios-ver2.0.0`)
4. AndroidStudioで**実機ビルド**
![](https://user-images.githubusercontent.com/40158101/104707320-964bed00-575f-11eb-85b7-eba631e45fbc.png)

# Xcodeでの操作
1. `ios/*.xcworkspace`を開く
2. `General`ウィンドウを更新
![](https://user-images.githubusercontent.com/40158101/104708762-71f11000-5761-11eb-99ee-6abd67bb82fb.png)
3. `Signing & Capabilities`ウィンドウを更新
![](https://user-images.githubusercontent.com/40158101/104709190-f6dc2980-5761-11eb-91f8-e2863fe97125.png)
loginはCammelのAppleAccountで
4. `Product > Archive`でビルドをアーカイブする(結構時間かかる)
5. うまくいけばこの画面からアーカイブしたVersionを`Distribute App`で、そこからは基本`Next`でOK
   ログインしろとか、AppStoreにあげるか??とか聞かれる
![](https://user-images.githubusercontent.com/40158101/104710571-93eb9200-5763-11eb-90da-0822e7d23d09.png)

参考Issue #112