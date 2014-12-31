### Banners 
To show the Banner Ads, add the following code in your application.
```java
    //simply use
    //mMobvistaAd is the instance we created before
    View banner = mMobvistaAd.getBannerAdView(this, null);
```
Or with AdListener. You may optionally track ad lifecycle events like request failures or "click-through" by passing an AdListener Object that implements com.mobvista.cloud.sdk.AdListener. More about AdListener usage, please refer to [Adding callbacks](www.google.com).
```java
    View banner = mMobvistaAd.getBannerAdView(this, mAdListener);
```
Then you get the banner view, add to your layout. example:
```java
    //here is our banner view
     View banner = mMobvistaAd.getBannerAdView(this, null);

    // Get the layout of the entire activity
    RelativeLayout mainLayout = (RelativeLayout)findViewById(R.id.mainLayout);   
    mainLayout.addView(banner);
```