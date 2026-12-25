# Linye Canvas（灵叶画布）

Linye Canvas（灵叶画布）是面向 Android 平台的离线绘画框架，基于 [ProCraft](https://github.com/bearcraft-studios/procraft) 上游提交 `e28c40c` 修改而来。

本项目保留完整的画布、笔刷、图层与导出能力，并针对界面布局和笔刷体验进行了局部调整，可作为离线绘画工具使用，也可作为 Android 绘画类应用二次开发的基础框架。

> **项目性质说明**：本项目为独立维护的修改版本，并非 ProCraft 官方项目，也不是 linye 官方发布的客户端或安装包。

## 重要说明

1. 本仓库仅以源代码形式提供，**不提供任何预编译 APK 安装包**，亦不提供构建协助、兼容性承诺或任何形式的技术支持。
2. 如需使用本项目，请自行准备开发环境，并参照「自行构建与打包」章节完成编译、签名与安装。
3. 构建与打包过程受本地操作系统、JDK、Android SDK / NDK、Rust 工具链、依赖下载、签名配置及操作方式等多种因素影响。因自行构建、签名、安装、分发或二次修改导致的构建失败、安装异常、运行故障、数据丢失及其他直接或间接后果，均由使用者自行承担，本项目维护者不承担任何责任。

## 修改内容

基于 ProCraft 上游提交 `e28c40c`，主要修改如下：

- 项目更名为 **Linye Canvas / 灵叶画布**，Android 应用包名调整为 `com.linyecanvas.app`，版本号为 `1.0.0`；
- 更换启动图标与应用名称，并调整主题配色；
- 调整画廊标题与新建画布按钮布局；
- 将笔刷面板高度缩减至 50%，减少对画布区域的遮挡，并为笔刷库增加关闭按钮；
- 在分享菜单中新增「导出当前图层 PNG」功能；
- 调整笔刷尺寸响应曲线，增强中等尺寸与 100% 上限的差异表现；
- 新增「柳叶笔」笔刷预设及中文笔刷名称；
- 仅保留 Android 端与画布核心，移除其他平台目录及非必要发布配置。

逐文件修改说明参见 [`MODIFICATIONS.md`](MODIFICATIONS.md)，与上游的文本差异参见 [`CHANGES_FROM_UPSTREAM.patch`](CHANGES_FROM_UPSTREAM.patch)。

## 开源范围

本仓库仅包含离线画布框架源码，不包含 linye 的账号体系、云盘、社区、会员、签到、任务、活动、AI 功能、服务端代码、服务器配置或任何私有接口。

通过本仓库构建得到的仅为离线画布客户端，无法部署或还原 linye 的线上服务。

## 目录结构

```
android/        Android 工程（Kotlin + Jetpack Compose + Rust 核心）
crates/         ProCraft Rust 核心（canvas / engine / gpu / 插件宿主）
assets/         笔刷、纸纹、素材与字体
plugins/        内置插件与插件源码
pocket/         手机端界面资源
desktop/        Cargo workspace 成员，Android 构建时无需单独运行
sdk/            插件 SDK 与声明文件
tools/          插件打包等工具
docs/           与核心及插件相关的必要文档
Cargo.toml      Rust workspace 配置
Cargo.lock
MODIFICATIONS.md
CHANGES_FROM_UPSTREAM.patch
```

## 自行构建与打包

本项目仅提供源代码，不提供预编译安装包，亦不对构建结果作出任何明示或默示担保。请确认已具备以下环境后自行编译与打包：

- JDK 17
- Android SDK（`compileSdk 37`）
- Android NDK `29.0.14206865`
- Rust 工具链与 `cargo-ndk`
- Python 3（用于插件打包脚本）

在 `android/` 目录下执行 Release 构建：

```bash
cd android
./gradlew :app:assembleFullRelease -Pprocraft.abis=arm64-v8a
```

调试构建：

```bash
./gradlew :app:assembleFullDebug
```

### 发布签名

发布签名信息通过环境变量传入，请勿将密钥库、密码等敏感信息提交至仓库：

```bash
export PROCRAFT_KEYSTORE=/path/to/your-release.jks
export PROCRAFT_KEYSTORE_PASSWORD='your-store-password'
export PROCRAFT_KEY_ALIAS='your-key-alias'
export PROCRAFT_KEY_PASSWORD='your-key-password'
```

未配置签名时，Release 构建将使用调试密钥签名；如仅需生成未签名包，可追加参数 `-Pprocraft.unsigned=true`。

### 构建风险提示

请自行核实本地开发环境、依赖版本与签名配置。因环境差异、依赖下载失败、工具链版本不匹配、签名配置错误或操作不当造成的构建失败、安装异常及其他后果，均由使用者自行承担。

## 许可证与致谢

本项目基于 ProCraft 修改，遵循上游的 **MIT OR Apache-2.0** 双许可证。原始版权声明、许可证文本及第三方组件授权文件均予以保留：

- `LICENSE-MIT` / `LICENSE-APACHE`
- `NOTICE`
- `ATTRIBUTION.md`
- 第三方字体、图标与素材授权文件保留于 `android/app/src/main/assets/` 对应目录

上游项目：[bearcraft-studios/procraft](https://github.com/bearcraft-studios/procraft)

如基于本项目源码或编译产物进行再分发，请遵守 MIT OR Apache-2.0 许可要求，保留原始版权声明、`NOTICE` 及第三方授权文件，并明确标注与 linye 官方版本的差异。