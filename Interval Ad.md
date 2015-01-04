Show an ad when users return to your app after an interval. If users come back in 5 minutes, ads won’t be shown in order to protect user experience.

```java
    // In onResume()
    @Override 
    Protected void onResume() {
        super.onResume();
        mMobvistaAd.showReturnAds();
    }
```