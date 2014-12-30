## Android Quick Start

* Introduction.
* step1. Including Mobvista SDK jar file.
* step2. Update your Manifest file.



### Introduction
This document will guide you through the integration process of the Mobvista SDK, which will help you monetize your traffic from Android applications. 

> NOTES:
> * The code samples in this document can be copy/pasted into your source code
> * Please notice that steps 1-2 are **mandatory**
> * If you have any questions, contact us via publisher@mobvista.com




### Step1. Including Mobvista SDK jar file
Copy **mobvista_sdk_x.x.x.jar** file to the **“libs”** directory of your project.
Example:



### Step2.  Update your Manifest file
Under the main manifest tag, add the following permissions:
```xml
    <uses-permission android:name="android.permission.INTERNET"/>
    <uses-permission android:name="android.permission.READ_PHONE_STATE"/>
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.ACCESS_WIFI_STATE"/>
    <uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW"/> 
```


Under the <application> element, add your new activities
```xml
	<activity android:name="com.google.ads.AdActivity"
	    android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize"/>
	
	<activity android:name="com.google.android.gms.ads.AdActivity"
	    android:theme="@android:style/Theme.Translucent"
	    android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize"/>
	
	<activity android:name="com.adsdk.sdk.banner.InAppWebView"
	    android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize" />
	
	<activity android:name="com.adsdk.sdk.mraid.MraidBrowser"
	    android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize" />
	
	<activity android:name="com.startapp.android.publish.list3d.List3DActivity"
	    android:theme="@android:style/Theme" />
	
	<activity android:name="com.startapp.android.publish.AppWallActivity"
	    android:theme="@android:style/Theme.Translucent"
	    android:configChanges="orientation|keyboardHidden|screenSize" />
```
