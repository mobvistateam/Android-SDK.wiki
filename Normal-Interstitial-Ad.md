A Full example for normal interstitial.
```java
    //In onCreate()
    mMobvistaAd.loadAd(this, new AdListener() {
            @Override
            public void onAdLoaded() {
                //now we get the ad loaded, show it.
                mMobvistaAd.showAd(MobvistaAd.SCENARIO_INTERSTITIAL);
            }
    }, MobvistaAd.SCENARIO_INTERSTITIAL);

```
