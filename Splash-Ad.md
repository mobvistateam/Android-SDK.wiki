Show an ad when loading your app, and it can be used as a loading splash page in your app.
```java
    //In onCreate()
    mMobvistaAd.loadAd(this, new AdListener() {
        @Override
        public void onAdLoaded() {
            mMobvistaAd.showAd(MobvistaAd.SCENARIO_SPLASH);
            //the splash Ad will last 7 second by default.
            //or you can use mMobvistaAd.showAd(MobvistaAd.SCENARIO_SPLASH, 5000); to define an auto close time for splash
        }
    }, MobvistaAd.SCENARIO_SPLASH);
```
Optional Parameters:     
* int: auto close delay in millisecond, -1 for always.    