
# openssl-iosx

> **Now available through [otok](https://otok-dev.github.io/).** otok builds OpenSSL from source on your machine, for the platforms of your app, and hands the result to Xcode as a local Swift package: see [Using otok](#using-otok-recommended). The build scripts and the CocoaPods pod described below remain available.

## Overview

`openssl-iosx` is a build and distribution project that produces **precompiled OpenSSL static libraries packaged as XCFrameworks** for Apple platforms.

This repository **does not contain precompiled OpenSSL binaries**.  
Precompiled artifacts are published separately via **GitHub Releases**.

This repository **does not contain OpenSSL source code** and **does not provide OpenSSL API documentation or usage examples**.

The scope of this project is intentionally limited to building and distributing binaries.

---

## Supported Platforms

OpenSSL libraries are built for:
* iOS / iOS Simulator
* watchOS / watchOS Simulator
* tvOS / tvOS Simulator
* visionOS / visionOS Simulator
* macOS
* Mac Catalyst
  
Both Intel (`x86_64`) and Apple Silicon (`arm64`) architectures are supported where applicable.


---

## Supported OpenSSL Versions

Supported OpenSSL 4.1.x upstream versions: [4.1.1](https://github.com/apotocki/openssl-iosx/tree/4.1.1), [4.1.0](https://github.com/apotocki/openssl-iosx/tree/4.1.0)

Supported OpenSSL 4.0.x upstream versions: [4.0.4](https://github.com/apotocki/openssl-iosx/tree/4.0.4), [4.0.3](https://github.com/apotocki/openssl-iosx/tree/4.0.3), [4.0.2](https://github.com/apotocki/openssl-iosx/tree/4.0.2), [4.0.1](https://github.com/apotocki/openssl-iosx/tree/4.0.1), [4.0.0](https://github.com/apotocki/openssl-iosx/tree/4.0.0)

Supported OpenSSL 3.6.x upstream versions: [3.6.5](https://github.com/apotocki/openssl-iosx/tree/3.6.5), [3.6.4](https://github.com/apotocki/openssl-iosx/tree/3.6.4), [3.6.3](https://github.com/apotocki/openssl-iosx/tree/3.6.3), [3.6.2](https://github.com/apotocki/openssl-iosx/tree/3.6.2), [3.6.1](https://github.com/apotocki/openssl-iosx/tree/3.6.1), [3.6.0](https://github.com/apotocki/openssl-iosx/tree/3.6.0)

Supported OpenSSL 3.5.x upstream versions: [3.5.10](https://github.com/apotocki/openssl-iosx/tree/3.5.10), [3.5.9](https://github.com/apotocki/openssl-iosx/tree/3.5.9), [3.5.8](https://github.com/apotocki/openssl-iosx/tree/3.5.8), [3.5.7](https://github.com/apotocki/openssl-iosx/tree/3.5.7), [3.5.6](https://github.com/apotocki/openssl-iosx/tree/3.5.6), [3.5.5](https://github.com/apotocki/openssl-iosx/tree/3.5.5), [3.5.4](https://github.com/apotocki/openssl-iosx/tree/3.5.4), [3.5.3](https://github.com/apotocki/openssl-iosx/tree/3.5.3), [3.5.2](https://github.com/apotocki/openssl-iosx/tree/3.5.2), [3.5.1](https://github.com/apotocki/openssl-iosx/tree/3.5.1), [3.5.0](https://github.com/apotocki/openssl-iosx/tree/3.5.0)

Supported OpenSSL 3.4.x upstream versions: [3.4.8](https://github.com/apotocki/openssl-iosx/tree/3.4.8), [3.4.7](https://github.com/apotocki/openssl-iosx/tree/3.4.7), [3.4.6](https://github.com/apotocki/openssl-iosx/tree/3.4.6), [3.4.5](https://github.com/apotocki/openssl-iosx/tree/3.4.5), [3.4.4](https://github.com/apotocki/openssl-iosx/tree/3.4.4), [3.4.3](https://github.com/apotocki/openssl-iosx/tree/3.4.3), [3.4.2](https://github.com/apotocki/openssl-iosx/tree/3.4.2), [3.4.1](https://github.com/apotocki/openssl-iosx/tree/3.4.1), [3.4.0](https://github.com/apotocki/openssl-iosx/tree/3.4.0)

Supported OpenSSL 3.3.x upstream versions: [3.3.7](https://github.com/apotocki/openssl-iosx/tree/3.3.7), [3.3.6](https://github.com/apotocki/openssl-iosx/tree/3.3.6), [3.3.5](https://github.com/apotocki/openssl-iosx/tree/3.3.5), [3.3.4](https://github.com/apotocki/openssl-iosx/tree/3.3.4), [3.3.3](https://github.com/apotocki/openssl-iosx/tree/3.3.3), [3.3.2](https://github.com/apotocki/openssl-iosx/tree/3.3.2), [3.3.1](https://github.com/apotocki/openssl-iosx/tree/3.3.1), [3.3.0](https://github.com/apotocki/openssl-iosx/tree/3.3.0)

Supported OpenSSL 3.2.x upstream versions: [3.2.6](https://github.com/apotocki/openssl-iosx/tree/3.2.6), [3.2.5](https://github.com/apotocki/openssl-iosx/tree/3.2.5), [3.2.4](https://github.com/apotocki/openssl-iosx/tree/3.2.4), [3.2.3](https://github.com/apotocki/openssl-iosx/tree/3.2.3), [3.2.2](https://github.com/apotocki/openssl-iosx/tree/3.2.2), [3.2.1](https://github.com/apotocki/openssl-iosx/tree/3.2.1), [3.2.0](https://github.com/apotocki/openssl-iosx/tree/3.2.0)

Supported OpenSSL 3.1.x upstream versions: [3.1.8](https://github.com/apotocki/openssl-iosx/tree/3.1.8), [3.1.7](https://github.com/apotocki/openssl-iosx/tree/3.1.7), [3.1.6](https://github.com/apotocki/openssl-iosx/tree/3.1.6), [3.1.5](https://github.com/apotocki/openssl-iosx/tree/3.1.5), [3.1.4](https://github.com/apotocki/openssl-iosx/tree/3.1.4), [3.1.3](https://github.com/apotocki/openssl-iosx/tree/3.1.3), [3.1.2](https://github.com/apotocki/openssl-iosx/tree/3.1.2), [3.1.1](https://github.com/apotocki/openssl-iosx/tree/3.1.1), [3.1.0](https://github.com/apotocki/openssl-iosx/tree/3.1.0)

Supported OpenSSL 3.0.x upstream versions: [3.0.22](https://github.com/apotocki/openssl-iosx/tree/3.0.22), [3.0.21](https://github.com/apotocki/openssl-iosx/tree/3.0.21), [3.0.20](https://github.com/apotocki/openssl-iosx/tree/3.0.20), [3.0.19](https://github.com/apotocki/openssl-iosx/tree/3.0.19), [3.0.18](https://github.com/apotocki/openssl-iosx/tree/3.0.18), [3.0.17](https://github.com/apotocki/openssl-iosx/tree/3.0.17), [3.0.16](https://github.com/apotocki/openssl-iosx/tree/3.0.16), [3.0.15](https://github.com/apotocki/openssl-iosx/tree/3.0.15), [3.0.14](https://github.com/apotocki/openssl-iosx/tree/3.0.14), [3.0.13](https://github.com/apotocki/openssl-iosx/tree/3.0.13), [3.0.12](https://github.com/apotocki/openssl-iosx/tree/3.0.12), [3.0.11](https://github.com/apotocki/openssl-iosx/tree/3.0.11), [3.0.10](https://github.com/apotocki/openssl-iosx/tree/3.0.10), [3.0.9](https://github.com/apotocki/openssl-iosx/tree/3.0.9), [3.0.8](https://github.com/apotocki/openssl-iosx/tree/3.0.8), [3.0.7](https://github.com/apotocki/openssl-iosx/tree/3.0.7)

Supported OpenSSL 1.1.1 letter releases: [1.1.1w](https://github.com/apotocki/openssl-iosx/tree/1.1.1w), [1.1.1v](https://github.com/apotocki/openssl-iosx/tree/1.1.1v), [1.1.1u](https://github.com/apotocki/openssl-iosx/tree/1.1.1u), [1.1.1t](https://github.com/apotocki/openssl-iosx/tree/1.1.1t), [1.1.1s](https://github.com/apotocki/openssl-iosx/tree/1.1.1s), [1.1.1q](https://github.com/apotocki/openssl-iosx/tree/1.1.1q), [1.1.1p](https://github.com/apotocki/openssl-iosx/tree/1.1.1p), [1.1.1o](https://github.com/apotocki/openssl-iosx/tree/1.1.1o), [1.1.1n](https://github.com/apotocki/openssl-iosx/tree/1.1.1n), [1.1.1m](https://github.com/apotocki/openssl-iosx/tree/1.1.1m), [1.1.1l](https://github.com/apotocki/openssl-iosx/tree/1.1.1l), [1.1.1k](https://github.com/apotocki/openssl-iosx/tree/1.1.1k), [1.1.1j](https://github.com/apotocki/openssl-iosx/tree/1.1.1j), [1.1.1i](https://github.com/apotocki/openssl-iosx/tree/1.1.1i)


Use the appropriate **Git tag or branch** to select the desired OpenSSL version.

### Versioning Policy

Branches correspond to official OpenSSL versions.
Tags and GitHub Releases use the format `<openssl_version>.<package_patch>` (e.g. `3.0.19.0`), where `package_patch` is this repository’s packaging/build revision for that upstream OpenSSL version.
There is no independent semantic versioning beyond this packaging revision.

This design is intentional and aims to provide:

* Transparency
* Predictable dependency management
* Easier security auditing and compliance

---

## Source of OpenSSL

The actual OpenSSL source code is fetched from the official upstream repository:

[https://github.com/openssl/openssl](https://github.com/openssl/openssl)

using the corresponding upstream tag (for example `OpenSSL_1_1_1w` or `openssl-3.2.1`).

---

## Using otok (recommended)

[otok](https://otok-dev.github.io/) builds OpenSSL from source on your machine, with your Xcode, for the platforms and deployment versions of your app, and gives the result to Xcode as a local Swift package of XCFrameworks. Install it (`brew install otok-dev/tap/otok`) and put an `otok.toml` next to your Xcode project:

```toml
[otok]
format = 1

[apple]
platforms = ["ios", "iossim", "macosx"]
deployment = { ios = "16.0", macos = "13.0" }

[deps.openssl]
recipe = "apotocki/openssl"
version = "~> 4.1"
```

```bash
otok install
```

Then add the `Otok` directory to your app in Xcode (**File → Add Package Dependencies… → Add Local…**) and add the product `OpenSSL` (Clang module `COpenSSL`) to your target.

- The index has OpenSSL 3.5, 3.6, 4.0 and 4.1. A constraint keeps you on one series: `~> 3.5.0` means `>= 3.5.0, < 3.6` (while `~> 3.5` would take 3.6). `otok update openssl` moves to the newest version the constraint allows.
- `options = { no-deprecated = true }` configures OpenSSL with `no-deprecated` and defines `OPENSSL_NO_DEPRECATED` for your code.
- The privacy manifest of OpenSSL comes with the product.
- `platforms` takes `ios`, `iossim`, `macosx`, `catalyst`, `tvos`, `tvossim`, `watchos`, `watchossim`, `xros`, `xrossim`; `deployment` gives the minimum OS versions (`ios`, `macos`, `catalyst`, `tvos`, `watchos`, `visionos`) and is required for every platform built.
- `otok.lock` pins the versions, the recipes and the sources by their hashes: commit it with `otok.toml`. `Otok/` is generated: add it to `.gitignore`.
- The same recipe builds OpenSSL for Android, Windows and Linux too. Its versions and options are in the [catalog](https://otok-dev.github.io/index/recipes/apotocki/openssl/) (or `otok info apotocki/openssl`); moving from the pod is described in [Coming from CocoaPods](https://otok-dev.github.io/start/from-cocoapods/).

---

## Prerequisites

1. **Install Xcode**
   Xcode is required because `xcodebuild` is used to create XCFrameworks.

2. **Verify Xcode Developer Directory**
   The `xcode-select -p` command must point to the Xcode developer directory (for example `/Applications/Xcode.app/Contents/Developer`).
   If it points to the Command Line Tools directory, reset it using one of the following commands:
  
   ```bash
   sudo xcode-select --reset
   ```
   or

   ```bash
   sudo xcode-select -s /Applications/Xcode.app/Contents/Developer
   ```

3. **Install Required SDKs**
   To build for tvOS, watchOS, visionOS, and their simulators, make sure the corresponding SDKs are installed in:

   ```
   /Applications/Xcode.app/Contents/Developer/Platforms
   ```

---

## Build Manually

```bash
# clone the repository
git clone https://github.com/apotocki/openssl-iosx

# build libraries
cd openssl-iosx
scripts/build.sh

# build artifacts will be located in the `frameworks` directory
```    

---

## Selecting Platforms and Architectures

Running `build.sh` without arguments builds XCFrameworks for iOS, macOS, and Catalyst. If the corresponding SDKs are installed, it also builds for watchOS, tvOS, visionOS, and all available simulators.

The simulator architecture (arm64 or x86_64) is selected automatically based on the host system.

To build a specific set of platforms and architectures, use the `-p` option. For example:

```bash
scripts/build.sh -p=ios,iossim-x86_64
# builds XCFrameworks only for iOS devices and iOS Simulator (x86_64)
```

Supported values for the `-p` option:

```text
macosx,macosx-arm64,macosx-x86_64,macosx-both,
ios,iossim,iossim-arm64,iossim-x86_64,iossim-both,
catalyst,catalyst-arm64,catalyst-x86_64,catalyst-both,
xros,xrossim,xrossim-arm64,xrossim-x86_64,xrossim-both,
tvos,tvossim,tvossim-arm64,tvossim-x86_64,tvossim-both,
watchos,watchossim,watchossim-arm64,watchossim-x86_64,watchossim-both
```

The `-both` suffix builds XCFrameworks for both `arm64` and `x86_64` architectures. Platform names without an architecture suffix (for example `macosx`, `iossim`) build only for the current host architecture.

---

## Rebuild Option

To force a clean rebuild without reusing artifacts from previous builds, use the `--rebuild` option:

```bash
scripts/build.sh -p=ios,iossim-x86_64 --rebuild
```

---

## Build Using CocoaPods

This project provides a podspec for integrating precompiled OpenSSL binaries via CocoaPods.

Add the following to your `Podfile`:

```ruby
use_frameworks!
pod 'openssl-iosx', '~> 4.1.1', :source => 'https://github.com/apotocki/cocoapods-specs.git'
# or pin to a specific tag
# tags are formatted as <openssl_version>.<package_patch>, e.g. 4.1.1.0
# pod 'openssl-iosx', :git => 'https://github.com/apotocki/openssl-iosx', :tag => '4.1.1.0'
```    

New versions are published to the [apotocki/cocoapods-specs](https://github.com/apotocki/cocoapods-specs) spec repo, because CocoaPods Trunk becomes read-only on December 2, 2026; `:source` makes CocoaPods take the pod from there.

Then install the dependency:

```bash
pod install --verbose
```    

---

## CI and Releases

All binaries are built automatically using **GitHub Actions** and published via **GitHub Releases**.

This repository maintains multiple long-lived branches corresponding to different OpenSSL release lines. Each branch has its own build workflows and release history.

For this reason, global build status badges are intentionally not displayed.

The existence of a GitHub Release for a tag implies a successful CI build for that OpenSSL version.

---

### Security Notice

Precompiled binaries published in GitHub Releases are provided for convenience and to demonstrate the expected output of the build scripts.

For security-sensitive or production use, it is **strongly recommended** to build OpenSSL locally from source using the provided scripts and to verify the resulting binaries yourself.

---

## Contributions

Build outputs in this repository are generated from internal templates.

As a result:

* Pull requests that directly modify generated artifacts cannot be accepted
* Issues should be used to report build problems, platform-specific issues, or to discuss potential changes

When reporting an issue, please include:

* OpenSSL version
* Target platform(s)
* Build command and environment details

---

## Support

Support is provided via **GitHub Issues** only.

This project focuses on build correctness and platform support. Questions about OpenSSL APIs or usage should be directed to the official OpenSSL documentation.

---

## License

This repository contains build scripts for OpenSSL.

Precompiled artifacts published via GitHub Releases are provided for convenience and are subject to the upstream OpenSSL license terms for the corresponding version (for example, OpenSSL 3.x is licensed under the Apache License 2.0).

When using or redistributing OpenSSL source code or binaries, ensure compliance with the upstream OpenSSL licensing requirements for the specific version.

---

## As an advertisement…

Please check out my applications:

<table align="center" border="0" cellspacing="0" cellpadding="0">
  <tr>
    <td>
      <a href="https://apps.apple.com/us/app/potohex/id1620963302">
        <img src="https://is4-ssl.mzstatic.com/image/thumb/Purple112/v4/78/d6/f8/78d6f802-78f6-267a-8018-751111f52c10/AppIcon-0-1x_U007emarketing-0-10-0-85-220.png/460x0w.webp" width="70" />
      </a>
    </td>
    <td>
      <a href="https://apps.apple.com/us/app/potohex/id1620963302">PotoHEX</a><br />
      HEX File Viewer &amp; Editor<br />
      iOS &middot; App Store
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://play.google.com/store/apps/details?id=com.potohex">
        <img src="https://play-lh.googleusercontent.com/we6L4zSvYH6K8K19sN7A1aS2Mlkp2kxWN-QSna0vHJEioxFB-dfMGUBUG2m6Bg-VqLaX50_PcgdyJd45A4z8ew=s140" width="70" />
      </a>
    </td>
    <td>
      <a href="https://play.google.com/store/apps/details?id=com.potohex">Otok Hex</a><br />
      HEX File Viewer<br />
      Android &middot; Google Play
    </td>
  </tr>
</table>

PotoHEX is designed for viewing and editing files at the byte or character level, calculating hashes, encoding/decoding data, and compressing/decompressing selected byte ranges.

Otok Hex lets you inspect any file's bytes in hex and text on Android, with Wi-Fi access to the files from your PC.

If you find this project useful, you can support my open-source work by trying [PotoHEX](https://apps.apple.com/us/app/potohex/id1620963302) on the App Store or [Otok Hex](https://play.google.com/store/apps/details?id=com.potohex) on Google Play.

---

Feedback is welcome!
