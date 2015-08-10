This document details the process of how to integrate the appmojo-sdk with Google AdMob. Before do this please setup SDK into your project first, following this link. 


# Get's Start

### Add Google Play Services
Please begin by setting up Google Play Services as described on the [**Android Developers page**](https://developers.google.com/android/guides/setup). Note that the ads functionality of Google Play Services requires Android 2.3 or higher.

### Verify changes to your application's manifest file
Ensure that you updated your application's manifest file to include the following tags as children of the `<application>` tag:
```xml
    <meta-data android:name="com.google.android.gms.version" android:value="@integer/google_play_services_version" />

    <activity android:name="com.google.android.gms.ads.AdActivity"
    android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize"/>
```

### Include library
**Manual:**
* Download [appmojo-sdk.jar](https://github.com/AppMojo/appmojo-android-sdk)
* Put the JAR in the libs subfolder of your Android project

**Gradle:**
```gradle
dependencies {
    ...
    compile 'com.appmojo:appmojo-sdk:0.0.3'
}
```

### Copy Wrapper Files
Copy the `AMAdMobBannerAdapter` and `AMAdMobInterstitialAdapter` classes into the `com.appmojo.sdk` package of your application's `src/` directory. You can find these classes in the AppMojo extras directory (`extras/src/com/appmojo/admob`).


### Usage
To start using please following the [How to use?](https://github.com/AppMojo/appmojo-android-sdk/wiki/How-to-use).[How to use?](https://github.com/AppMojo/appmojo-android-sdk/wiki/How-to-use%3F)
  