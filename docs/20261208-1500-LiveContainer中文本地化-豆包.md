# LiveContainer 简体中文本地化

- 时间：2026-12-08 15:00
- 模型：豆包
- 版本：3.8.15
- 范围：LiveContainer 主应用、设置页、JIT 诊断、数据管理、App Intents、系统设置包

## 背景

项目原本已有 `Resources/Localizable.xcstrings`，简体中文覆盖率较高，但仍存在三类问题：

1. String Catalog 有 3 个条目没有 `zh-Hans` 翻译；
2. 部分 SwiftUI 文案直接写死英文，例如 `Help`、`Sort by`、`No file selected`、开发者设置和 JIT 诊断标题；
3. iOS 系统设置里的 `Settings.bundle/Root.plist` 只有英文标题；App Intents 的标题和描述也没有对应中文条目。

## 本次修改

### 1. String Catalog

文件：`Resources/Localizable.xcstrings`

- 条目数从 339 增加到 374；
- 补齐 3 个缺失条目：
  - `lc.appSettings.classicModeDesc`
  - `lc.appSettings.selected32BitEmulator`
  - `lc.settings.selected32BitEmulator`
- 新增通用界面、开发者设置、数据管理、JIT 诊断、JIT 启用器、App Intents 等 35 个条目；
- 将 2 个 `needs_review` 条目改为 `translated`，并统一为简体中文表述。

### 2. SwiftUI 文案

修改文件：

- `LiveContainerSwiftUI/Views/Settings/LCSettingsView.swift`
- `LiveContainerSwiftUI/Views/Settings/LCJITLessDiagnoseView.swift`
- `LiveContainerSwiftUI/Views/Settings/DataManagement/LCDataManagementView.swift`
- `LiveContainerSwiftUI/Views/AppList/LCAppListView.swift`
- `LiveContainerSwiftUI/Views/AppList/AppSettings/LCAppSettingsView.swift`
- `LiveContainerSwiftUI/Views/LCTweaksView.swift`

主要替换：

- 应用列表：`Help` → `帮助`，`Sort by` → `排序方式`；
- App 设置：`None` → `无`，`No file selected` → `未选择文件`；
- 开发者设置：忽略 JIT、等待调试器、导出证书、重置 SideStore 等 12 项；
- 数据管理：私有容器、App Group 容器、LiveContainer 应用包；
- JIT 诊断：权限标题、LiveProcess 未安装、读取权限失败；
- 插件页：签名按钮。

### 3. 系统设置包

新增：

- `Resources/Settings.bundle/zh-Hans.lproj/Root.strings`
- `Resources/Settings.bundle/zh_CN.lproj/Root.strings`

对应翻译：

- `Wait For Debugger` → `等待调试器`
- `Selected Bundle` → `选中的应用包`

同时保留 `zh_CN`，兼容仍按旧语言标识匹配的设备。

### 4. App Intents

在 String Catalog 中补充以下英文 key 的简体中文：

- `Launch App`
- `This action directly launches an app...`
- `Launch URL`
- `Refresh Apps via Widget`
- `Refresh All Apps`
- `Refreshes your sideloaded apps...`
- `All apps have been refreshed.`

### 5. 中文 README

新增 `README.zh-CN.md`，并在英文 README 顶部加入入口链接。技术名词和链接保持原文，正文翻译为简体中文。

## 验证

已执行：

```sh
xcrun xcstringstool compile Resources/Localizable.xcstrings --output-directory /tmp/lc-l10n-strings
```

结果：编译成功，生成 `zh-Hans.lproj/Localizable.strings`，374 个 key 均有 `zh-Hans` 条目。

已执行：

```sh
xcrun swiftc -parse <修改过的 6 个 Swift 文件>
```

结果：全部通过语法解析。

完整 `xcodebuild` 已在真实 Terminal 中通过，Debug 和 Release 均输出 `** BUILD SUCCEEDED **`：

```sh
xcodebuild -project LiveContainer.xcodeproj -scheme LiveContainer \
  -configuration Release -sdk iphoneos \
  -destination 'generic/platform=iOS' \
  -derivedDataPath /tmp/lc-l10n-rel \
  CODE_SIGNING_ALLOWED=NO build
```

之前通过智能体受限 shell 运行时，`IntentDefinitionCompile` 报 `error: Could not load code generator`。在真实 Terminal 里对同一个 `intentbuilderc` 执行 `--help` 返回的是正常的参数错误，而不是代码生成器加载失败，说明这是受限执行环境造成的误判，不是项目或 Xcode 的问题。

产物校验：

- Release 包版本 `3.8.15`；
- `zh-Hans.lproj/Localizable.strings` 有 371 个普通 key；
- `zh-Hans.lproj/Localizable.stringsdict` 有 3 个复数 key；
- 两部分合计 374 个 key，与 String Catalog 一致；
- `Settings.bundle/zh-Hans.lproj/Root.strings` 已进入最终包；
- 已打包未签名 IPA：`dist/LiveContainer-3.8.15-zh.ipa`（6.1 MB，供 SideStore 等方式签名安装），SHA-256：`92579de136a2a47dd8a395dfd8916ed47c5b3d020c89ec4c3df753a1d856c855`；
- 已打包未签名组合包：`dist/LiveContainer+SideStore-0.7.6-3.8.15-zh.ipa`（36 MB，内含 SideStore 0.7.6 运行时和小组件），SHA-256：`23fcd8a6247cdf19fd6f957d25d4f873a4a09a1d6a0465b1806294738a5e64b0`。

## 未完成

- 尚未在真机上逐页截图验收简体中文界面；
- String Catalog 之外仍有少量错误提示和日志为英文，后续可按同样方式逐步补齐；
- App Intents 的中文标题需要在重新构建后由系统快捷指令界面确认。
