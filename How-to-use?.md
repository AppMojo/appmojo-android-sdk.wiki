# How to use?

### 1. Include library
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

### 2. Manifest
```xml
<!-- Include required permissions for Google Mobile Ads to run-->
<uses-permission android:name="android.permission.INTERNET"/>
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
```

### 3 Banner View
#### 3.1 In XML
Add following code to you xml. In the AMBannerView tag, set `AMAdSizedSize` to BANNER and `AMPlacementId` to `YOUR-AD-PLACEMENT-ID`. Note that `YOUR-AD-PLACEMENT-ID` you will have it when you already set up the experiment in [AppMojo Dashboard](http://www.appmojo.com/).

```Xml
<RelativeLayout ...
                xmlns:appmojo="http://schemas.android.com/apk/res-auto"
                ... >
    ...
    <com.appmojo.sdk.AMBannerView
        android:id="@+id/adView"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        appmojo:AMAdSize="BANNER"
        appmojo:AMPlacementId="YOUR-AD-PLACEMENT-ID">
    </com.appmojo.sdk.AMBannerView>
    ...

</RelativeLayout>
```

### 4. Load the ad in the Activity class
Add few of code to load ad in the onCreate method of your Activity class.

```Java
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_main);

    ...
    AMBannerView mAdView = (AMBannerView) findViewById(R.id.adView);
    AMAdRequest adRequest = new AMAdRequest.Builder().build();
    mAdView.loadAd(adRequest);
    ...
}
```


### 5. Running
The last change needed is for AppMojo to start the process by adding the following command in your **first activity**. Note that `YOUR-APP-ID` and `YOUR-APP-SECRET` you can find them in your account on [AppMojo Dashboard](http://www.appmojo.com/).
```Java
public class FirstActivity extends Activity {
    @Override
    public void onCreate() {
        super.onCreate();

        // start AppMojo process
        AppMojo.start(getApplicationContext(), "YOUR-APP-ID", "YOUR-APP-SECRET");
        ...
    }
}
```