The 3D App-wall is the most engaged ad format, with eye-catching design, users can interact with the app wall by sliding the ads, this powerful ad format boosts your conversation rate and revenue dramatically. 

```java
    //simply use 
    //show the ad we loaded.
    mMobvistaAd.showAppwallAd();
    //load the next ad
    mMobvistaAd.loadAppwallAd(this, null); 
```

    
> **IMPORTANT:** loading an ad might take a few seconds so it's important not to show the ad immediately after loading it. In case you call showAppwallAd() while the ad hasn't been successfully loaded yet, nothing will be displayed. You can use the **AdListener** callback to check if an ad was loaded and ready to use (see [Adding Callbacks](https://github.com/mobvistateam/ADN/wiki/Adding-Callbacks)).

Integrating with AdListener callback (**Recommended**)    
```java
    mMobvistaAd.loadAppwallAd(this, new AdListener() {
            @Override
            public void onAdLoaded() {
                //now we get the ad loaded, show it.
                mMobvistaAd.showAppwallAd();
            }
            //hide other method here...
        });
```

And you can check the ad is ready to show by this code:
```java
    //check the ad is ready, you can call this method anytime you want.
    mMobvistaAd.isAppwallAdReady();
```