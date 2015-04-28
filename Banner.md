To show the Banner Ads, add the following code in your application.     
> Note: Confirm you have done the mandatory steps before. ([See here](https://github.com/mobvistateam/ADN/wiki/Quick-Start))
     
```java
    //simply use
    //mMobvistaAd is the instance of MobvistaAd we created before.    
    View banner = mMobvistaAd.getBannerAdView(this, null);
```
You may optionally track ad lifecycle events like request failures or "click-through" by passing an AdListener Object that implements com.mobvista.cloud.sdk.AdListener. More about AdListener usage, please refer to [Adding Callbacks](https://github.com/mobvistateam/ADN/wiki/Adding-Callbacks).   
```java
    //with AdListener
    View banner = mMobvistaAd.getBannerAdView(this, mAdListener);
```
Then you get the banner view, add to your layout.    
Example:
```java
    //here is our banner view
     View banner = mMobvistaAd.getBannerAdView(this, null);

    // Get the layout of the entire activity
    RelativeLayout mainLayout = (RelativeLayout)findViewById(R.id.mainLayout);   
    mainLayout.addView(banner);
```

> Note: Banner supports mediation, update the configuration on your [Dashboard](https://dev.mobvista.com/user/login/).

# Multiple Banners
For adding two banners (on the top and bottom of the view) you can use the code bellow:
```java
    private MobvistaAd mMobvistaAd;
    private View bannerH, bannerF;
    private RelativeLayout head,foot;
...
    protected void onCreate(Bundle savedInstanceState) {
...
        mMobvistaAd = new MobvistaAd(MainActivity.this, APP_ID, APP_KEY);
        synchronized (mMobvistaAd) {
            bannerH =  mMobvistaAd.getBannerAdView(MainActivity.this,null);
            head.addView(bannerH);
            bannerF = new View(MainActivity.this);
            bannerF = mMobvistaAd.getBannerAdView(MainActivity.this,null);
            foot.addView(bannerF);
        }
}
```