# TVBox-Mobile-Portrait-Build

TVBox 竖屏手机版（[kertou/TVBox-mobile](https://github.com/kertou/TVBox-mobile)）GitHub Actions 自动编译仓库。

## 构建

- 推送到 `main` 或在 Actions 页面手动运行 **Build TVBox Portrait APK**。
- 工作流使用 JDK 17 + Android SDK，生成临时本地签名后执行 `./gradlew assembleRelease`。
- 产物在每次运行的 Artifacts（`TVBox-Portrait-APK`）及 Releases（`build-<run_number>`）中，包含 APK 与 SHA-256 校验文件。

## 安装提示

- APK 仅支持 arm64-v8a（64 位），Android 7.0+。
- 签名是构建时生成的本地签名，与上游官方签名不同；若已安装同包名应用，请先卸载。
- 应用不内置影视资源，安装后在「我的 → 订阅管理」添加自己的 TVBox 配置。
