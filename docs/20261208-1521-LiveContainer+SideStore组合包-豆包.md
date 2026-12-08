# LiveContainer + SideStore 0.7.6 中文组合包

- 时间：2026-12-08 15:21
- 模型：豆包
- LiveContainer 版本：3.8.15
- SideStore 版本：0.7.6
- 产物：`dist/LiveContainer+SideStore-0.7.6-3.8.15-zh.ipa`
- 大小：36 MB
- SHA-256：`23fcd8a6247cdf19fd6f957d25d4f873a4a09a1d6a0465b1806294738a5e64b0`

## 组装方式

以新构建的 LiveContainer 3.8.15 Release 包为底，将旧版 `LiveContainer+SideStore-0.7.6-ent.ipa` 中的 SideStore 运行时合并进来：

1. 复制 `Frameworks/SideStoreApp.framework`，保留其中的 `SideStore` 动态库、`SideBackup.ipa`、`LCAppInfo.plist` 和 OpenSSL；
2. 复制 `PlugIns/LiveWidgetExtension.appex`，即 SideStore 的 `AltWidgetExtension`，并把可执行文件和 Bundle ID 保持为 LiveContainer 的 `com.kdt.livecontainer.LiveWidget`；
3. 复制根目录的 `Intents.intentdefinition`、`ViewApp.intentdefinition` 和 `Metadata.appintents`；
4. 合并 `Info.plist` 的组合包专用键：
   - `ALTAppGroups = group.com.SideStore.SideStore`
   - `CFBundleURLTypes` 增加 `sidestore` 和 `sidestore-com.kdt.livecontainer`
   - `INIntentsSupported = RefreshAllIntent, ViewAppIntent`
   - `NSUserActivityTypes = RefreshAllIntent, ViewAppIntent`
5. 在 `Settings.bundle/Root.plist` 增加 `LCOpenSideStore` 开关，并在 `zh-Hans`、`zh_CN` 中补上“打开 SideStore”。

## 校验

- `CFBundleShortVersionString` / `CFBundleVersion` 均为 `3.8.15`；
- Bundle ID 为 `com.kdt.livecontainer`；
- `SideStoreApp.framework/SideStore` 为 arm64 动态库，SideStore 版本 0.7.6；
- `LiveWidgetExtension.appex/LiveWidgetExtension` 为 arm64 可执行文件；
- `zh-Hans.lproj/Localizable.strings` 有 371 个普通 key，`Localizable.stringsdict` 有 3 个复数 key，合计 374 个；
- `Settings.bundle/zh-Hans.lproj/Root.strings` 包含“等待调试器”“选中的应用包”“打开 SideStore”；
- `unzip -tq` 无压缩错误。

## 注意

产物未签名，需要用 SideStore 或其他签名工具签名后安装。SideStore 运行时沿用旧组合包的 0.7.6 版本，LiveContainer 主程序为本次构建的 3.8.15 中文本地化版本。
