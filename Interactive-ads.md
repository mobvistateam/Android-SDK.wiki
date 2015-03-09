Interactive ad is another choice for displaying interstitial ad. It is a little icon floating in the screen, when clicked, the loaded interstitial ad will be triggered .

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
    
or you can define the view by yourself, and let SDK to handle the onClick() event.
```java
    //here is a view in your layout
    ImageView mIcon = new ImageView(this);
    
    //load ad & link it to your view
    mMobvistaAd.loadAd(this, new AdListener() {
        @Override
        public void onAdLoaded() {
            //mIcon can be any view in your layout
            mMobvistaAd.showInteractive(MyActivity.this, mIcon);
        }
    }, MobvistaAd.SCENARIO_INTERSTITIAL);
```
    
Optional Parameters:    
The param is an object, you can pass int or view
* int: the resourceId for custom icon.   
* view: any view in your layout, and SDK will handle the onClick event.