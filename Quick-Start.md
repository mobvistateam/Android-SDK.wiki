* Introduction.
* Step1. Including Mobvista SDK jar file.
* Step2. Update your Manifest file.
* Step3. Initialization



#### Introduction
This document will guide you through the integration process of the Mobvista SDK, which will help you monetize your traffic from Android applications. 

> NOTES:
> * The code samples in this document can be copy/pasted into your source code
> * Please notice that steps 1-3 are **mandatory**
> * If you have any questions, contact us via publisher@mobvista.com




#### Step1. Including Mobvista SDK jar file
Copy **mobvista_sdk_x.x.x.jar** file to the **“libs”** directory of your project.
Example:



#### Step2.  Update your Manifest file
Under the main manifest tag, add the following permissions:
```xml
    <!-- MobvistaSDK *begin* -->
    <uses-permission android:name="android.permission.INTERNET"/>
    <uses-permission android:name="android.permission.READ_PHONE_STATE"/>
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.ACCESS_WIFI_STATE"/>
    <!-- For floating icon Ad (Optional) -->
    <uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW"/> 
    <!-- MobvistaSDK *end* -->
```


Under the <application> element, add your new activities
```xml
	<!-- MobvistaSDK *begin* -->
	<activity android:name="com.mobvista.sdk.core.ad.AdActivity"
	    android:configChanges="orientation|keyboardHidden|screenSize" 
	    android:windowSoftInputMode="adjustPan"
	    android:theme="@android:style/Theme.Translucent.NoTitleBar"/>
	
	<!-- For admob -->
	<activity android:name="com.google.ads.AdActivity"
	    android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize"/>
	
	<activity android:name="com.google.android.gms.ads.AdActivity"
	    android:theme="@android:style/Theme.Translucent"
	    android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize"/>
	
	<!-- For mobfox -->
	<activity android:name="com.adsdk.sdk.banner.InAppWebView"
	    android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize" />
	
	<activity android:name="com.adsdk.sdk.mraid.MraidBrowser"
	    android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize" />

	<!-- For startapp -->
	<activity android:name="com.startapp.android.publish.list3d.List3DActivity"
	    android:theme="@android:style/Theme" />
	
	<activity android:name="com.startapp.android.publish.AppWallActivity"
	    android:theme="@android:style/Theme.Translucent"
	    android:configChanges="orientation|keyboardHidden|screenSize" />
	<!-- MobvistaSDK *end* -->
```

#### Step3. Initialization
In your activity, go to the OnCreate method and before calling setContentView(),  create MobvistaAd instance:
```java
    //Initialization SDK
    MobvistaAd mMobvistaAd = new MobvistaAd(this, "your_app_ID", "your_apiKey");
```
> Note: You can find API KEY and APP ID in the [Developer portal](https://dev.mobvista.com/user/login/).

And some life cycle callbacks in your activity, like onResume(), onPause() and onDestroy(), these methods are mandatory for all the ad formats:
```java
    //Example:
    @Override 
    Protected void onDestroy() {
        super.onDestroy();
        //onDestroy() is important for release memory, strongly recommended.
        mMobvistaAd.onDestroy();
    }
    @Override 
    Protected void onResume() {
        super.onResume();
        mMobvistaAd.onResume();
    }
    @Override 
    Protected void onPause() {
        super.onPause();
        mMobvistaAd.onPause();
    }
    @Override
    protected void onStart() {
        super.onStart();
        mMobvistaAd.onStart();
    }
    @Override
    protected void onStop() {
        super.onStop();
        mMobvistaAd.onStop();
    }
```