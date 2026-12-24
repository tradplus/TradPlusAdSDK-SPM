# TradPlusAdSDK Swift Package

Swift Package Manager support for the TradPlusAdSDK main package.

## Installation

Add the package dependency in Xcode:

```text
https://github.com/tradplus/TradPlusAdSDK-SPM.git
```

Or add it to `Package.swift`:

```swift
.package(url: "https://github.com/tradplus/TradPlusAdSDK-SPM.git", .upToNextMinor(from: "15.21.0"))
```

In Xcode, select **Up to Next Minor Version** starting at `15.21.0` for the main SDK and each TradPlus adapter.

## Contents

This package contains:

- `TradPlusAds` main SDK
- `TPCrossAdapter` (TP Cross, bundled by default)
- `TPExchange` dependency (`13.8.90`)

Third-party adapter packages are distributed in separate repositories, for example:

```text
https://github.com/tradplus/TradPlusAdSDK-SPM-AdMob.git
```

## Demo

A runnable SPM sample project is available at:

```text
https://github.com/tradplus/TradPlusAdSDK-SPM-Demo.git
```

Clone the repo, open `TradPlusDemo.xcodeproj`, and build. No CocoaPods required.

For CocoaPods integration, see [tradplus-ios-demo](https://github.com/tradplus/tradplus-ios-demo).

## Notes

- **Required:** add `$(inherited) -ObjC` to the app target's `Other Linker Flags` for both Debug and Release configurations.
- Adapter classes are discovered by name at runtime. Without `-ObjC`, the app may build successfully while adapter classes are omitted from the executable.
- Release `15.21.0` binary assets:
  - `TradPlusAds-15.21.0.xcframework.zip`
  - `TPCrossAdapter-15.21.0.xcframework.zip`
