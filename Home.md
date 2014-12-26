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

In your main activity, go to `OnCreate()` and before calling `setContentView()`, create a MobvistaAd instance:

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


### 3D App-Wall Ad
The 3D App-wall is the most engaged ad format, with eye-catching design, users can interact with the app wall by sliding the ads, and this powerful ad format boosts your conversation rate and revenue dramatically. 

    public class AppWallExample extends Activity {

    private MobvistaAd mMobvistaAd;

    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.main);
        mMobvistaAd = new MobvistaAd(this);

    //load appwall Ad
        mMobvistaAd.loadAppwallAd(this, new AdListener() {
            @Override
            public void onAdShow() {
            }
            @Override
            public void onAdLoaded() {
    // load ad succeed
    // showAppWallAd()
            }
            @Override
            public void onAdFailToLoad() {
            }
            @Override
            public void onAdClose() {
            }
            @Override
            public void onAdClick() {
        }
        });
    }

    public void showAppWallAd() {
    //showing appwall ad
        if (mMobvistaAd.isAppwallAdReady()){
            mMobvistaAd.showAppwallAd();}
        	    
        	//load next ad immediately
       loadAppwallAd();















 

### Full screen
Beautifully designed by Mobvista, Full screen is even more capable than before. With excellent user experience, it will help you to earn more and engage more.


    public class FullScreenExample extends Activity {

        private MobvistaAd mMobvistaAd;

        @Override
        public void onCreate(Bundle savedInstanceState) {
            super.onCreate(savedInstanceState);
            setContentView(R.layout.main);
            mMobvistaAd = new MobvistaAd(this);

            mMobvistaAd.loadFullscreenAd(this, new AdListener() {
                @Override
                public void onAdShow() {
                }
                @Override
                public void onAdLoaded() {
                    // load ad succeed
                }
                @Override
                public void onAdFailToLoad() {
                }
                @Override
                public void onAdClose() {
                }
                @Override
                public void onAdClick() {
                }
            });
        }

    public void showFullscreenAd() {
    //showing fullscreen ad
            if (mMobvistaAd.isFullscreenAdReady()){
                mMobvistaAd.showFullscreenAd();}
    
        	    // load next ad immediately
        loadFullscreenAd();
            
        }
    }














 




We strongly recommend displaying the full screen ad on the app start phase, exit phase or other interactive phases, for example when user finish a stage in the app. 

Examples as below:

**Splash ad**
shows an ad when loading your app, and it can be used as a loading splash page in your app.

    //In onCreate()
    //simply use
    mMobAd.showSplashAd(null, R.drawable.logo, "My App Name");

    //or with IAdListener
    mMobAd.showSplashAd(mAdListener, R.drawable.logo, "My App Name");














 
> Parameters: 
Logo Id: the logo you upload, 128*128 is recommended.
String name: your app’s name.











**Interval ad**
shows an ad when users return to your app after an interval. If users come back in 5 minutes, ads won’t be shown in order to protect user experience.

    // In onResume()
    @Override 
    Protected void onResume() {
    super.onResume();
    mMobAd.showReturnAds();
    }













 
**Exit ad**
shows an ad when users exit your app, with a well-designed overlay, you catch the last chance to get attraction. 

    // In onKeyDown()
    @Override
        public boolean onKeyDown(int keyCode, KeyEvent event) {
            if (event.getKeyCode() == KeyEvent.KEYCODE_BACK
                    && event.getAction() == KeyEvent.ACTION_DOWN) {
                mMobAd.showQuitAd ();
                return true;
            }
            return super.onKeyDown(keyCode, event);
    }














 

### Overlay Ad

Show an overlay with three slide-able ads, which is designed to display over your app, while the app is still visible in the background. This is one of the most popular ad formats for publishers.

    public class OverlayExample extends Activity {

        private MobvistaAd mMobvistaAd;

        @Override
        public void onCreate(Bundle savedInstanceState) {
            super.onCreate(savedInstanceState);
            setContentView(R.layout.main);
            mMobvistaAd = new MobvistaAd(this);
    
            mMobvistaAd.loadOverlayAd(this, new AdListener() {
                @Override
                public void onAdShow() {
                }
                @Override
                public void onAdLoaded() {
                    // load ad succeed
                }
                @Override
                public void onAdFailToLoad() {
                }
                @Override
                public void onAdClose() {
                }
                @Override
                public void onAdClick() {
                }
            });
        }
    public void showOverlayAd() {
    //showing overlay ad
        	    if (mMobvistaAd.isOverlayAdReady()){
                mMobvistaAd.showOverlayAd();}
        	    
        	    //load next ad immediately
        	loadOverlayAd();
        
        }
    }








 
 

### Floating icon

Floating icon ad provides a new entrance; it has the best click through rate with a small red dot interests user to find more. What’s more, you can customize the icon to fit for your app design.

    //simply use
    mMobAd. showFloatingAd(this, null);

    //or with IAdListener
    mMobAd. showFloatingAd(this, mAdListener);

 


 

 

### Banners 
To show the Banner Ads, add the following code in your application.

    //simply use
    View banner = mMobAd.getBannerAdView(this, null);

    //or with IAdListener
    View banner = mMobAd.getBannerAdView(this, mAdListener);

    //then add this banner view to your layout.


***

## Advanced Usage

**1. Permissions Explained** 

To show a variety of ad units in the apps, the following permissions are needed.


    <uses-permission android:name="android.permission.INTERNET"/>
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
    <uses-permission android:name="android.permission.ACCESS_WIFI_STATE"/>
    <uses-permission android:name="android.permission.READ_PHONE_STATE"/> 
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
    <uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW"/>


_INTERNET /ACCESS_NETWORK_STATE_

Allows an application to create network sockets.

_ACCESS_WIFI_STATE_

Allows an application to view the information about the state of Wi-Fi.

_READ_PHONE_STATE_

Allows an application to monitor the app behavior to optimize the ads show.

_WRITE_EXTERNAL_STORAGE_

Allows an application to download ad creatives.

_SYSTEM_ALERT_WI> NDOW_

Allows using floating icon ad.

If you have any questions regarding the permissions, feel free to contact us 
publisher@mobvista.com.


 

**2. AdListener**

AdListener is an optional function; all the ad types can be listened if needed.

    //simply use
    IAdListener adListener = new IAdListener() {
			    @Override
			    public void onAdLoaded() {
				    //do something…
			    }

                            @Override
			    public void onAdFailToLoad() {
				    //do something…
			    }

                            @Override
			    public void onAdShow() {
				    //do something…
			    }

                            @Override
			    public void onAdClick() {
				    //do something…
			    }

                            @Override
			    public void onAdClose() {
				    //do something…
			    }
		    });
 


 