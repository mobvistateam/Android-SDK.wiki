Beautifully designed by Mobvista, Interstitial is even more capable than before. With excellent user experience, it helps you earn more and engage more.        
    
> Note: Confirm you have done the mandatory steps before. ([See here](https://github.com/mobvistateam/ADN/wiki/Quick-Start)) 
    
> Note: Full Screen supports mediation, update the configuration on your [Dashboard](https://dev.mobvista.com/user/login/).

```java
    //simply use 
    //show an interstitial ad, ad will auto display when it loaded
    mMobvistaAd.showAd(); 
```

### AdListener Callback
    
> **IMPORTANT:** loading an ad might take a few seconds so it's important not to show the ad immediately after loading it. In case you call showAd() while the ad hasn't been successfully loaded yet, nothing will be displayed. You can use the **AdListener** callback to check if an ad was loaded and ready to use (see [Adding Callbacks](https://github.com/mobvistateam/ADN/wiki/Adding-Callbacks)).

Integrating with AdListener callback (**Recommended**)    
```java
    mMobvistaAd.loadAd(this, new AdListener() {
            @Override
            public void onAdLoaded() {
                //now we get the ad loaded, show it.
                mMobvistaAd.showAd();
            }
            //hide other method here...
    });
```


### Scenario

**Displaying the Interstitial ad on the app start phase, exit phase or other interactive phase, right place to display the ad will greatly improve your eCPM. Scenario is to help you to do this choice smartly**
     
Example:
     

**We strongly recommend displaying the Interstitial ad on the app start phase, exit phase or other interactive phase, for example when user finish a stage in the app.**

* [Try Splash Ad](https://github.com/mobvistateam/ADN/wiki/Splash-Ad)       
* [Try Exit Ad](https://github.com/mobvistateam/ADN/wiki/Exit-Ad)