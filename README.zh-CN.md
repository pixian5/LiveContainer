# LiveContainer

[English](README.md) | 简体中文

<div align="center">
   <img width="217" height="217" src="./screenshots/livecontainer_icon.png" alt="Logo">
</div>

<div align="center">
  <h1><b>LiveContainer</b></h1>
  <p><i>一个无需真正安装即可运行 iOS App 的启动器。</i></p>
</div>

Crowdin 项目：[![Crowdin](https://badges.crowdin.net/livecontainer/localized.svg)](https://crowdin.com/project/livecontainer) &nbsp;| &nbsp; 文档：[livecontainer.github.io](https://livecontainer.github.io/docs/intro)

# LiveContainer

- LiveContainer 是一个 App 启动器（不是模拟器，也不是虚拟机），可以让你在它内部运行 iOS App。
- 只需要一个 App 和一个 App ID，就能安装无限个 App（免费开发者账号的 3 个 App / 10 个 App ID 限制在这里不适用）。同一个 App 也可以安装多个版本，并使用不同的数据容器。
- 在 iOS 26 以下，如果 JIT 可用，会完全绕过代码签名，安装前不需要给 App 签名；否则，App 会使用与 LiveContainer 相同的证书签名。

> [!CAUTION]
> **关于第三方 LiveContainer 构建的重要提醒**
>
> 我们注意到近期出现了一些闭源的第三方 LiveContainer 构建。请注意，你安装的所有 App 都运行在 LiveContainer 内部，这意味着这些第三方构建**可以完全访问你的数据，包括钥匙串项目和登录凭证等敏感信息**。
>
> 此外，我们不为这些第三方构建的问题提供任何支持。

# 安装

**LiveContainer 提供独立版本和内置 SideStore 的版本。[请阅读安装指南](https://livecontainer.github.io/docs/installation)**

如果遇到问题，请先阅读 [常见问题](https://livecontainer.github.io/docs/faq)。

### 独立版本

<table>
<tr>
<td>稳定版</td>
<td>
<a href="https://stikstore.app/altdirect/?url=https://github.com/LiveContainer/LiveContainer/releases/download/1.0/apps.json&exclude=livecontainer" target="_blank">
   <img src="https://raw.githubusercontent.com/StikStore/altdirect/refs/heads/main/assets/png/AltSource_Blue.png" alt="添加 AltSource" width="200"/>
</a>
</td>
<td>
<a href="https://github.com/LiveContainer/LiveContainer/releases/latest/download/LiveContainer.ipa" target="_blank">
   <img src="https://raw.githubusercontent.com/StikStore/altdirect/refs/heads/main/assets/png/Download_Blue.png" alt="下载 .ipa" width="200"/>
</a>
</td>
</tr>
<tr>
<td>每日构建</td>
<td>
<a href="https://stikstore.app/altdirect/?url=https://github.com/LiveContainer/LiveContainer/releases/download/nightly/apps_nightly.json&exclude=livecontainer" target="_blank">
   <img src="https://raw.githubusercontent.com/StikStore/altdirect/refs/heads/main/assets/png/AltSource_Blue.png" alt="添加 AltSource" width="200"/>
</a>
</td>
<td>
<a href="https://github.com/LiveContainer/LiveContainer/releases/download/nightly/LiveContainer.ipa" target="_blank">
   <img src="https://raw.githubusercontent.com/StikStore/altdirect/refs/heads/main/assets/png/Download_Blue.png" alt="下载 .ipa" width="200"/>
</a>
</td>
</tr>
</table>

### LiveContainer + SideStore

|稳定版|每日构建|
|:-:|:-:|
|<a href="https://github.com/LiveContainer/LiveContainer/releases/latest/download/LiveContainer+SideStore.ipa" target="_blank"><img src="https://raw.githubusercontent.com/StikStore/altdirect/refs/heads/main/assets/png/Download_Blue.png" alt="下载 .ipa" width="200" /></a>|<a href="https://github.com/LiveContainer/LiveContainer/releases/download/nightly/LiveContainer+SideStore.ipa" target="_blank"><img src="https://raw.githubusercontent.com/StikStore/altdirect/refs/heads/main/assets/png/Download_Blue.png" alt="下载 .ipa" width="200" /></a>|

## 系统要求

- iOS/iPadOS 15+
  - 多任务功能需要 iOS/iPadOS 16.0+
- AltStore 2.0+ / SideStore 0.6.0+

# 功能与指南

### 安装 App

- 打开 LiveContainer，点击右上角的加号，选择要安装的 IPA 文件。
- 选择下一次启动时要打开的 App。
- 长按 App 可以进行管理。

### [将 App 添加到主屏幕](https://livecontainer.github.io/docs/guides/add-to-home-screen)

### [多个 LiveContainer](https://livecontainer.github.io/docs/guides/multiple-livecontainers)

使用多个 LiveContainer 可以同时运行多个不同的 App，并且可以在这些 LiveContainer 之间几乎无缝地迁移数据。

### [多任务](https://livecontainer.github.io/docs/guides/multitask)

现在可以在应用内虚拟窗口中同时启动多个 App。这些窗口可以调整大小、缩放，甚至可以通过系统原生画中画（PiP）显示。在 iPad 上，App 可以以原生窗口模式运行，每个 App 显示在独立的系统窗口中。如果愿意，也可以在设置中让 App 默认以多任务模式启动。

要使用多任务，长按 App 横幅并点击 **“多任务”**。也可以在设置中把多任务设为默认启动模式。

> [!NOTE]
> 1. 使用多任务时，请确保通过 SideStore/AltStore 安装时选择了 **“保留 App 扩展”**。
> 2. 如果要为多任务 App 启用 JIT，需要使用支持按 PID 附加的 JIT 启用工具（StikDebug）。

### [JIT 支持](https://livecontainer.github.io/docs/guides/jit-support)

### [安装外部插件](https://livecontainer.github.io/docs/guides/tweaks)

### [多容器/外部容器](https://livecontainer.github.io/docs/guides/containers-and-external-data)

### [隐藏 App](https://livecontainer.github.io/docs/guides/lock-app)

### 修复文件选择器和本地通知

部分 App 在 LiveContainer 中可能无法正常使用文件选择器，或无法申请通知权限。可以在对应 App 的设置中启用“修复文件选择器”和“修复本地通知”来解决。

### “在 App 中打开”支持

- 可以直接通过 iOS 原生分享面板把 URL 或文件分享给 App：在分享面板中选择 LiveContainer，然后选择要打开该 URL/文件的 App。
- 也可以点击“App”标签页右上角的链接图标，输入 URL，LiveContainer 会识别合适的 App，并询问是否启动。

## 兼容性

很遗憾，并非所有 App 都能在 LiveContainer 中运行。我们维护了一份[兼容性列表](https://github.com/LiveContainer/LiveContainer/labels/compatibility)，列出已知有问题的 App。如果不在列表中，通常可以运行；如果仍然无法运行，请提交 [issue](https://github.com/LiveContainer/LiveContainer/issues/new/choose)。

## 构建

下载 [OpenSSL xcframework](https://github.com/krzyzanowskim/OpenSSL/releases)，解压后放到 `Dependencies` 目录。

打开 Xcode，把 `xcconfigs/Global.xcconfig` 中的 `DEVELOPMENT_TEAM[config=Debug]` 改成你的 Team ID，然后编译。

## 项目结构

### 主可执行文件

- LiveContainer 的核心。
- 包含搭建 Guest 环境、加载 Guest App 的逻辑。
- 如果没有选择 App，会加载 LiveContainerSwiftUI。

### LiveContainerSwiftUI

- LiveContainerUI 的 SwiftUI 重写版本（作者 @hugeBlack）。
- 多语言文件 `Localizable.xcstrings` 在这里；如果想帮助翻译 LiveContainer，可以访问 [Crowdin 项目](https://crowdin.com/project/livecontainer)。

### MultitaskSupport

- 多任务功能的实现。
- 基于 [FrontBoardAppLauncher](https://github.com/khanhduytran0/FrontBoardAppLauncher)。

### SideStore

- SideStore App 刷新集成所需的支持代码。

### TweakLoader

- 简单的插件注入器，负责加载 CydiaSubstrate 和插件。
- 会注入到每个通过 LiveContainer 安装的 App 中。

### ZSign

- LiveContainer 内置的签名工具。
- 最初由 [zhlynn](https://github.com/zhlynn/zsign) 开发。
- LiveContainer 使用 [Feather](https://github.com/khcrysalis/Feather) 修改过的 ZSign 版本（作者 khcrysalis）。
- 为满足 LiveContainer 的需求做过修改。

## 工作原理

### 修补 Guest 可执行文件

- 修改 `__PAGEZERO` 段：
  - 把 `vmaddr` 改为 `0xFFFFC000`（`0x100000000 - 0x4000`）
  - 把 `vmsize` 改为 `0x4000`
- 把 `MH_EXECUTE` 改成 `MH_DYLIB`。
- 注入一个加载命令，用来加载 `TweakLoader.dylib`。

### 修补 `@executable_path`

- Hook `dyld4::APIs::_NSGetExecutablePath`
- 调用 `_NSGetExecutablePath`
- 替换 `config.process.mainExecutablePath`
  - 使用 `dyld4::APIs` 实例（作为第一个参数传入）计算 `config.process.mainExecutablePath` 的地址
  - 使用 `builtin_vm_protect` 或 TPRO 解锁，使其可写
  - 把地址替换为我们可控的地址
- 恢复原来的 `dyld4::APIs::_NSGetExecutablePath`

> 旧方法
> - 用无效的缓冲区指针调用 `_NSGetExecutablePath`，触发 SIGSEGV
> - 通过一些[特殊操作](https://github.com/khanhduytran0/LiveContainer/blob/5ef1e6a/main.m#L74-L115)覆盖 executable_path 的内容

### 修补 `NSBundle.mainBundle`

- 把这个属性覆盖为 Guest App 的 bundle。

### 绕过库验证

- 如果使用 JIT，可以绕过代码签名；在无 JIT 模式下，所有可执行文件都会签名，因此不适用。
- 源自 [Restoring Dyld Memory Loading](https://blog.xpnsec.com/restoring-dyld-memory-loading)。

### 用 dlopen 打开可执行文件

- 使用 Guest App 的可执行文件调用 `dlopen`
- TweakLoader 加载所选文件夹中的所有插件
- 找到入口点
- 跳转到入口点
- Guest App 的入口点调用 `UIApplicationMain`，像普通 iOS App 一样启动

### 多账号支持与钥匙串半隔离

创建 [128 个钥匙串访问组](./entitlements.xml)，LiveContainer 会随机分配给同一 App 的每个容器。因此，同一个 App 可以创建 128 个使用不同钥匙串访问组的容器。

## 限制

- Guest App 的 entitlements 不会应用到宿主 App。由于侧载 App 通常只需要基础 entitlements，这通常不是大问题。
- App 权限是全局应用的。
- Guest App 容器没有沙盒隔离，这意味着一个 Guest App 可以访问其他 Guest App 的数据。
- 不支持 App 扩展。原因是：LiveContainer 本身在沙盒中，SpringBoard 不知道 LiveContainer 里安装了哪些 App，而且 App 扩展会占用 App ID。
- 可以通过多个 LiveContainer 和多任务功能实现多任务。虽然我们修复了 iPadOS 上的物理键盘输入问题（https://github.com/LiveContainer/LiveContainer/issues/524），但 iPhone 镜像使用了不同的检查，仍然存在问题（https://github.com/LiveContainer/LiveContainer/issues/793）。
- 远程推送通知不可用。
- 查询自定义 URL Scheme 可能不可用。

## TODO

- 使用 ChOma 替换自定义 MachO 解析器。

## 许可证

[GNU Affero General Public License v3.0](https://github.com/LiveContainer/LiveContainer/blob/main/LICENSE)

## 致谢

- [xpn 的博客：Restoring Dyld Memory Loading](https://blog.xpnsec.com/restoring-dyld-memory-loading)
- [LinusHenze 的 CFastFind](https://github.com/pinauten/PatchfinderUtils/blob/master/Sources/CFastFind/CFastFind.c)：[MIT 许可证](https://github.com/pinauten/PatchfinderUtils/blob/master/LICENSE)
- [litehook](https://github.com/opa334/litehook)：[MIT 许可证](https://github.com/opa334/litehook/blob/main/LICENSE)
- @haxi0 和 @m1337v 提供图标
- @Vishram1123 提供最初的快捷指令实现
- @hugeBlack 提供 SwiftUI 贡献
- @Staubgeborener 提供 AltStore/SideStore 源自动更新
- @fkunn1326 改进 App 隐藏
- @slds1 提供动态颜色功能
- @Vishram1123 提供 iOS 26+ JIT 脚本支持
- @StephenDev0 提供 AltStore 源支持
