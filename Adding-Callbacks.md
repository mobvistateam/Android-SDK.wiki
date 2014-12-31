You may optionally track ad lifecycle events like request failures or "click-through" by passing an object that implements **com.mobvista.cloud.sdk.AdListener**.
```java
    public interface AdListener {
        public void onAdLoaded();
        public void onAdFailToLoad();
        public void onAdShow();
        public void onAdClick();
        public void onAdClose();
    }
```
A separate class implementing AdListener may be defined, or you can choose to inline an AdListener object:
```java
    mMobvistaAd.loadFullscreenAd(this, new AdListener() {
         @Override
         public void onAdLoaded() {
             //do something…
         }
         @Override
         public void onAdFailToLoad() {
             //do something…
         }
         @Override
         public void onAdShow() {
             //do something…
         }
         @Override
         public void onAdClick() {
             //do something…
         }
         @Override
         public void onAdClose() {
             //do something…
	 }
    });
```

AdListener provides a default empty implementation for all of its ad lifecycle events. You only need to override the ad events you wish to implement.
    
> **public void onAdLoaded()**    
> Called when an ad is received.    
>     
> **public void onAdFailToLoad()**    
> Called when an ad request failed.        
>     
> **public void onAdShow()**    
> Called when an ad opens an overlay that covers the screen.    
>     
> **public void onAdClose()**    
> Called when the user is about to return to the application after clicking on an ad.    
>     
> **public void onAdClick()**    
> Called when an ad is clicked.    
>     