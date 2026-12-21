<p align="center"><img src="docs/icon.png" width="128" alt="Editroom 图标"></p>

# Editroom 简体中文版

[English](README.md) | **简体中文**

这是开源视频剪辑软件 [Editroom](https://github.com/robbietilton/Editroom) 1.3.12 的非官方 **简体中文汉化版**。

本仓库基于上游 MIT 源码，并整合了上游 PR [#10](https://github.com/robbietilton/Editroom/pull/10) 中 [Pengjingyu1992](https://github.com/Pengjingyu1992) 的简体中文翻译，补齐了 1.3.12 新增的界面文案。与上游作者无关。

![Editroom 中文界面](docs/screenshot-zh-v2.png)

## 包含内容

- 完整简体中文界面：菜单栏、媒体库、序列设置、检查器面板、时间线、导出、魔法剪辑面板、设置和对话框
- 上游 Editroom 1.3.12 源码，中文文案已全部编进应用
- 基于 String Catalog 的本地化（`Localizable.xcstrings`、`InfoPlist.xcstrings`）
- 一条 GitHub Actions 工作流，不用签名证书也能云端编译出 ad-hoc 签名的应用

## 下载安装

1. 到 [Releases](https://github.com/Apill1/Editroom-Chinese/releases/latest) 下载 `Editroom-1.3.12-zh.1.app.zip`
2. 解压，把 `Editroom.app` 拖进「应用程序」
3. 这是 ad-hoc 签名（没有经过 Apple 公证），首次启动前要去掉隔离属性：

   ```sh
   xattr -dr com.apple.quarantine /Applications/Editroom.app
   ```

   或者右键点击应用，选择「打开」

Release 里的安装包已经带好下面说的库校验授权。ad-hoc 版本用不了 Sparkle 自动更新，想升级就下载新版本。

## 从源码编译

### 用 GitHub Actions（本机不用装 Xcode）

Fork 或克隆这个仓库，打开 **Actions → Build → Run workflow**（输入 `test_release: false`），等跑完，下载名为 `CrystalFetch` 的 artifact（名字沿用自 CI 模板）。解压 `CrystalFetch.xcarchive.tgz`，应用位于：

`CrystalFetch.xcarchive/Products/Applications/Editroom.app`

### 本机用 Xcode

需要 Xcode 26.6 或更新版本（工作流用的是 macOS 26 runner 上的 Xcode 26.6）。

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

scheme 叫 `CrystalFetch` 是沿用 CI 模板的名字，编出来的是 `Editroom.app`（1.3.12）。编完按下面「签名和首次启动」处理。

## 签名和首次启动（重要）

应用是 ad-hoc 签名，里面带着 `Sparkle.framework`。自己编译的版本要重新签名并加上库校验授权，不然启动会直接崩：

```
Library not loaded: @rpath/Sparkle.framework/Versions/B/Sparkle
mapping process and mapped file (non-platform) have different Team IDs
```

新建 `Editroom.entitlements`：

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

然后执行：

```sh
codesign --force --deep --options runtime --entitlements Editroom.entitlements --sign - /Applications/Editroom.app
xattr -dr com.apple.quarantine /Applications/Editroom.app
```

Release 里的压缩包已经按这个方式重签过。

## 本地化说明

- `Editroom/Resources/Localizable.xcstrings` — String Catalog，放界面文案（1.3.12 共 892 个 key）。在 Xcode 里加语言列（或直接改 JSON）填翻译就行
- `Editroom/Resources/InfoPlist.xcstrings` — Info.plist 文案
- `Editroom/App/L10n.swift` — `L10n.tr(_:)` 和 `L10n.fmt(_:_:)` 两个辅助函数
- `Info.plist` — `CFBundleLocalizations` 列了 `en` 和 `zh-Hans`
- 自定义界面组件（`PillButton`、`Card`、`Row`、`SettingsSection`、`ParamRow` 等）会在内部把 `String` 参数本地化

要加一门新语言，在两个 `.xcstrings` 里加对应 locale，填好翻译，把它写进 `CFBundleLocalizations`，再重新编译。系统自带的对话框会跟随 macOS 系统语言。

原来的汉化针对的是 v1.0.7（上游 PR #10），这里合进了 1.3.12，补译了新增文案，也把界面辅助组件接上了本地化。

## 致谢与许可证

- [Editroom](https://github.com/robbietilton/Editroom)，作者 Robbie Tilton — MIT 许可证
- 简体中文翻译来自上游 PR [#10](https://github.com/robbietilton/Editroom/pull/10)，作者 Pengjingyu1992
- 1.3.12 补译、构建修复与打包由本仓库完成

使用 MIT 许可证，详见 [LICENSE](LICENSE)。
