# upstream 同步经验

## 先同时检查 origin 与 upstream

本地 `main` 跟踪 `origin/main` 时，`git status` 显示不落后并不代表已经同步官方仓库。同步前先执行：

```sh
git fetch --all --prune
git log --oneline --decorate -5 origin/main
git log --oneline --decorate -5 upstream/main
git rev-list --left-right --count HEAD...upstream/main
```

`LiveContainer/LiveContainer` 的更新通常落在 `upstream/main`，拉取时要合并它，不能只做 `git pull origin main`。

## 版本号冲突的处理顺序

合并 upstream 时，`LiveContainer/Info.plist` 的 `CFBundleShortVersionString` 和 `CFBundleVersion` 最容易冲突。处理方式：

1. 合并提交中保留本地当前版本，避免把版本号退回 upstream 值；
2. 合并提交完成后再按项目规则把版本号加 `0.0.1`；
3. 检查是否还有 `project.pbxproj` 或 xcconfig 中的版本引用，不能只改一处。

## 改 C 回调签名要全仓核对参数个数

upstream 在 `5c4900e` 给 `LCParseMachO` 的回调增加了 `uint64_t size`，并给 `LCPatchExecSlice` 增加了 `sliceSize`。合并后要用：

```sh
git grep -n 'LCParseMachO' -- '*.m' '*.h' '*.swift'
git grep -n 'LCPatchExecSlice' -- '*.m' '*.h' '*.swift'
```

逐个核对：

- Objective-C block 必须是 `path, header, fd, filePtr, size` 五个参数；
- Swift 闭包即使不用新参数，也要写够五个占位符（如 `_, _, _, _, _`）；
- 所有 `LCPatchExecSlice` 调用点补上 `size` 参数；
- 返回值从 `NSString *` 改为 `NSError *` 的 Block 参数，Swift 侧要按 `Error?` / `NSError` 使用。

## 合并时不要把本地化覆盖掉

本地 `Resources/Localizable.xcstrings`、`Shared.swift` 和语言设置页改动通常不会与 upstream 冲突，但合并后仍要确认：

- `git diff upstream/main..HEAD --stat` 中本地化文件仍在；
- 新 upstream 文案若新增英文原文 key，再补到 `zh-Hans`；
- 本次 upstream 三个提交没有新增用户可见文案，因此无需改 String Catalog。

## Windows 环境只能做静态校验

当前 Windows 机器没有 `xcodebuild` / `swift` / `clang` 与 iOS SDK。能做的检查：

- `git merge-base --is-ancestor upstream/main HEAD`；
- 用 Python `plistlib` 解析 `Info.plist` 并校验版本；
- 全仓搜索冲突标记；
- 全仓核对 Objective-C / Swift 调用点参数数量；
- `git diff --check`。

这些检查通过不等于编译通过；必须在 macOS 上补跑 Debug / Release `xcodebuild` 并重建组合 IPA，文档里要明确写“未编译、未打包”，不要把静态校验写成编译成功。