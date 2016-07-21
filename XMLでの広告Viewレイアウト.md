#### XMLファイルへの実装方法
XMLファイルにて`PolymorphicAdsContainer`を追加することで、任意の位置に広告を表示することができます。  
`PolymorphicAds#init`メソッドにおいて、リソースIDの指定が必要なため、必ず`id`を付与してください。


#### 定義サンプル
`<jp.co.fullspeed.polymorphicads.PolymorphicAdsContainer/>`タグを用いてレイアウトしてください。

（定義例）
```xml
<jp.co.fullspeed.polymorphicads.PolymorphicAdsContainer
    android:id="@+id/ad_container"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"/>
```

#### サポートする広告タイプ

* [レクタングル動画広告](https://github.com/FullSpeedInc-SmartPhoneDepartment/PolymorphicAds-ad-android/wiki/%E3%83%AC%E3%82%AF%E3%82%BF%E3%83%B3%E3%82%B0%E3%83%AB%E5%8B%95%E7%94%BB%E5%BA%83%E5%91%8A)
* [バナー広告](https://github.com/FullSpeedInc-SmartPhoneDepartment/PolymorphicAds-ad-android/wiki/%E3%83%90%E3%83%8A%E3%83%BC%E5%BA%83%E5%91%8A)
* [ツインパネル広告](https://github.com/FullSpeedInc-SmartPhoneDepartment/PolymorphicAds-ad-android/wiki/%E3%83%84%E3%82%A4%E3%83%B3%E3%83%91%E3%83%8D%E3%83%AB%E5%BA%83%E5%91%8A)
* [ダブルサイズバナー広告](https://github.com/FullSpeedInc-SmartPhoneDepartment/PolymorphicAds-ad-android/wiki/%E3%83%80%E3%83%96%E3%83%AB%E3%82%B5%E3%82%A4%E3%82%BA%E3%83%90%E3%83%8A%E3%83%BC%E5%BA%83%E5%91%8A)
* [カルーセル広告](https://github.com/FullSpeedInc-SmartPhoneDepartment/PolymorphicAds-ad-android/wiki/%E3%82%AB%E3%83%AB%E3%83%BC%E3%82%BB%E3%83%AB%E5%BA%83%E5%91%8A)
