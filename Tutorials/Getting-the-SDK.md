There are few ways that you can get our SDK. We publish it on CocoaPods and Carthage.

If you want to add it as a CocoaPod dependency, add the following to your Podfile:

```ruby
pod 'InfobipRTC'
```

If you want to use Carthage dependency manager, add these dependencies to your Cartfile:

```ogdl
github "infobip/infobip-rtc-ios" ~> 1.3.0
binary "https://rtc.cdn.infobip.com/webrtc/ios/releases.json" >= 1.0.31369
```

After which you would use it in your project like this:

```swift
import InfobipRTC
```
