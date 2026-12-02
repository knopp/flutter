# Changelog

<a id="version20261113"></a>

## 3.41.9+ohos-1.0.4 - `2026-11-13`

### Added

- feat(Ohos): forward --trace-systrace to ohos device [!2345](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/2345)
- feat: add --use-ccache option to ohos.py to enable ccache engine builds [!2228](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/2228)
- feat(Upgrade): support upgrading to the latest OHOS stable release tag [!2049](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/2049)

### Fixed

- Fix mouse click not working on non-topmost platform views in multi-platformview scenarios [!2389](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/2389)
- fix(Embedding): reply exactly once on system channel method calls [!2332](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/2332)
- [3.41]fix(Impeller): convert texture color space for wide-gamut rendering [!2304](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/2304)
- fix(Napi): check napi create failures before invoking JS [!2328](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/2328)
- fix(OhosDevices): only parse valid hdc target lines as devices [!2360](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/2360)
- fix(OhosValidator): implement validateImpl only and keep base timing wrapper [!2363](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/2363)
- fix(Embedding): catch promise rejections, annotate @throws and fix null delegate crash [!2348](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/2348)
- fix: send preferred locales to Flutter; fix: attach system region to preferred locales that lack one; fix: drop empty preferred-locale fallback; fix: skip sending empty preferred locale list to Flutter [!2110](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/2110)
- fix(ohos): invalidate pending GPU reclaim restores when surface is destroyed; fix(ohos): restore rendering after surface teardown and recreation [!2270](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/2270)
- fix(Embedding): apply system font weight scale on cold start [!2264](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/2264)
- fix: honor embedded GIF loop count on OHOS [!2246](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/2246)
- fix: Adapt the DevEco signature configuration to the new version [!2213](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/2213)
- fix(Widgets): expose dismissible ModalBarrier semantics on OHOS [!2230](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/2230)
- Fix PlatformView touch/mouse/axis coordinate space errors and left-click offset on windowed HarmonyOS PC [!2179](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/2179)
- fix: SystemMouseCursors on OHOS [!2081](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/2081)
- fix: add missing space after --unuse-bisheng and stop swallowing gn failures [!2210](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/2210)
- fix(FlutterView): use window effective density for viewport dpr updates [!2194](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/2194)
- fix(Upgrade): prefer the +ohos tag naming over the legacy -ohos one [!2188](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/2188)
- fix cursor selection range issue [!2150](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/2150)
- fix(PlatformView): move affine transform to a separate channel message [!2125](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/2125)
- fix(ohos): map custom hvigor build modes to standard flutter modes [!2005](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/2005)
- fix: decode negative BigInt in standard message codecs [!2083](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/2083)

<a id="version20261024"></a>

## 3.41.9+ohos-1.0.4-beta - `2026-10-24`

### Added

- feat: add --use-ccache option to ohos.py to enable ccache engine builds [!2228](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/2228)
- feat(Upgrade): support upgrading to the latest OHOS stable release tag [!2049](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/2049)

### Fixed

- fix(Embedding): apply system font weight scale on cold start [!2264](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/2264)
- fix: honor embedded GIF loop count on OHOS [!2246](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/2246)
- fix: Adapt the DevEco signature configuration to the new version [!2213](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/2213)
- fix(Widgets): expose dismissible ModalBarrier semantics on OHOS [!2230](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/2230)
- Fix PlatformView touch/mouse/axis coordinate space errors and left-click offset on windowed HarmonyOS PC [!2179](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/2179)
- fix: SystemMouseCursors on OHOS [!2081](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/2081)
- fix: add missing space after --unuse-bisheng and stop swallowing gn failures [!2210](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/2210)
- fix(FlutterView): use window effective density for viewport dpr updates [!2194](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/2194)
- fix(Upgrade): prefer the +ohos tag naming over the legacy -ohos one [!2188](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/2188)
- fix cursor selection range issue [!2150](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/2150)
- fix(PlatformView): move affine transform to a separate channel message [!2125](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/2125)
- fix(ohos): map custom hvigor build modes to standard flutter modes [!2005](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/2005)
- fix: decode negative BigInt in standard message codecs [!2083](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/2083)

<a id="version20260924"></a>

## 3.41.9+ohos-1.0.2 - `2026-09-24`

### Added

- feat(flex_overflow): dynamic DPI overflow strategy with testing API and unit tests; Solve the problem of abnormal coordinate distribution for platformview click events under dynamic dpi [!2061](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/2061)
- feat: parseOhosVersion supports +ohos build metadata tag format [!1818](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/1818)
- feat(ohos): 完善 GPU 资源回收全流程日志埋点 [!1853](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/1853)
- add:白屏渲染相关dfx日志 [!1761](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/1761)

### Changed

- 【3.41】change(Template): 更新oh flutter图标 [!2071](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/2071)
- 【3.41】change(Template): OHOS模板targetSdkVersion升级至26.0.0并统一compatibleSdkVersion至5.0.5(17) [!2028](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/2028)
- LTPO feature is enabled by default [!1607](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/1607)

### Fixed

- 【3.41】修复StandardMessageCodec.writeValueInternal 绕过子类覆写导致序列化失败 [!2099](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/2099)
- fix:Fix the total frame count issue during sliding frame drops [!2079](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/2079)
- 【3.41】修复channel传递递归数据导致jscrash [!2012](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/2012)
- fix(ohos): restore plugin state after ability recreation [!2044](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/2044)
- fix: Remove shared rendering data from TextFrame [!2041](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/2041)
- fix: physicalTouchSlop missing dpr conversion, touchSlop dropped to 1.4 [!2021](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/2021)
- 【3.41】fix(Texture): implement SurfaceTextureEntry.release() via unregisterTexture [!1999](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/1999)
- fix(Channel): send fallback error envelope when result decode fails; fix(Channel): deliver error envelope when dart handler throws [!1970](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/1970)
- fix: unregister preview callbacks [!1985](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/1985)
- fix(safearea): correct safe area padding for edgeToEdge and freeform window exit [!1967](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/1967)
- postInputEventWithStrategy支持失败回落postInputEvent [!1933](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/1933)
- update: 更新文件 FlutterPage.ets 取消flutterView断言，避免crash [!1960](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/1960)
- fix(input): 修复多引擎场景FlutterView#onWindowCreated未调用,导致输入法弹起时keyboardHeightChangeCallback不执行的问题 [!1942](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/1942)
- fix: pass --route parameter to hdc aa start via --ps route Want parameter [!1898](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/1898)
- fix(memory_leak):Fix some memory leakage issues related to HarmonyOS adaptation [!1856](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/1856)
- fix(Accessibility): expose OHOS semantics to UiTest [!1769](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/1769)
- fix: Refactor input method pre-input display [!1809](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/1809)
- fix(DEPS_ohos): update skia_revision for font alias and weight fixes [!1801](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/1801)
- Fix incorrect deadline time in DartVM [!1795](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/1795)
- fix(ohos): bundle NativeAssetsManifest.json into flutter_assets to align with android [!1956](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/1956)
- Fixed: flutter drive execution failure [!1679](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/1679)

<a id="version20260808"></a>

## 3.41.9-ohos-1.0.1 - `2026-08-17`

### Added

- 支持密码保险箱功能 [!1427](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/1427) [!1616](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/1616)
- [OHOS] Add async APIs for FlutterEngine spawn/destroy to prevent ANR, fix use-after-free during async shell holder destroy and multi-thread napi_reference_unref crash in nativeDestroyAsync [!1646](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/1646)
- feature: flutter page pause when invisible [!1564](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/1564)
- 分栏功能中，弹窗蒙层创建时，保存此时的焦点位置，此弹窗消失时，恢复焦点到保存的位置 [!1623](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/1623)
- Add DMA zero-copy image decode path [!1301](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/1301)
- flutter项目Web页面，支持鼠标拖拽调整尺寸 [!1300](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/1300)

### Fixed

- 同步三方库代码，解决字体内存泄漏问题 [!1719](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/1719)
- fix: DT CPP [!1695](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/1695)
- 手势取消清除遗留finger [!1717](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/1717)
- fix: update comment to match pre-edit CJK merge logic [!1693](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/1693)
- Fix the template syntax error problem [!1373](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/1373)
- 修改分栏功能获取应用图标的方式，从硬编码图片名改为通过资源id获取，避免在自定义图标文件名时失败的问题 [!1677](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/1677)
- 调整isActive的判断时机,修复前后台切换ets中的状态更新不及时的问题 [!1686](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/1686)
- 提高分栏功能中，弹窗消失时，主动恢复焦点的逻辑健壮性，解决当弹窗前焦点未聚焦到页面某个组件时，恢复行为异常导致卡死的问题 [!1637](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/1637)
- Fixed the issue with input status when switching input methods; [OHOS] Fix physical PlatformView text-input handoff [!1580](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/1580)
- Fix the issue where entering Chinese first and then English causes the English to be duplicate [!1555](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/1555)
- Fixed the issue where typing English first and then Chinese would get overwritten; fix: shorter candidate would cause preview text issue [!1542](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/1542)
- Fixed the issue where deleting numbers to the left would remove two at a time [!1531](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/1531)
- 修复折叠机下避让区域计算错误问题 [!1529](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/1529)
- fix adding the webview to the rotating component makes it unclickable and unscrollable [!1464](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/1464)
- fix(Impeller): add missing kB10G10R10A2UNorm Metal pixel format mapping [!1640](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/1640)
- 同步三方库代码，解决鸿蒙化flutter框架编译执行其他平台产物crash的问题 [!1653](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/1653)
- [OHOS] Fix PixelMap ReadPixels temp buffer cleanup; [OHOS] Restore PixelMap ReadPixels tight-row semantics [!1392](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/1392)

### Performance

- Enable static snapshot linking for OHOS debug mode [!1364](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/1364)
- ohos开启指针压缩 [!1342](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/1342)
- 发送低内存警告，触发图像缓存清理 [!1321](https://gitcode.com/CPF-Flutter/flutter_flutter/merge_requests/1321)

## 3.41.9-ohos-0.0.3-beta

- 分栏功能中，当栈顶是弹窗时，不要拦截pop函数,([08b3b8efd85](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/08b3b8efd85ea8dd17a0e244cf3725734e16d43d))
- 修改FlutterView.ets中鸿蒙原生事件调用逻辑,增加isActive状态判断,([fb748a2a8c4](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/fb748a2a8c4c44b2051c6791417adcf8f3e8ebcc))
- Fix OHOS platform view active touch cancellation,([c050c953139](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/c050c9531397c7268026b785a3450505d3ddb8dc))
- Fix the issue where Shift + left arrow can only select one character,([72446b12163](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/72446b121633a0151c3da504abf8ee2a52b5a800))
- 手机端支持密码保险箱功能,([73c59996a96](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/73c59996a96e6636ad8ef8e04d9e2a31f1825b6d))
- Frame Buffer PTS Optimization for Delayed Frame Presentation,([0aa9711567f](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/0aa9711567f2b0887719ec6e64b3e3abdea86634))
- fix NavigationChannel crash,([46f7cca867c](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/46f7cca867c32c465d958df99529e6d83c311d91))
- 切换分栏实现方案，支持router路由方式下的分栏,([1a5c594c47f](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/1a5c594c47f0aef6ac0d5f47cf5fd807180fb05c))
- fix White screen issue when restoring after minimizing the window,([1806476a234](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/1806476a2342aa2a75000271e334ec8f1a73854f))
- [OHOS] Fix PixelMap ReadPixels temp buffer cleanup,([6f79361bf7b](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/6f79361bf7b63f17a1367e6ca382c28fb07267a8))
- [OHOS] Restore PixelMap ReadPixels tight-row semantics,([258b31dd274](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/258b31dd274fc3b5a6aa5ccd86d98f9e0c00f755))
- fix：修复性能雷达滑动丢帧上报字段值问题,([97bfa3bae03](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/97bfa3bae0397495ea0d217c1d8eeff6cedccd6d))
- Enable static snapshot linking for OHOS debug mode,([a860a2181a4](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/a860a2181a44b244d269d4e88592fc568b45532c))
- Fix plugin_ffi dynamic library loading on Windows,([ed4b0f66511](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/ed4b0f6651165811aa761e0a819761d683cb7584))
- ohos开启指针压缩,([63b3e6fe8e7](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/63b3e6fe8e7c98ef9f80ab40c23fbdb78d3229cf))
- Fixed the issue of small mouse scroll step value,([80018378e79](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/80018378e79fcc46737f4d721a2cd966535ff7da))
- Fix the issue of DPI repeatedly redirecting to the same page,([d43a57de79c](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/d43a57de79c8d2f88682679c49c7766a60d1fc63))
- 开启指针压缩,([4baeee63282](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/4baeee63282f533f562b9284871c9ac820d6d0cf))
- 修复一定深度的主页调用popuntil问题+模态弹窗无法关闭问题,([77d56c554e5](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/77d56c554e585359214d113fa086b637b21e8c9f))
- 发送低内存警告，触发图像缓存清理,([3d7b357cda2](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/3d7b357cda2a15e9ed2bd202a51fa29c789b4367))
- [OHOS] Add DMA zero-copy image decode path with P3 support,([32068e849e1](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/32068e849e1adf67cd231c685e238874af6e9752))
- [OHOS] Add DMA zero-copy image decode path,([7466670b8ab](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/7466670b8ab4e4e1f42b2275dd0d7540c8a5f9a3))
- flutter项目Web页面，支持鼠标拖拽调整尺寸,([0d746395676](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/0d746395676b92afed806e2bf2f333626df62442))
- Fix OHOS native asset hook OS compatibility,([77dd6dcadcb](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/77dd6dcadcb7a3515e82e58287d03f232e4210dd))
- fix:Fix safe area avoidance in tri-fold freeform multi-window mode,([72ff6a505cd](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/72ff6a505cd1ef8cf539d19bab3c875b78e57cdc))
- 修复弹窗问题+优化读取配置文件,([7d307faba89](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/7d307faba89ab70d97a05d8be18f29d95a9e4551))
- fix TextField accessibility read content,([2836cd1f6ee](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/2836cd1f6ee0dc04f89bfce787fc6e1d0a70ccee))
- 解决重复builder问题+解决键盘无法重新聚焦问题 +强制pop不能返回+observe多个监听问题,([038492f42d8](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/038492f42d8828bd756d34d9770517e98108455f))
- 修复分栏模式下开启无障碍阅读左分栏无法响应的问题,([a7cd607654e](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/a7cd607654e001e144380509ad2dcae44a23082a))
- Fix the issue of DPI conflicting with Dart's adaptive behavior,([881c3cbf203](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/881c3cbf203ef937f20a5c7a2e983a1260da8dc8))
- fix Double click the control for the first time and jump to the green box position,([30ae1f152de](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/30ae1f152de1e584bb25312d786ec85aa4ce1d9c))
- add lookupCallbackInformationBigInt,([baef7eb21c2](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/baef7eb21c2d901ba04826c8f71366e797cbb2ba))
- 当配置文件配置项值为空字符串时，要识别为无效值,([a6872f88083](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/a6872f8808371b599a92bd1d7dbb0e788d60fdf4))
- fix status bar icons turn gray when statusBarIconBrightness not set,([244b61c3d7e](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/244b61c3d7e28ffc3e9a24ff5a924ca96bbff56b))
- Modify the srgb rendering to p3 issue, modify the cpu computing issue, and modify the shadow rendering granularity issue,([6912ef42144](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/6912ef421445f62439e51e207faa2925d9825fc4))
- 防止 SplitViewContainer 在 build 期间调用 setState,避免异常警告,([fb507c89133](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/fb507c89133ac3acddb9640a3cca031e8e05959a))
- 分栏起始页显示图标,([2a440fb2ddb](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/2a440fb2ddbec3236c2e84aa97a153da8b5be6b1))
- 添加对配置项supportLandscapeFullscreen的处理，当配置为true时，如果应用强制设置应用横屏，此时所有页面都不会开启分栏,([e5f71c81399](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/e5f71c81399ac25132291768e96cd9b80a4dd81b))
- 解决预加载场景渲染异常问题,([4d21a81c8ee](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/4d21a81c8ee6ff866296e933683135f7032010d4))
- 添加对配置项enableReducedContainerSize的处理，当设置为true时，MediaQueryData.size宽度值改为一半,([44e9fc1d0f9](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/44e9fc1d0f9c624b25dc46836f884fcd20c3c342))
- fix green border not update,([682b989a635](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/682b989a63526f87d0b41ccb6fc4d3200a807606))
- 修复鼠标左右键按键异常,([9be32bd27d1](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/9be32bd27d1bff96fd45d74a12283f8ae377e2dc))
- Fixed the error message for wide color gamut merging,([e92ed397c6a](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/e92ed397c6aba3e7a52d233aeeec9e3bd820eb59))
- add frist colorspace,([51b8d0a304c](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/51b8d0a304c9a285d18a94f88efcabfd7d4001a7))
- feat: Add Dart heap memory monitoring and reporting.,([a0aa6224eea](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/a0aa6224eea220e53033a8cfdc359e577af291b1))
- 添加分栏功能,([d805c05bfa4](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/d805c05bfa43f8369a7acbc628cb68dfd41dd3fe))
- Support llvm18,([fafcba55f1d](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/fafcba55f1d99f642ed177a504cf6036ee264818))
- Add --profile-startup switch for ohos,([8f25b8e9707](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/8f25b8e9707248804468ca7d35b7c52554a0fc0f))
- 修复OHOS侧SetSemanticsTreeEnabled未生效问题,([2118f990b4f](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/2118f990b4f186e87acb64b1acdb42243ec68bdb))
- 修复setApplicationLocale原生侧接收失败,([01d6713d15f](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/01d6713d15f55a7bdee82e375add0d67a44aab93))
- [CP-stable]Check for overflow when computing the pixel buffer size for an animated PNG frame (#185621),([42d3d75a56e](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/42d3d75a56efe1a2e9902f52dc8006099c45d937))
- [OHOS] Avoid throwing from detached PlatformView render,([bbabff3c352](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/bbabff3c352d82ac989fe284d4d159cf41e8d6f3))
- 取消UI线程检测卡死,([98b22b3dafa](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/98b22b3dafaafe3b7bfcc8b8f0cc0c18075a1d70))
- Fix OHOS plugin registration error,([66123910e1b](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/66123910e1b11ea26e4f60d74ded0fb375a90d36))
- [CP-stable]Only use LLDB breakpoint in debug mode (#185348),([c5b90e11753](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/c5b90e1175360de5b3835ee69ae839eddff4b533))
- 解决windowstage可能已经销毁的崩溃,([d531b5808c4](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/d531b5808c427999796d9ccb925070c6b323517d))
- [OHOS] Fix PlatformView detach lifecycle,([b9c5187c149](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/b9c5187c1495dfa13b138a8d5251162912f83edf))
- Fixed the issue where EventChannel.endOfStream() method did not trigger the onDone event in Dart,([920a1ae8f11](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/920a1ae8f1109900679794376ca0eeb79f8214b5))
- Fix OHOS plugin registration error,([ec32c187bb5](https://gitcode.com/CPF-Flutter/flutter_flutter/commit/ec32c187bb5ca5737422ddb11fb700c617ca82a4))

## 3.41.9-ohos-0.0.1
- 修复旋转黑屏问题,([b2778ff9a6](https://gitcode.com/openharmony-tpc/flutter_flutter/commit/b2778ff9a6db2378f34ef8888ac50a63f7d303a0?ref=oh-3.41.9-dev))
- 修复插件注册失败问题,([ec32c187bb](https://gitcode.com/openharmony-tpc/flutter_flutter/commit/ec32c187bb5ca5737422ddb11fb700c617ca82a4?ref=oh-3.41.9-dev))
- 修复点击状态栏滚动组件回滚失效问题,([d7f649f76d](https://gitcode.com/openharmony-tpc/flutter_flutter/commit/d7f649f76d723972b35c1d36262df333294e472d?ref=oh-3.41.9-dev))
- 修复setApplicationLocale原生侧接收失败问题,([01d6713d15](https://gitcode.com/openharmony-tpc/flutter_flutter/commit/01d6713d15f55a7bdee82e375add0d67a44aab93?ref=oh-3.41.9-dev))
- 修复OHOS侧SetSemanticsTreeEnabled未生效问题,([2118f990b4](https://gitcode.com/openharmony-tpc/flutter_flutter/commit/2118f990b4f186e87acb64b1acdb42243ec68bdb?ref=oh-3.41.9-dev))
