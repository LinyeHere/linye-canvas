# Linye Canvas（灵叶画布）

Linye Canvas（灵叶画布）是一个基于 [ProCraft](https://github.com/bearcraft-studios/procraft) Android 端修改的离线绘画框架。

保留完整的画布、笔刷、图层与导出能力，并加入了一些自己的界面和笔刷调整。适合直接当离线画布用，也适合作为 Android 绘画应用的基础继续二次开发。

> 这是独立维护的修改版，不是 ProCraft 官方项目，也不是 linye 线上客户端。

## 这个版本改了什么

基于 ProCraft 上游提交 `e28c40c`：

- 更名为 **Linye Canvas / 灵叶画布**，Android 包名改为 `com.linyecanvas.app`，版本 `1.0.0`
- 新的启动图标、暖色主题底色和应用名
- 画廊标题与新建画布按钮调整
- 笔刷面板高度缩为 50%，减少遮挡画布；笔刷库增加关闭按钮
- 分享菜单增加“导出当前图层 PNG”
- 笔刷尺寸曲线调整：中间尺寸更粗，100% 上限更明显
- 新增“柳叶笔”笔刷预设与中文名称
- 只保留 Android 端与画布核心，移除了其他平台目录和不必要的发布配置

更细的逐文件说明见 [`MODIFICATIONS.md`](MODIFICATIONS.md)，与上游的文本差异见 [`CHANGES_FROM_UPSTREAM.patch`](CHANGES_FROM_UPSTREAM.patch)。

## 不包含什么

这个仓库只包含离线画布框架，不包含 linye 的账号、云盘、社区、会员、签到、任务、活动、AI 和服务端代码，也不包含任何服务器配置或私有接口。拿它只能构建一个离线画布客户端，不能部署出 linye 的线上服务。

## 目录

```
android/        Android 工程（Kotlin + Jetpack Compose + Rust 核心）
crates/         ProCraft Rust 核心（canvas / engine / gpu / 插件宿主）
assets/         笔刷、纸纹、素材与字体
plugins/        内置插件与插件源码
pocket/         手机端界面资源
desktop/        Cargo workspace 成员，Android 构建时不需要单独运行
sdk/            插件 SDK 与声明文件
tools/          插件打包等工具
docs/           与核心/插件相关的必要文档
Cargo.toml      Rust workspace
Cargo.lock
MODIFICATIONS.md
CHANGES_FROM_UPSTREAM.patch
```

## 构建 Android

环境要求：

- JDK 17
- Android SDK（`compileSdk 37`）
- Android NDK `29.0.14206865`
- Rust 工具链与 `cargo-ndk`
- Python 3（插件打包脚本使用）

在 `android/` 目录下执行：

```bash
cd android
./gradlew :app:assembleFullRelease -Pprocraft.abis=arm64-v8a
```

调试包：

```bash
./gradlew :app:assembleFullDebug
```

发布签名通过环境变量传入，不会提交到仓库：

```bash
export PROCRAFT_KEYSTORE=/path/to/your-release.jks
export PROCRAFT_KEYSTORE_PASSWORD='your-store-password'
export PROCRAFT_KEY_ALIAS='your-key-alias'
export PROCRAFT_KEY_PASSWORD='your-key-password'
```

不配置签名时，release 包会使用 debug key 签名；也可以使用 `-Pprocraft.unsigned=true` 生成未签名包。

## 许可证与致谢

本仓库基于 ProCraft，遵循上游的 **MIT OR Apache-2.0** 双许可证：

- `LICENSE-MIT` / `LICENSE-APACHE`
- `NOTICE`
- `ATTRIBUTION.md`
- 第三方字体、图标、素材授权文件保留在 `android/app/src/main/assets/` 对应目录

上游项目：[bearcraft-studios/procraft](https://github.com/bearcraft-studios/procraft)
