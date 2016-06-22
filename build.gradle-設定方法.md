#### SDK導入のための`build.gradle`設定

`build.gradle`の`repositories`に`maven`リポジトリを追加します。

```gradle
repositories {
    maven { url 'ここにhttps://github.com/FullSpeedInc-SmartPhoneDepartment/PolymorphicAds-ad-android/ここに追記！！' }
}
```

次に、`build.gradle`の`dependencies`にSDKの情報を追加します。

```gradle
dependencies {
    // 省略

    // PolymorphicAds Android SDK
    compile 'jp.co.fs.sp:polymorphicads-ad-sdk:1.0.0ここのVersion確認！！'
}
```