# ProCraft Android 简体中文社区版

这是基于 ProCraft 的 Android 简体中文社区构建，当前版本为 `0.0.8-beta.4`。界面跟随 Android 语言设置。Android 13 及以上可在系统的应用语言设置中单独选择「简体中文」，旧版 Android 可将系统语言设为简体中文。

社区版显示为「ProCraft 简体中文」，安装包名为 `io.github.artcraftandroid.procraft.zhcn`，可与官方版同时安装。两者的应用数据独立保存，可通过应用的导出、导入功能转移作品。

## 安装

从 [GitHub Releases](https://github.com/Lyuuu22222/procraft-zh-cn-community/releases/tag/v0.0.8-beta.4-zh-CN) 下载 `ProCraft-0.0.8-beta.4-zh-CN-arm64-v8a.apk`，适用于 Android 8.0 及以上的 ARM64 设备。将 APK 传到设备后打开安装。发布页附有 SHA-256 校验值和许可文件。

## 本地化范围

- 画廊、画布、图层、画笔、调色、设置、工具提示和系统小组件。
- 14 个内置插件与默认笔刷库。用户自定义的作品、笔刷名称和外部插件提供的文本沿用其原内容。
- 将 ColorDrop、StreamLine 等常见工具术语统一为「拖色填充」「流线平滑」等易于理解的名称。

## 构建 Android APK

准备 JDK 17 或更新版、Android SDK 37.0、NDK `29.0.14206865`、Rust 1.95 或更新版、`aarch64-linux-android` 目标和 `cargo-ndk` 4.1.2。将 `JAVA_HOME` 和 `ANDROID_HOME` 指向对应目录，在项目根目录执行。在 Windows 上，可将工作副本和工具链放在纯英文路径，避免链接器找不到中文路径下的文件。

```powershell
rustup target add aarch64-linux-android
cargo install cargo-ndk --version 4.1.2 --locked
Set-Location android
.\gradlew.bat ':app:testDebugUnitTest' ':app:assembleRelease' '-Pprocraft.abis=arm64-v8a'
```

APK 位于 `android/app/build/outputs/apk/release/`。上述命令默认生成调试密钥签名包。GitHub 发布包使用社区版专用密钥签名，后续覆盖升级需要使用相同的签名密钥。构建配置从 `PROCRAFT_KEYSTORE`、`PROCRAFT_KEYSTORE_PASSWORD`、`PROCRAFT_KEY_ALIAS` 和 `PROCRAFT_KEY_PASSWORD` 读取发布签名参数。

## 来源与许可

本项目基于 BearCraft Studios 的 ProCraft 和 lashmanRB 提交的多语言 PR #487，基线提交为 `9e49109786df5f56dc42aac869bf48be984460ed`。

- [ProCraft 上游仓库](https://github.com/bearcraft-studios/procraft)
- [多语言 PR #487](https://github.com/bearcraft-studios/procraft/pull/487)
- [MIT](LICENSE-MIT) 或 [Apache-2.0](LICENSE-APACHE)
- [第三方声明](NOTICE)和[素材署名](ATTRIBUTION.md)
