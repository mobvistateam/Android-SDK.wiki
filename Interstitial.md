Beautifully designed by Mobvista, Interstitial is even more capable than before. With excellent user experience, it helps you earn more and engage more.        
    
> Note: Confirm you have done the mandatory steps before. ([See here](https://github.com/mobvistateam/ADN/wiki/Quick-Start)) 
    
> Note: Full Screen supports mediation, update the configuration on your [Dashboard](https://dev.mobvista.com/user/login/).

```java
    //simply use 
    //show an interstitial ad, ad will auto display when it loaded
    mMobvistaAd.showAd(); 
```
    
    
    
#### AdListener Callback
    
> **IMPORTANT:** loading an ad might take a few seconds so it's important not to show the ad immediately after loading it. In case you call showAd() while the ad hasn't been successfully loaded yet, nothing will be displayed. You can use the **AdListener** callback to check if an ad was loaded and ready to use (see [Adding Callbacks](https://github.com/mobvistateam/ADN/wiki/Adding-Callbacks)).

Integrating with AdListener callback (**Recommended**)    
```java
    mMobvistaAd.loadAd(this, new AdListener() {
            @Override
            public void onAdLoaded() {
                //now we get the ad loaded, show it.
                //You can replace the AdListener when calling showAd(), see showAd(AdListener listener)
                mMobvistaAd.showAd();
            }
            //hide other method here...
    });
```

    
    

#### Scenario

Displaying the Interstitial ad on the app start phase, exit phase or other interactive phase, Scenario is to help you to do this choice smartly.
     
Example:
     
```java
    //you can cache different scenario (like onCreate() lifecycle), and show it when you want.
    mMobvistaAd.loadAd(this, mAdListener(), MobvistaAd.SCENARIO_SPLASH);
    mMobvistaAd.loadAd(this, mAdListener(), MobvistaAd.SCENARIO_INTERSTITIAL);

    // hide other code here...

    // when you want to dialpay an normal Interstitial
    mMobvistaAd.showAd(MobvistaAd.SCENARIO_INTERSTITIAL);
    
    // hide other code here...

    // when you want to dialpay an splash
    mMobvistaAd.showAd(MobvistaAd.SCENARIO_SPLASH);

```
     

**We strongly recommend use the scenario feature. it will greatly improve your eCPM.**    
For more detail about scenario, see below:
* [Normal Interstitial Ad](https://github.com/mobvistateam/ADN/wiki/Splash-Ad)         
* [Try Splash Ad](https://github.com/mobvistateam/ADN/wiki/Splash-Ad)       
* [Try Exit Ad](https://github.com/mobvistateam/ADN/wiki/Exit-Ad)