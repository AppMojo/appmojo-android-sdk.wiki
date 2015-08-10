The AppMojo SDK can mediate most ad networks through our service integrations and pre-built adapters. A full list of supported networks can be found here.

Currently we offer pre-built adapters for AdMob only. To set these integrations up, follow the instructions below.

## Integration Guide for Android
### 1. Add the third party adapter files to your project
The `extras/src/com/appmojo` folder contains a set of adapter classes; simply copy the ones you want into `com.appmojo.sdk` package in your `src/` directory. Currently, our SDK supports the following third-party ad types:
* Google AdMob (through Play Services)
    * Banner ads (`AMAdMobBannerAdapter.java`)
    * Interstitial ads (`AMAdMobInterstitialAdapter.java`)

### 2. Display banner ads and interstitials as usual
Follow the below link to integrate with the third party:
* [**Integrating with Google Play Services**](https://github.com/AppMojo/appmojo-android-sdk/wiki/Integrating-with-Google-Play-Services)