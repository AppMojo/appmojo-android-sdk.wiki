Please begin by setting up Google Play Services as described on the [**Android Developers page**](https://developers.google.com/android/guides/setup). Note that the ads functionality of Google Play Services requires Android 2.3 or higher.

### Verify changes to your application's manifest file

Ensure that you updated your application's manifest file to include the following tags as children of the `<application>` tag:

    <meta-data android:name="com.google.android.gms.version" android:value="@integer/google_play_services_version" />

    <activity android:name="com.google.android.gms.ads.AdActivity"
    android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize"/>


### Copy Wrapper Files
Copy the `AMAdMobBannerAdapter` and `AMAdMobInterstitialAdapter` classes into the `net.appsynth.appmojo.sdk.ads` package of your application's `src/` directory. You can find these classes in the AppMojo extras directory (extras/src/net/appsynth/appmojo/admob).

### How to Test?
To test the advertisement is work after integrated you can test it by overwrite resource xml file name `adunitids.xml` in your `res/values` application. Then copy the following code, replace your ad placement id (dummy placement id) and adunit id.

    <resources>
        <string-array name="test_appmojo_banner_placement_id">
                <item>YOUR-BANNER-PLACEMENT-ID</item>
                <item>YOUR-BANNER-PLACEMENT-ID</item>
                <!-- add more -->
        </string-array>

        <string-array name="test_appmojo_interstitial_placement_id">
                <item>YOUR-INTERSTITIAL-PLACEMENT-ID</item>
                <item>YOUR-INTERSTITIAL-PLACEMENT-ID</item>
                 <!-- add more -->
        </string-array>

        <string-array name="test_appmojo_banner_ad_unit_id">
                <item>YOUR-BANNER-AD-UNIT-ID</item>
                <item>YOUR-BANNER-AD-UNIT-ID</item>
                <!-- add more -->
        </string-array>

        <string-array name="test_appmojo_interstitial_ad_unit_id">
                <item>YOUR-INTERSTITIAL-AD-UNIT-ID</item>
                <item>YOUR-INTERSTITIAL-AD-UNIT-ID</item>
                <!-- add more -->
        </string-array>
    </resources>

The SDK will automatic assign ad unit id to ad placement id one by one. Then run your app to see the result.
