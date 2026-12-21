<p align="left"><img src="docs/readme-icon.png" width="108" alt="Editroom icon"></p>

# Editroom Chinese

**English** | [简体中文](README.zh-CN.md)

A community **Simplified Chinese localization** of [Editroom](https://github.com/robbietilton/Editroom) 1.3.12 — a free, open-source, fast video editor for macOS.

This repository is based on the upstream MIT-licensed source code and on the Chinese translation from upstream PR [#10](https://github.com/robbietilton/Editroom/pull/10) by [Pengjingyu1992](https://github.com/Pengjingyu1992), updated and completed for version 1.3.12. It is not affiliated with the upstream author.

![Editroom](docs/screenshot.webp)

## What's included

- Complete Simplified Chinese UI: menus, media library, sequence settings, inspector panels, timeline, export, Magic agent panel, settings and dialogs
- Upstream Editroom 1.3.12 source code with all Chinese strings compiled in
- String Catalog based localization (`Localizable.xcstrings`, `InfoPlist.xcstrings`)
- A GitHub Actions workflow that builds an ad-hoc signed app without any signing certificate

## Download & install

1. Download `Editroom-1.3.12-zh.1.app.zip` from [Releases](https://github.com/Apill1/Editroom-Chinese/releases/latest).
2. Unzip it and move `Editroom.app` into `/Applications`.
3. The build is ad-hoc signed (not notarized). Remove the quarantine flag before first launch:

   ```sh
   xattr -dr com.apple.quarantine /Applications/Editroom.app
   ```

   Or right-click the app and choose **Open** the first time.

The release build already carries the library-validation entitlement described below. Sparkle auto-updates are disabled for ad-hoc builds — update by downloading a newer release.

## Build from source

### GitHub Actions (no local Xcode needed)

Fork or clone this repository, open **Actions → Build → Run workflow** (input `test_release: false`), wait for the run, then download the `CrystalFetch` artifact (the artifact name is inherited from the CI workflow template). Extract `CrystalFetch.xcarchive.tgz`; the app is at:

`CrystalFetch.xcarchive/Products/Applications/Editroom.app`

### Locally with Xcode

Requires Xcode 26.6 or newer (the workflow uses Xcode 26.6 on a macOS 26 Intel runner).

```sh
git clone https://github.com/Apill1/Editroom-Chinese.git
cd Editroom-Chinese
xcodebuild archive \
  -archivePath build/Editroom \
  -scheme CrystalFetch \
  -configuration Release \
  CODE_SIGN_IDENTITY="-" \
  ONLY_ACTIVE_ARCH=NO
```

The scheme is named `CrystalFetch` because it comes from the CI workflow template; it builds `Editroom.app` (1.3.12). Then follow the signing section below.

## Signing and first launch (important)

The app is ad-hoc signed and bundles `Sparkle.framework`. If you built it yourself, it must be re-signed with the library-validation entitlement; otherwise it crashes at launch with:

```
Library not loaded: @rpath/Sparkle.framework/Versions/B/Sparkle
mapping process and mapped file (non-platform) have different Team IDs
```

Create `Editroom.entitlements`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>com.apple.security.cs.disable-library-validation</key>
    <true/>
</dict>
</plist>
```

Then:

```sh
codesign --force --deep --options runtime --entitlements Editroom.entitlements --sign - /Applications/Editroom.app
xattr -dr com.apple.quarantine /Applications/Editroom.app
```

The release zip is already re-signed this way.

## Localization

- `Editroom/Resources/Localizable.xcstrings` — String Catalog with the UI strings (892 keys in 1.3.12). Add more languages by adding locale columns in Xcode (or editing the JSON) and filling in translations.
- `Editroom/Resources/InfoPlist.xcstrings` — Info.plist strings.
- `Editroom/App/L10n.swift` — `L10n.tr(_:)` and `L10n.fmt(_:_:)` helpers.
- `Info.plist` — `CFBundleLocalizations` lists `en` and `zh-Hans`.
- Custom UI components (such as `PillButton`, `Card`, `Row`, `SettingsSection`, `ParamRow`) localize their `String` parameters internally.

To add a completely new language, add the locale to both `.xcstrings` files, list it in `CFBundleLocalizations`, then rebuild. System-provided dialogs follow the macOS system language.

The Chinese translation originally targeted v1.0.7 (upstream PR #10); it was merged into 1.3.12 here with the new 1.3.12 strings translated and UI helper components wired up.

## Credits & license

- [Editroom](https://github.com/robbietilton/Editroom) by Robbie Tilton — MIT License
- Simplified Chinese translation from upstream PR [#10](https://github.com/robbietilton/Editroom/pull/10) by Pengjingyu1992
- Additional 1.3.12 localization, build fixes and packaging in this repository

Licensed under the MIT License; see [LICENSE](LICENSE).
