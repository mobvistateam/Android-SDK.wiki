> NOTE    
> If you need to obfuscation your code with proguard, please exclude the .jar file like this:
    
```
-keep class com.mobvista.** {*; } 
-keep interface com.mobvista.** {*; } 
```