Beautifully designed by Mobvista, Full screen is even more capable than before. With excellent user experience, it helps you earn more and engage more.    

> Note: Full Screen supports mediation, update the configuration on your [Dashboard](https://dev.mobvista.com/user/login/).

```java
    //simply use 
    //show the ad we loaded.
    mMobvistaAd.showFullscreenAd();
    //load the next ad
    mMobvistaAd.loadFullscreenAd(this, null); 
```

    
> **IMPORTANT:** loading an ad might take a few seconds so it's important not to show the ad immediately after loading it. In case you call showFullscreenAd() while the ad hasn't been successfully loaded yet, nothing will be displayed. You can use the **AdListener** callback to check if an ad was loaded and ready to use (see [Adding Callbacks](https://github.com/mobvistateam/ADN/wiki/Adding-Callbacks)).

Integrating with AdListener callback (**Recommended**)    
```java
    mMobvistaAd.loadFullscreenAd(this, new AdListener() {
            @Override
            public void onAdLoaded() {
                //now we get the ad loaded, show it.
                mMobvistaAd.showFullscreenAd();
            }
            //hide other method here...
    });
```

And you can check the ad is ready to show by this code:
```java
    //check the ad is ready, you can call this method anytime you want.
    mMobvistaAd.isFullscreenAdReady();
```

**We strongly recommend displaying the full screen ad on the app start phase, exit phase or other interactive phase, for example when user finish a stage in the app.**

* [Try Splash Ad](https://github.com/mobvistateam/ADN/wiki/Splash-Ad)       
* [Try Interval Ad](https://github.com/mobvistateam/ADN/wiki/Interval-Ad)  
* [Try Exit Ad](https://github.com/mobvistateam/ADN/wiki/Exit-Ad)
