###Mobvista SDk Lite

###V4.0.1

The "Lite" version of MobvistaSDK is design for experienced developers & highly customized situation. It provided some raw-data level interfaces, such as campaigns data,tracking url. Developer can have own UI & interaction design with this data. Ads can be completely native.

### Interface Ranking

> For different situation, interfaces are classify into 3 "Rank", from Rank1 - Rank3, different rank can **not** be mixed use, choose one rank a time.    
>     
> * Rank1: for advanced use, raw data, nothing else.      
> * Rank2: for normal use, easy tracking, such like: app list style    
> * Rank3: for simple use, just 2 line code, such like: icon style    
    

### Interface Detail

**Rank 1**    
Just get raw data of the campaigns, you should handle all the lifecycle of the ads by yourself, such as show, click, download or redirection.

```java

 //Initialization the SDK
 mobvistaAd = new MobvistaAd(this, "1",  "8a74b3df992e13e1ef0f70d72a35c6d2");
 
 //when ready, get ads data(about the detail of Campaign entity, see below)
 List<Campaign> list = mobvistaAd.getRawAds(5);

 //You should handle the show & click & tracking by yourself...
 

```

**Rank 2**   
Provided raw data of the campaigns, and tracking methods: show, click. With this rank of interfaces, you should just handling the UI stuff.

```java

 //Initialization the SDK
 mobvistaAd = new MobvistaAd(this, "1",  "8a74b3df992e13e1ef0f70d72a35c6d2");
 
 //when ready, get ads data(about the detail of Campaign entity, see below)
 List<Campaign> list = mobvistaAd.getAds(5);
 
 //when you show the ad, call the method for tracking
 adShow(campaign.getId());

 //when the ad clicked, call the method for tracking
 adClick(campaign.getId());
     
 

```


**Rank 3**   
A simple way to bind ad to view, you just passing a view to SDK, it will bind this view with ad, and handle the click event of this view.

```java

 //Initialization the SDK
 mobvistaAd = new MobvistaAd(this, "1",  "8a74b3df992e13e1ef0f70d72a35c6d2");
 
 //bind a view to SDK, such like an icon
 //param: view can be any view in your layout
 mobvistaAd.bind(view);
 
 //return: boolean, true=bind success, false=failed

```

Or with listener

```java

 //Initialization the SDK
 mobvistaAd = new MobvistaAd(this, "1",  "8a74b3df992e13e1ef0f70d72a35c6d2"); 
    
 //the 2nd param here is to set "preClick" feature
 //with "preClick" feature, SDK will auto go through redirection & get the final url of campaign.
 mMobvistaAd.bind(view, true, new AdListener() {
            @Override
            public void onViewClick(Campaign campaign) {
                //view clicked
            }

            @Override
            public void onFinish(Campaign campaign, String url) {
                //reach GooglePlay or webpage
            }

            @Override
            public void onFailed(Campaign campaign, String msg) {
                //redirection failed
            }

            @Override
            public void onDownloadStart(Campaign campaign) {
                //start download an APK (only APK Campaign will invoke this callback)
            }

            @Override
            public void onDownloadFinish(Campaign campaign) {
                //finished download an APK (only APK Campaign will invoke this callback)
            }
        });
```


**Entity Detail: Campaign**
```java

    private long id;

    private String packageName;   //package name of this Campaign

    private String appName;       //app name of this Campaign

    private String appDesc;       //app description

    private String iconUrl;       //icon url

    private String imageUrl;      //image url

    private String impressionURL;   //impression URL

    private String noticeUrl;     //if not null, when click, use this URL for tracking

    private String clickURL;      //when click, use this URL for jump(market) or download

    private long timestamp;      //timestamp


```

