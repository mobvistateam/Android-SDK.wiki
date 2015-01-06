Show an ad when users exit your app, with a well designed overlay, you catch the last chance to get installs. 
```java
    // In onKeyDown()
    @Override
    public boolean onKeyDown(int keyCode, KeyEvent event) {
        if (event.getKeyCode() == KeyEvent.KEYCODE_BACK
                && event.getAction() == KeyEvent.ACTION_DOWN) {
            mMobvistaAd.showQuitAd (null);
            return true;
        }
        return super.onKeyDown(keyCode, event);
    }

```