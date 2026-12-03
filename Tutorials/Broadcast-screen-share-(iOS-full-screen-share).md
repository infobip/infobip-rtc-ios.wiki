## Overview

Broadcast screen sharing uses Apple's Broadcast Upload Extension (`RPBroadcastSampleHandler`) to capture the entire
device screen. This runs in a separate process from your main app, which means:

- It can capture any app, games, or system UI
- It continues working when your app goes to background
- It requires inter-process communication via App Groups

The InfobipRTC SDK provides `InfobipRTCBroadcastExtension` framework that handles all the complexity of frame
processing, format conversion, and communication with your main app.

## Setup

### Step 1: Create Broadcast Upload Extension

1. In Xcode, go to **File → New → Target**
2. Select **Broadcast Upload Extension** and click **Next**
3. Enter a product name (e.g., `BroadcastExtension`)
4. Ensure **Include UI Extension** is unchecked
5. Click **Finish**
6. When prompted to activate the scheme, click **Cancel** (you'll run the main app, not the extension directly)

### Step 2: Create an App Group

App Groups enable communication between your main app and the broadcast extension through shared memory.

1. In Xcode, select your **main app target**
2. Go to **Signing & Capabilities**
3. Click **+ Capability** and add **App Groups**
4. Click the **+** button to create a new App Group
5. Enter an identifier (e.g., `group.com.yourcompany.yourapp`)
6. Repeat steps 1-5 for your **Broadcast Extension target** with the **same** App Group identifier

### Step 3: Add InfobipRTCBroadcastExtension Framework

#### Swift Package Manager

Add the `InfobipRTCBroadcastExtension` package to your Broadcast Extension target.

#### CocoaPods (discontinued)

CocoaPods publishing has been discontinued; version 2.6.14 is the last one available there
(see [Getting the SDK](Getting-the-SDK)). To stay on CocoaPods, pin that version in your `Podfile` and run `pod install`:

```ruby
target 'YourApp' do
  pod 'InfobipRTC', '2.6.14'
end

target 'BroadcastExtension' do
  pod 'InfobipRTCBroadcastExtension', '2.6.14'
end
```

### Step 4: Implement SampleHandler

Your `SampleHandler` class must subclass `InfobipRTCSampleHandler` and override the required `appGroup` property.

#### `appGroup` property (required)

Override this property to return your App Group identifier. This enables communication between the broadcast
extension and your main app through shared memory.

#### `onStopRequested(reason:)` method (optional)

Override this method to handle stop requests from the main app. This is called when:

- The main app calls `stopScreenShare()` programmatically
- The call ends or is hung up while screen sharing is active
- An error occurs in the main app that requires stopping the broadcast

If you implement this method, you should call `finishBroadcastWithError(_:)` to terminate the extension. iOS requires
broadcast extensions to finish with an error - there is no "success" termination path. The error message you provide
will be displayed to the user briefly by the system.

If you don't implement `onStopRequested`, the extension will continue running until the user manually stops it via
Control Center or the broadcast picker. This means programmatic stopping via `stopScreenShare()` won't work - use
the broadcast picker approach instead (see [Stopping Broadcast Screen Share](#stopping-broadcast-screen-share)).

#### Example Implementation

```swift
import InfobipRTCBroadcastExtension
import ReplayKit

class SampleHandler: InfobipRTCSampleHandler {
    override var appGroup: String {
        return "group.com.yourcompany.yourapp"  // Your App Group identifier
    }

    override func onStopRequested(reason: String) {
        let error = NSError(
            domain: "com.yourcompany.broadcast",
            code: 0,
            userInfo: [NSLocalizedDescriptionKey: reason]
        )
        finishBroadcastWithError(error)
    }
}
```

The `InfobipRTCSampleHandler` base class handles:

- Receiving video frames from ReplayKit
- Converting frames to the appropriate format using Metal GPU acceleration
- Writing frames to shared memory for the main app to read
- Frame rate throttling and resolution limiting to stay within memory limits
- Communication with the main app via Darwin notifications

### Step 5: Add Broadcast Picker to Your UI

Add `RPSystemBroadcastPickerView` to your UI. This is the system-provided button that users tap to start broadcasting:

```swift
import ReplayKit

class CallViewController: UIViewController {
    private var broadcastPicker: RPSystemBroadcastPickerView?

    func setupBroadcastPicker() {
        let picker = RPSystemBroadcastPickerView(frame: CGRect(x: 0, y: 0, width: 50, height: 50))
        picker.preferredExtension = "com.yourcompany.yourapp.BroadcastExtension"  // Your extension's bundle ID
        picker.showsMicrophoneButton = false

        // Add to your view hierarchy
        view.addSubview(picker)
        broadcastPicker = picker
    }
}
```

> **Note**: The broadcast picker's bundle identifier must match your Broadcast Extension's bundle identifier exactly.

## Usage

### Starting Broadcast Screen Share

To start broadcast screen sharing, call `startScreenShare` with broadcast options **before** the user taps the
broadcast picker:

```swift
func startBroadcastScreenShare() {
    guard let call = getInfobipRTCInstance().getActiveApplicationCall() else { return }

    do {
        let options = ScreenShareOptions(
            mode: .broadcast,
            appGroup: "group.com.yourcompany.yourapp"
        )
        try call.startScreenShare(options)

        // Now prompt user to tap the broadcast picker
        // The SDK will wait for the broadcast extension to start
    } catch {
        print("Failed to start screen share: \(error)")
    }
}
```

Once `startScreenShare` is called, the SDK sets up notification listeners and waits for the broadcast extension to
start. When the user taps the broadcast picker and begins broadcasting, the `onScreenShareAdded` event will be
triggered.

### Stopping Broadcast Screen Share

There are two ways to stop broadcast screen sharing:

#### Option 1: User-Initiated Stop (Recommended)

Show the broadcast picker again and let the user tap the stop button. This is the recommended approach because iOS
handles the extension lifecycle directly, providing a cleaner user experience:

```swift
func stopBroadcastScreenShare() {
    // Simply show the picker - user taps the stop button
    showBroadcastPicker()
    // The SDK will automatically receive the stop notification and trigger onScreenShareRemoved
}

private func showBroadcastPicker() {
    guard let picker = broadcastPicker else { return }

    for subview in picker.subviews {
        if let button = subview as? UIButton {
            button.sendActions(for: .touchUpInside)
            break
        }
    }
}
```

When the user taps stop in the picker, iOS stops the broadcast extension and the SDK automatically detects this,
triggering `onScreenShareRemoved`. No need to call `stopScreenShare()`.

#### Option 2: Programmatic Stop

Alternatively, you can stop the broadcast programmatically from your app:

```swift
func stopBroadcastScreenShare() {
    guard let call = getInfobipRTCInstance().getActiveApplicationCall() else { return }

    do {
        try call.stopScreenShare()
        // This signals the broadcast extension to stop
    } catch {
        print("Failed to stop screen share: \(error)")
    }
}
```

This sends a stop request to the broadcast extension, which will trigger `onStopRequested` in your `SampleHandler`.

> **Note**: Option 1 is preferred because it lets iOS manage the extension lifecycle directly. Option 2 requires
> your `SampleHandler` to properly implement `onStopRequested` and call `finishBroadcastWithError`.

### Handling Events

Listen for screen share events in your event listener:

```swift
class CallListener: ApplicationCallEventListener {
    func onScreenShareAdded(_ event: ScreenShareAddedEvent) {
        // Broadcast screen share started successfully
        // Optionally render locally
        event.track.addRenderer(localScreenShareView)
    }

    func onScreenShareRemoved(_ event: ScreenShareRemovedEvent) {
        // Screen share stopped
        // event.reason indicates why it was removed
    }
}
```

## Programmatic Broadcast Picker Trigger

If you want to trigger the broadcast picker programmatically (e.g., from your own button), you can simulate a tap:

```swift
func showBroadcastPicker() {
    guard let picker = broadcastPicker else { return }

    for subview in picker.subviews {
        if let button = subview as? UIButton {
            button.sendActions(for: .touchUpInside)
            break
        }
    }
}
```

## Complete Example

Here's a complete example of integrating broadcast screen share:

```swift
import UIKit
import ReplayKit
import InfobipRTC

class CallViewController: UIViewController {
    private var broadcastPicker: RPSystemBroadcastPickerView?
    private let appGroup = "group.com.yourcompany.yourapp"
    private let extensionBundleId = "com.yourcompany.yourapp.BroadcastExtension"

    override func viewDidLoad() {
        super.viewDidLoad()
        setupBroadcastPicker()
    }

    private func setupBroadcastPicker() {
        let picker = RPSystemBroadcastPickerView(frame: CGRect(x: 0, y: 0, width: 50, height: 50))
        picker.preferredExtension = extensionBundleId
        picker.showsMicrophoneButton = false
        picker.isHidden = true  // Show only when needed
        view.addSubview(picker)
        broadcastPicker = picker
    }

    @IBAction func screenShareButtonTapped(_ sender: UIButton) {
        guard let call = getInfobipRTCInstance().getActiveApplicationCall() else { return }

        if call.hasScreenShare() {
            // Show picker so user can tap stop (recommended)
            showBroadcastPicker()
        } else {
            startBroadcastScreenShare()
        }
    }

    private func startBroadcastScreenShare() {
        guard let call = getInfobipRTCInstance().getActiveApplicationCall() else { return }

        do {
            let options = ScreenShareOptions(mode: .broadcast, appGroup: appGroup)
            try call.startScreenShare(options)

            // Trigger the broadcast picker for user to start
            showBroadcastPicker()
        } catch {
            print("Failed to start screen share: \(error)")
        }
    }

    private func showBroadcastPicker() {
        guard let picker = broadcastPicker else { return }

        for subview in picker.subviews {
            if let button = subview as? UIButton {
                button.sendActions(for: .touchUpInside)
                break
            }
        }
    }
}
```

## Troubleshooting

### Broadcast Extension Not Starting

- Verify the `preferredExtension` bundle identifier matches your extension exactly
- Ensure the App Group is configured in both targets
- Check that `InfobipRTCBroadcastExtension` is linked to your extension target

### Screen Share Not Appearing in Call

- Ensure `startScreenShare` is called before the user taps the broadcast picker
- Verify the `appGroup` parameter matches exactly in both SampleHandler and ScreenShareOptions
- Check that the call is established before starting screen share
