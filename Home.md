## Introduction
This document will guide you through the integration process of the Mobvista SDK, which will help you monetize your traffic from Android applications.  

>NOTES:

>* The code samples in this document can be copy/pasted into your source code
>* Please notice that steps 1-3 are mandatory
>* If you have any questions, contact us via publisher@mobvista.com

 
 

## Step1. Including Mobvista SDK jar file

Copy mobvista_cloud_sdk_x.x.x.jar file to the “libs” directory of your project.
Example:
 

## Step2.  Update your Manifest file

Under the main manifest tag, add the following permissions:
    
    <uses-permission android:name="android.permission.INTERNET"/>
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
    <uses-permission android:name="android.permission.ACCESS_WIFI_STATE"/>
    <uses-permission android:name="android.permission.READ_PHONE_STATE"/> 
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
    <uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW"/>

> Note: More about permissions usage, please refer to Permissions Explained.

Under the <application> element, add your new activities and service:

    <!-- For download, necessary -->
    <service android:name="com.framework.download.DownloadService" android:enabled="true" />
    <activity android:name="com.google.ads.AdActivity"android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize"/>
    <activity android:name="com.adsdk.sdk.banner.InAppWebView"android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize"/>
    <activity android:name="com.adsdk.sdk.mraid.MraidBrowser"android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize"/>
    <activity android:name="com.startapp.android.publish.list3d.List3DActivity"android:theme="@android:style/Theme" />
    <activity android:name="com.startapp.android.publish.AppWallActivity"android:theme="@android:style/Theme.Translucent"android:configChanges="orientation|keyboardHidden|screenSize" />

Under the application tag, add your API KEY and APP ID:

    <meta-data android:name="mobvista.ads.sdk.apikey" android:value="your api key"/>
    <meta-data android:name="mobvista.ads.sdk.appid" android:value="your app id"/>
> Note: You can find API KEY and APP ID in the developers’ portal.

Example:

## Step3. Show ads

> NOTES:
> You can show the ad by simply adding code in main thread

### Initialization

>IMPORTANT:

>* This is a mandatory step

In your main activity, go to the OnCreate method and before calling setContentView(),  create MobvistaAd instance:

    //Initialization SDK
    MobvistaAd mMobAd = new MobvistaAd(this);

And some life cycle callbacks, these methods are mandatory for all the ad formats:

    @Override
    Protected void onResume() {
        super.onResume();
        mMobAd.onResume();
    }
    @Override 
    Protected void onPause() {
        super. onPause();
        mMobAd. onPause();
    }
    @Override 
    Protected void onDestroy() {
        super. onDestroy();
        // important for release memory
        mMobAd. onDestroy();
    }
    @Override 
    Protected void onConfigurationChanged(Configuration newConfig) {
        super.onConfigurationChanged(newConfig);
        mMobAd.onConfigurationChanged(newConfig);
    }


### Show 3D App-Wall Ads (Highly Recommended)
The 3D App-wall is the most engaged ad format, with eye-catching design, users can interact with the app wall by sliding the ads, this powerful ad format boosts your conversation rate and revenue dramatically. 













 

### Show Full screen (High eCPM)
Beautifully designed by Mobvista, Full screen is even more capable than before. With excellent user experience, it will help you to earn more and engage more.















 


### Show Splash Ads
Show an ad when loading your app, and it can be used as a loading splash page in your app.













 
Parameters: 
Logo Id : the logo you upload, 128*128 is recommended.
String name : your app’s name.

Show Interval Ads
Show an ad when users return to your app after an interval. If users come back in 5 minutes, ads won’t be shown in order to protect user experience.












 

Show Exit Ads
Show an ad when users exit your app, with a well designed overlay, you catch the last chance to get installs. 















 



### Show Expandable Interstitial Ads
Show an overlay with three slide-able ads, which is designed to display over your app, while the app is still visible in the background. This is one of the most popular ad formats for publishers.








 
 

### Show Floating icon Ads (Recommended)
Float icon ads provide a new entrance, it has the best click through rate with a small red dot interests users to find more. What’s more, you can customize the icon to fit for your app design.

 


 

 

### Show Interactive Ads
Engaging animation to attract more users’ attention, it can also be customized by yourself.

Soft Kitty
 
 

Note: You can also customize the animation, using the character in your game, or any canton character you like.
More about customizing the animation, please refer to advanced usage





 

### Show Banners 
To show the Banner Ads, add the following code in your application.















 

 

## Advanced Usage
1. Permissions Explained 
To show a variety of ad units in the apps, the following permissions are needed.
 
INTERNET /ACCESS_NETWORK_STATE
Allows an application to create network sockets.
ACCESS_WIFI_STATE
Allows an application to view the information about the state of Wi-Fi.
READ_PHONE_STATE (optional but recommended)
Allows an application to monitor the app behavior to optimize the ads show.
WRITE_EXTERNAL_STORAGE
Allows an application to download ad creatives.
SYSTEM_ALERT_WINDOW
Allows using floating icon ad.

If you have any questions regarding the permissions, feel free to contact us 
publisher@mobvista.com.


 

2. AdListener
//AdListener is an optional function, all the ad types can be listened if needed.
 