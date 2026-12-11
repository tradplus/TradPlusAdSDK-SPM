# TradPlusAdSDK Swift Package

Swift Package Manager support for the TradPlusAdSDK main package.

## Installation

Add the package dependency in Xcode:

```text
https://github.com/tradplus/TradPlusAdSDK-SPM.git
```

Or add it to `Package.swift`:

```swift
.package(url: "https://github.com/tradplus/TradPlusAdSDK-SPM.git", exact: "15.20.0")
```

Recommended dependency rule in Xcode: **Exact Version** `15.20.0`.

## Contents

This package contains:

- `TradPlusAds` main SDK
- `TPCrossAdapter` (TP Cross, bundled by default)
- `TPExchange` dependency (`13.8.80`)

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
- Release `15.20.0` binary assets:
  - `TradPlusAds-15.20.0.xcframework.zip`
  - `TPCrossAdapter-15.20.0.xcframework.zip`
