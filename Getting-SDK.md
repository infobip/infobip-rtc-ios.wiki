There are a few ways that you can get our SDK. We publish it on CocoaPods and Carthage.

If you want to add it as a CocoaPod dependency, add the following to your Podfile: 
```
pod 'InfobipRTC'
```


If you want to use Carthage dependency manager, add these dependencies to your Cartfile: 

```
github "infobip/infobip-rtc-ios" >= 1.1.6
github "cesarferreira/SwiftEventBus" >= 5.0.1
github "daltoniam/Starscream" >= 4.0.4
binary "https://rtc.cdn.infobip.com/webrtc/ios/releases.json" >= 1.0.31369
```

And then use it in your project like this:

```
import InfobipRTC
```
