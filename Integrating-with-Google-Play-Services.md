This document details the process of how to integrate the appmojo-sdk with Google AdMob. Please following [**Android Developers page**](https://developers.google.com/android/guides/setup) to setup Google Play Services in your project first. Note that the ads functionality of Google Play Services requires Android 2.3 or higher. 


### Verify changes to your application's manifest file
Ensure that you updated your application's manifest file to include the following tags as children of the `<application>` tag:
```xml
    <meta-data android:name="com.google.android.gms.version" android:value="@integer/google_play_services_version" />

    <activity android:name="com.google.android.gms.ads.AdActivity"
    android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize"/>
```

### Add Permissions
Add following permissions in your application's manifest file by put them above `<application>` tag:
```xml
<!-- Include required permissions for Google Mobile Ads to run-->
<uses-permission android:name="android.permission.INTERNET"/>
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
```


### Copy Wrapper Files
Copy the `AMAdMobBannerAdapter` and `AMAdMobInterstitialAdapter` classes into the `com.appmojo.sdk` package of your application's `src/` directory. You can find these classes in the AppMojo extras directory (`extras/src/com/appmojo/admob`).


### Usage
To start using please following the [**How to use?**](https://github.com/AppMojo/appmojo-android-sdk/wiki/How-to-use%3F).
  