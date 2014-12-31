Show an overlay with three slide-able ads, which is designed to display over your app, while the app is still visible in the background. This is one of the most popular ad formats for publishers.

```java
    //simply use 
    //show the ad we loaded.
    mMobvistaAd.showOverlayAd();
    //load the next ad
    mMobvistaAd.loadOverlayAd(this, null); 
```

    
> **IMPORTANT:** loading an ad might take a few seconds so it's important not to show the ad immediately after loading it. In case you call showOverlayAd() while the ad hasn't been successfully loaded yet, nothing will be displayed. You can use the **AdListener** callback to check if an ad was loaded and ready to use (see [Adding Callbacks](https://github.com/mobvistateam/ADN/wiki/Adding-Callbacks)).

Integrating with AdListener callback (**Recommended**)    
```java
    mMobvistaAd.loadOverlayAd(this, new AdListener() {
            @Override
            public void onAdLoaded() {
                //now we get the ad loaded, show it.
                mMobvistaAd.showOverlayAd();
            }
            //hide other method here...
        });
```

And you can check the ad is ready to show by this code:
```java
    //check the ad is ready, you can call this method anytime you want.
    mMobvistaAd.isOverlayAdReady();
```