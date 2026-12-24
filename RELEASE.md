# TradPlusAdSDK-SPM 15.21.0

## Release contents

- `TradPlusAds-15.21.0.xcframework.zip`
- `TPCrossAdapter-15.21.0.xcframework.zip`
- TPExchange pinned to `13.8.90`

TPCrossAdapter ships with the main package. Each binary is a GitHub Release
asset with a SHA-256 checksum in `Package.swift`.

## Integration

In Xcode, select **Up to Next Minor Version** starting at `15.21.0` for the
main package and each TradPlus adapter. This allows 15.21.x patch releases.
When upgrading from 15.20.x, update the main package and all directly
referenced TradPlus adapters together.

The main SDK requires iOS 12. Individual networks may require a higher
deployment target. Add `$(inherited) -ObjC` to Other Linker Flags for both
Debug and Release.
