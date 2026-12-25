# Modifications from ProCraft

Linye Canvas（灵叶画布）是基于 ProCraft Android 端源码的修改版，不是 ProCraft 官方发布。

- 上游项目：<https://github.com/bearcraft-studios/procraft>
- 上游基线：`e28c40c`
- 许可证：MIT OR Apache-2.0（修改部分同样按 MIT OR Apache-2.0 提供）
- 说明：本仓库只做离线画布客户端；不包含 linye 的账号、云盘、社区、会员、签到、任务、活动、AI 或任何后端代码。

## 文本/代码改动

| 文件 | 改动 |
|---|---|
| `android/settings.gradle.kts` | Gradle 根工程名改为 `LinyeCanvas` |
| `android/app/build.gradle.kts` | `applicationId` 改为 `com.linyecanvas.app`；版本号改为 `1.0.0` / versionCode `1` |
| `android/app/src/main/res/values/strings.xml` | 应用名改为“灵叶画布” |
| `android/app/src/main/res/values/themes.xml` | 启动图标背景色改为暖米色 `#FFF7F3EA` |
| `android/app/src/main/res/mipmap-anydpi/ic_launcher.xml` | 适配新的前景图标，去掉上游 monochrome 引用 |
| `android/app/src/main/java/.../ui/GalleryScreen.kt` | 画廊标题改为“灵叶画布”，新建画布按钮加大 |
| `android/app/src/main/java/.../ui/AppRoot.kt` | 笔刷面板高度缩为 50%，减少遮挡画布 |
| `android/app/src/main/java/.../ui/BrushLibrary.kt` | 笔刷库增加关闭按钮 |
| `android/app/src/main/java/.../ui/ActionsPanel.kt` | “分享图层”菜单新增“导出当前图层 PNG” |
| `crates/core/src/stock_brushes.rs` | 新增“Willow Leaf / 柳叶笔”预设 |
| `crates/core/src/i18n/brush_names/zh-Hans.json`、`zh-Hant.json` | 增加柳叶笔的中文名称 |
| `crates/engine/src/brush.rs` | 笔刷尺寸曲线改为更平缓的指数，并增加整体 1.4 倍放大 |
| `README.md`、`.gitignore`、`NOTICE`、`ATTRIBUTION.md` | 项目说明、忽略规则与修改声明 |
| `LICENSE` | 复制 MIT 许可证作为根目录默认许可证 |

## 二进制/资源改动

以下文件替换为 linye 自绘的启动图标（ProCraft 原启动图标见上游仓库及 `ATTRIBUTION.md`）：

- `android/app/src/main/res/drawable-mdpi/ic_launcher_foreground.png`
- `android/app/src/main/res/drawable-hdpi/ic_launcher_foreground.png`
- `android/app/src/main/res/drawable-xhdpi/ic_launcher_foreground.png`
- `android/app/src/main/res/drawable-xxhdpi/ic_launcher_foreground.png`
- `android/app/src/main/res/drawable-xxxhdpi/ic_launcher_foreground.png`

## 未包含的上游内容

为了让仓库只聚焦 Android 离线画布，删除了上游的非 Android 平台代码、商店发布配置、CI 配置和文档截图等，例如 `ios/`、`packaging/`、`fastlane/`、`.github/`、`docs/images/`。ProCraft 的 Rust 核心、Android 工程、素材、插件和许可证文件均保留。

> 提示：`CHANGES_FROM_UPSTREAM.patch` 是文本文件相对上游 `e28c40c` 的差异，不包含二进制图标改动；二进制改动以上表为准。
