Interactive is and other choice for display interstitial ad. It is a little icon that floating in screen, when clicked, trigger the loaded interstitial ad.

```java
    //simply use
    mMobvistaAd.showInteractive(this, 0);
```
    
or you can define the icon by yourself, and cache the ad.
```java
    mMobvistaAd.loadAd(this, new AdListener() {
        @Override
        public void onAdLoaded() {
            //R.drawable.my_icon is the id for custom icon.
            mMobvistaAd.showInteractive(MyActivity.this, R.drawable.my_icon);
        }
    }, MobvistaAd.SCENARIO_INTERSTITIAL);
```
    
Optional Parameters:     
* int: the resourceId for custom icon.   