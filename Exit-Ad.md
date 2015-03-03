Show an ad when users exit your app, with a well designed overlay, you catch the last chance to get installs.
```java
    //In onCreate()
    mMobvistaAd.loadAd(this, new AdListener() {
        @Override
        public void onAdClose() {
            // when ad close, finish the activity also.
            finish();
        }
    }, MobvistaAd.SCENARIO_EXIT);
    
    // hide other code here...

    // when exit, such like in onBackPressed() method
    @Override
    public void onBackPressed() {
        if(!mMobvistaAd.showAd(MobvistaAd.SCENARIO_EXIT)){
            super.onBackPressed();
        }
    }
```
Method return:     
* boolean: true for and exit ad is shown. false for nothing to show, run your exit code anyway.