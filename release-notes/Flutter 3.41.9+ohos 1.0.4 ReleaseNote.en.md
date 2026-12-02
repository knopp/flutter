# Flutter 3.41.9+ohos-1.0.4 Release Notes

> **Version Status**: release<br/>
> **Release Date**: 2026-11-13<br/>
> **Flutter Upstream Baseline**: [![Flutter Version](https://img-transfer.gitcode.com?p=https%3A%2F%2Fimg.shields.io%2Fbadge%2FFlutter-3.41.9-blue.svg%3Flogo%3Dflutter&projectId=CPF-Flutter&pageUrl=https%3A%2F%2Fgitcode.com%2FCPF-Flutter)](https://github.com/flutter/flutter/commit/00b0c91f06209d9e4a41f71b7a512d6eb3b9c694)

---

## Version Overview

This version is the Flutter OpenHarmony platform 1.0.4 Release, based on Flutter 3.41.9. This version uses the `+ohos` build metadata format, with precedence equivalent to the upstream stable release. Building on 1.0.4-beta, it fixes multiple defects and continues to improve OpenHarmony platform-side capabilities: it adds --trace-systrace performance tracing forwarding, a ccache engine build option, and the ability to upgrade to the latest OHOS stable release tag, and fixes issues such as mouse clicks not working in multi-PlatformView scenarios, rendering recovery after window surface teardown and recreation, preferred locales and system region settings, and Impeller wide-gamut texture color space conversion.

## Version Compatibility

| Item | Version | Notes |
| --- | --- | --- |
| Flutter SDK | [3.41.9+ohos-1.0.4](https://gitcode.com/CPF-Flutter/flutter_flutter/tree/3.41.9+ohos-1.0.4) | The version number uses the `+ohos` build metadata format |
| DevEco Studio | DevEco Studio 26.0.0 Release | Development tool (IDE), [Download](https://developer.huawei.com/consumer/en/download/deveco-studio) |
| Command Line Tools | Command Line Tools 26.0.0 Release | Development toolset, [Download](https://developer.huawei.com/consumer/en/download/command-line-tools-for-hmos) |
| Minimum Engine Build SDK | 26.0.0 | Set the `DEVECO_SDK_HOME` environment variable to point to the SDK path |
| Minimum App Compile SDK | 26.0.0 | Configure in [build-profile.json5](https://developer.huawei.com/consumer/en/doc/doccenter-deveco-studio/ide-hvigor-build-profile-app#section45865492619): "compileSdkVersion": "26.0.0" |
| Minimum App Runtime SDK | 5.0.5(17) | Configure in [build-profile.json5](https://developer.huawei.com/consumer/en/doc/doccenter-deveco-studio/ide-hvigor-build-profile-app#section45865492619): "compatibleSdkVersion": "5.0.5(17)" |

## Major Changes

### Added

- feat(Ohos): forward --trace-systrace to ohos device
- feat: add --use-ccache option to ohos.py to enable ccache engine builds
- feat(Upgrade): support upgrading to the latest OHOS stable release tag

### Fixed

- Fix mouse click not working on non-topmost platform views in multi-platformview scenarios
- fix(Embedding): reply exactly once on system channel method calls
- [3.41]fix(Impeller): convert texture color space for wide-gamut rendering
- fix(Napi): check napi create failures before invoking JS
- fix(OhosDevices): only parse valid hdc target lines as devices
- fix(OhosValidator): implement validateImpl only and keep base timing wrapper
- fix(Embedding): catch promise rejections, annotate @throws and fix null delegate crash
- fix: send preferred locales to Flutter; fix: attach system region to preferred locales that lack one; fix: drop empty preferred-locale fallback; fix: skip sending empty preferred locale list to Flutter
- fix(ohos): invalidate pending GPU reclaim restores when surface is destroyed; fix(ohos): restore rendering after surface teardown and recreation
- fix(Embedding): apply system font weight scale on cold start
- fix: honor embedded GIF loop count on OHOS
- fix: Adapt the DevEco signature configuration to the new version
- fix(Widgets): expose dismissible ModalBarrier semantics on OHOS
- Fix PlatformView touch/mouse/axis coordinate space errors and left-click offset on windowed HarmonyOS PC
- fix: SystemMouseCursors on OHOS
- fix: add missing space after --unuse-bisheng and stop swallowing gn failures
- fix(FlutterView): use window effective density for viewport dpr updates
- fix(Upgrade): prefer the +ohos tag naming over the legacy -ohos one
- fix cursor selection range issue
- fix(PlatformView): move affine transform to a separate channel message
- fix(ohos): map custom hvigor build modes to standard flutter modes
- fix: decode negative BigInt in standard message codecs

## Changelog

- [CHANGELOG_OHOS.md](../CHANGELOG_OHOS.md#version20261113)

## Enabling Documentation

- [Documentation](https://gitcode.com/CPF-Flutter/flutter_samples/blob/master/docs/ohos/README.en.md)
