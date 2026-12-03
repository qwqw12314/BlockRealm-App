# 方块世界 · Block Realm 安卓打包工程

这是网页体素小游戏的独立应用工程，和旧仓库 `MCUR` 分开存放。

## 文件

- `index.html`：游戏完整源码，单文件 HTML + 原生 JavaScript + Three.js
- `appIcon.png`：512×512 应用图标
- `appConfig.xlt`：纯键值配置（应用名称、包名、入口、图标、全屏等）
- `three.min.js`：本地打包的 Three.js 引擎，避免启动时访问外网 CDN
- `android/`：原生 WebView 安卓工程
- `app-release.apk`：构建生成的调试签名安装包

## 打包方式

在手机端网页转应用工具（如 WebCat）中导入本文件夹：

1. 入口文件选择 `index.html`
2. 应用图标使用 `appIcon.png`
3. 包名使用 `com.milmi.blockrealm`
4. 保持屏幕常亮；全屏开关保持关闭，避免部分 WebView 全屏启动闪退

## 安卓工程

在 `android/` 目录执行 `gradle assembleDebug`，输出位于 `app/build/outputs/apk/debug/app-debug.apk`。

## 说明

- 引擎 Three.js 已本地打包；`offlineMode=true`，不依赖外网即可启动。
- 贴图、界面和玩法资源均为原创像素风格，未使用 Minecraft / 网易官方贴图、音效、字体或商标素材。
