### PolymorphicAds Android SDKについて


##### 対応環境について
<pre>
Android 4.0 (Ice Cream Sandwich) 以上
それ以外のバージョンに関しては動作保証対象外となります。
</pre>


##### 前提
Androidプロジェクトに下記のライブラリを追加する必要があります。  
（追加方法については、次節をご参照ください。）
<pre>
polymorphicads-ad-sdk
</pre>

また、本SDKの利用時には、
<pre>
AppCompatActivity
</pre>
を継承した`Activity`を利用してください。


##### 事前準備
<pre>
● 広告枠の設定
管理画面からメディア登録/広告枠の作成を行い、"ユニットID"を取得ください。
 (https://www.polymorphicads.jp/media/login)

 ※ メディアのご登録には弊社にて登録審査を実施させて頂きます。
 (3営業日以内に審査が完了しない場合は、大変お手数ですがお問い合わせください。）
</pre>

<pre>
● PolymorphicAds Android SDKの取得
管理画面の"SDKダウンロード"からSDKをダウンロードしてください。

 ※ 審査待ちの状態でも、SDKダウンロード、ユニットidの取得ができます。
</pre>


##### ご注意

<pre>
７日間インプレッションが発生しなかった広告ユニットは自動的に配信停止になります。  
お客様には配信停止の１日前と配信停止時にメールにてお知らせしています。  
配信を再開するときは管理画面からステータスを更新することで再開できます。  
（配信停止までの期間は変更されることがありますのでご承知ください）
</pre>
***


##### PolymorphicAds Android SDKの組み込みについて

* [build.gradle 設定方法](https://github.com/FullSpeedInc-SmartPhoneDepartment/PolymorphicAds-ad-android/wiki/build.gradle-%E8%A8%AD%E5%AE%9A%E6%96%B9%E6%B3%95)
* [テストモード設定方法](https://github.com/FullSpeedInc-SmartPhoneDepartment/PolymorphicAds-ad-android/wiki/%E3%83%86%E3%82%B9%E3%83%88%E3%83%A2%E3%83%BC%E3%83%89%E8%A8%AD%E5%AE%9A%E6%96%B9%E6%B3%95)
* [ログ出力モード設定方法](https://github.com/FullSpeedInc-SmartPhoneDepartment/PolymorphicAds-ad-android/wiki/%E3%83%AD%E3%82%B0%E5%87%BA%E5%8A%9B%E3%83%A2%E3%83%BC%E3%83%89%E8%A8%AD%E5%AE%9A)

***


**共通仕様**
* [ライブラリ利用時のパーミッション設定](https://github.com/FullSpeedInc-SmartPhoneDepartment/PolymorphicAds-ad-android/wiki/%E3%83%A9%E3%82%A4%E3%83%96%E3%83%A9%E3%83%AA%E5%88%A9%E7%94%A8%E6%99%82%E3%81%AE%E3%83%91%E3%83%BC%E3%83%9F%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3%E8%A8%AD%E5%AE%9A)
* [広告表示の基本](https://github.com/FullSpeedInc-SmartPhoneDepartment/PolymorphicAds-ad-android/wiki/%E5%BA%83%E5%91%8A%E8%A1%A8%E7%A4%BA%E3%81%AE%E5%9F%BA%E6%9C%AC)
* [コールバックの種類](https://github.com/FullSpeedInc-SmartPhoneDepartment/PolymorphicAds-ad-android/wiki/%E3%82%B3%E3%83%BC%E3%83%AB%E3%83%90%E3%83%83%E3%82%AF%E3%81%AE%E7%A8%AE%E9%A1%9E)
* [XMLでの広告Viewレイアウト](https://github.com/FullSpeedInc-SmartPhoneDepartment/PolymorphicAds-ad-android/wiki/XML%E3%81%A7%E3%81%AE%E5%BA%83%E5%91%8AView%E3%83%AC%E3%82%A4%E3%82%A2%E3%82%A6%E3%83%88)
* [広告カスタマイザー](https://github.com/FullSpeedInc-SmartPhoneDepartment/PolymorphicAds-ad-android/wiki/%E5%BA%83%E5%91%8A%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%9E%E3%82%A4%E3%82%B6%E3%83%BC)

**動画広告**
* [動画リワード(完全視聴型動画広告)](https://github.com/FullSpeedInc-SmartPhoneDepartment/PolymorphicAds-ad-android/wiki/%E5%8B%95%E7%94%BB%E3%83%AA%E3%83%AF%E3%83%BC%E3%83%89%EF%BC%88%E5%AE%8C%E5%85%A8%E8%A6%96%E8%81%B4%E5%9E%8B%E5%8B%95%E7%94%BB%E5%BA%83%E5%91%8A%EF%BC%89)
* [レクタングル動画広告](https://github.com/FullSpeedInc-SmartPhoneDepartment/PolymorphicAds-ad-android/wiki/%E3%83%AC%E3%82%AF%E3%82%BF%E3%83%B3%E3%82%B0%E3%83%AB%E5%8B%95%E7%94%BB%E5%BA%83%E5%91%8A)
* [拡大可能動画広告](https://github.com/FullSpeedInc-SmartPhoneDepartment/PolymorphicAds-ad-android/wiki/%E6%8B%A1%E5%A4%A7%E5%8F%AF%E8%83%BD%E5%8B%95%E7%94%BB%E5%BA%83%E5%91%8A)

**静止画広告**
* [バナー広告](https://github.com/FullSpeedInc-SmartPhoneDepartment/PolymorphicAds-ad-android/wiki/%E3%83%90%E3%83%8A%E3%83%BC%E5%BA%83%E5%91%8A)
* [ダブルサイズバナー広告](https://github.com/FullSpeedInc-SmartPhoneDepartment/PolymorphicAds-ad-android/wiki/%E3%83%80%E3%83%96%E3%83%AB%E3%82%B5%E3%82%A4%E3%82%BA%E3%83%90%E3%83%8A%E3%83%BC%E5%BA%83%E5%91%8A)
* [ツインパネル広告](https://github.com/FullSpeedInc-SmartPhoneDepartment/PolymorphicAds-ad-android/wiki/%E3%83%84%E3%82%A4%E3%83%B3%E3%83%91%E3%83%8D%E3%83%AB%E5%BA%83%E5%91%8A)
* [レクタングルバナー広告](https://github.com/FullSpeedInc-SmartPhoneDepartment/PolymorphicAds-ad-android/wiki/%E3%83%AC%E3%82%AF%E3%82%BF%E3%83%B3%E3%82%B0%E3%83%AB%E3%83%90%E3%83%8A%E3%83%BC%E5%BA%83%E5%91%8A)
* [インタースティシャル広告](https://github.com/FullSpeedInc-SmartPhoneDepartment/PolymorphicAds-ad-android/wiki/%E3%82%A4%E3%83%B3%E3%82%BF%E3%83%BC%E3%82%B9%E3%83%86%E3%82%A3%E3%82%B7%E3%83%A3%E3%83%AB%E5%BA%83%E5%91%8A)
* [スライドイン広告](https://github.com/FullSpeedInc-SmartPhoneDepartment/PolymorphicAds-ad-android/wiki/%E3%82%B9%E3%83%A9%E3%82%A4%E3%83%89%E3%82%A4%E3%83%B3%E5%BA%83%E5%91%8A)
* [ポップアップ広告](https://github.com/FullSpeedInc-SmartPhoneDepartment/PolymorphicAds-ad-android/wiki/%E3%83%9D%E3%83%83%E3%83%97%E3%82%A2%E3%83%83%E3%83%97%E5%BA%83%E5%91%8A)

**ネイディブ広告**
* [カルーセル広告](https://github.com/FullSpeedInc-SmartPhoneDepartment/PolymorphicAds-ad-android/wiki/%E3%82%AB%E3%83%AB%E3%83%BC%E3%82%BB%E3%83%AB%E5%BA%83%E5%91%8A)
* [インフィード広告](https://github.com/FullSpeedInc-SmartPhoneDepartment/PolymorphicAds-ad-android/wiki/%E3%82%A4%E3%83%B3%E3%83%95%E3%82%A3%E3%83%BC%E3%83%89%E5%BA%83%E5%91%8A)

***


##### 動画メディエーションについて
* [動画リワード広告メディエーション](https://github.com/FullSpeedInc-SmartPhoneDepartment/PolymorphicAds-ad-android/wiki/%E5%8B%95%E7%94%BB%E3%83%AA%E3%83%AF%E3%83%BC%E3%83%89%E5%BA%83%E5%91%8A%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A8%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3)
* [レクタングル動画広告メディエーション](https://github.com/FullSpeedInc-SmartPhoneDepartment/PolymorphicAds-ad-android/wiki/%E3%83%AC%E3%82%AF%E3%82%BF%E3%83%B3%E3%82%B0%E3%83%AB%E5%8B%95%E7%94%BB%E5%BA%83%E5%91%8A%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A8%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3)

****


##### お問い合わせ
<a href="https://www.polymorphicads.jp/contact.html" target="_blank">お問い合わせフォーム</a>
<pre>
お問い合わせフォームよりご連絡ください。
 ※ お問い合わせ時には、メディア登録名、ユニットid、SDK バージョン番号を情報として頂ければ幸いです。
</pre>

****


##### プライバシーポリシーについて
<a href="https://www.calmbold.co.jp/outline.html" target="_blank">プライバシーポリシー</a>


##### オプトアウトについて
<a href="https://www.polymorphicads.jp/privacy.html" target="_blank">オプトアウトページ</a>

****

[効果計測用SDKはこちら](https://github.com/FullSpeedInc-SmartPhoneDepartment/PolymorphicAds-Analytics-android)