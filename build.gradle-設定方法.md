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

#### 依存ライブラリの導入
本SDKは広告SDKであること、サポートライブラリ対応を行っているため、下記のライブラリを`dependencies`に追加してください。

```gradle
dependencies {
    // 省略

    // サポートライブラリ利用
    compile 'com.android.support:appcompat-v7:23.4.0'
    compile 'com.android.support:support-v13:23.4.0'
    compile 'com.android.support:support-v4:23.4.0'
    // Google Mobile Ads利用
    compile 'com.google.android.gms:play-services-ads:9.2.0'
}

```

※ 依存ライブラリバージョンは、各アプリの`compileSdkVersion`に応じて変更して下さい。