This document details the process of how to integrate the appmojo-sdk with Google AdMob. Before do this please setup SDK into your project first, following this link. 


# Get's Start

Please begin by setting up Google Play Services as described on the [**Android Developers page**](https://developers.google.com/android/guides/setup). Note that the ads functionality of Google Play Services requires Android 2.3 or higher.


### Verify changes to your application's manifest file

Ensure that you updated your application's manifest file to include the following tags as children of the `<application>` tag:

    <meta-data android:name="com.google.android.gms.version" android:value="@integer/google_play_services_version" />

    <activity android:name="com.google.android.gms.ads.AdActivity"
    android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize"/>


### Copy Wrapper Files
Copy the `AMAdMobBannerAdapter` and `AMAdMobInterstitialAdapter` classes into the `com.appmojo.sdk` package of your application's `src/` directory. You can find these classes in the AppMojo extras directory (`extras/src/com/appmojo/admob`).


### Verify starting command
* Go to your first start activity  
* make sure you have the following command in the `onCreate()`

    ```Java
    AppMojo.start(context, APP-ID, APP-SECRET);
    ```
    
  