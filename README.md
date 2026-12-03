# 方块世界 · Block Realm 安卓打包工程

这是网页体素小游戏的独立应用工程，和旧仓库 `MCUR` 分开存放。

## 文件

- `index.html`：游戏完整源码，单文件 HTML + 原生 JavaScript + Three.js
- `appIcon.png`：512×512 应用图标
- `appConfig.xlt`：应用名称、包名、入口、图标、全屏等打包配置

## 打包方式

在手机端网页转应用工具（如 WebCat）中导入本文件夹：

1. 入口文件选择 `index.html`
2. 应用图标使用 `appIcon.png`
3. 包名使用 `com.milmi.blockrealm`
4. 配置全屏、保持屏幕常亮后点击打包

## 说明

- 首次启动仍需联网加载 Three.js CDN；纯离线运行需要把 Three.js 下载到本地并改成本地引用。
- 贴图、界面和玩法资源均为原创像素风格，未使用 Minecraft / 网易官方贴图、音效、字体或商标素材。
- 当前云环境没有 Android SDK / Gradle，因此本仓库提供可导入打包的应用工程，不在云端直接产出 APK。
