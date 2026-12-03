There are several ways to install our SDK. We publish it on Swift Package Manager and Carthage.

#### Swift Package Manager

If you want to install our SDK using Swift Package Manager, add the GitHub repository
`https://github.com/infobip/infobip-rtc-ios/` as a Swift Package. In Xcode, choose **File > Add Package
Dependencies...**, enter the repository URL, select the version rule you want to follow, and add the package to your
application target.

#### Carthage

If you want to use Carthage dependency manager, add these dependencies to your `Cartfile`:

```ogdl
github "infobip/infobip-rtc-ios" ~> 2.0.0
binary "https://rtc.cdn.infobip.com/webrtc/ios/releases.json" >= 1.0.37785
```

When using it for the first time, run `carthage bootstrap --use-xcframeworks`. Otherwise,
run `carthage update --use-xcframeworks` to update dependencies.

Find `InfobipRTC.xcframework` in the `Carthage/Build` folder and drag and drop it in
the `Frameworks, Libraries, and Embedded Content` section of your application target's General settings.

#### CocoaPods (discontinued)

Publishing to CocoaPods has been discontinued, because CocoaPods trunk became read-only on December 2, 2026. The last
version released to CocoaPods is **2.6.14**, and it stays available there for projects that already use it.

To use newer versions, remove `InfobipRTC` (and `InfobipRTCBroadcastExtension`, if you use it) from your `Podfile`, run
`pod install`, and install the SDK using Swift Package Manager or Carthage, as described above.

If you need to stay on CocoaPods, pin the last available version in your `Podfile` and run `pod install`:

```ruby
pod 'InfobipRTC', '2.6.14'
```

#### Using the SDK

Once the SDK is installed, it is available for use in your project as:

```swift
import InfobipRTC
```
