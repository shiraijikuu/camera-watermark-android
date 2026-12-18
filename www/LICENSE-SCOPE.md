# 授权范围与生效边界 / Licensing Scope — camera-watermark-android

Camera-WaterMark Android（Capacitor 8 + WebView 内核）的授权范围说明。

> 分发副本说明：本文件随 `www/` Web 资源分发；下列仓库路径以仓库根目录为准。在本分发目录内，MIT 模板数据位于 `templates/`（即根仓 `www/templates/`）。`android/app/src/main/assets/public/` 是被 `.gitignore` 忽略的 Capacitor 本地同步副本，授权相同。

全文：

- [`LICENSE`](LICENSE)：PolyForm Noncommercial License 1.0.0（自研核心代码）
- [`LICENSE-MIT`](LICENSE-MIT)：MIT License（白名单部分与历史版本）
- [`COMMERCIAL-WORK-PERMISSION.md`](COMMERCIAL-WORK-PERMISSION.md)：商用作品额外许可
- [`NOTICE`](NOTICE)：Required Notice

版权主体：`Copyright (c) 2026 Shiraijikuu and OpenAI Codex`。

## 1. 生效版本与 Commit 边界

- **历史 MIT 范围**：迁移提交之前的全部提交、Tag（`v3.0`、`v3.0-build12` 等）与已发布 APK/Release 继续按 MIT 授权；不重写历史、不删除旧 Release/Tag。
- **新生效范围**：迁移提交（hash 确认文本并提交后补登）起的自研代码适用 PolyForm Noncommercial License 1.0.0 + 商用作品额外许可。
- 本地迁移前基线：`0015fdc92492df97e8e14da5c09c598e207e25c0`。2026-12-18 已通过临时 SOCKS 代理 fetch，确认远端 `origin/main` 为 `de630b9`（build17–20，仅更新 `update.json` 等发布通道内容）；本地已快进到 `de630b9`，无本地独有提交。快进前的工作区改动（`versionCode 20`、`www/sw.js` 缓存版本、内核、许可与模板文件）已通过补丁备份与 stash/pop 保留，未强推、未覆盖远端历史；这些发布 WIP 与许可提交的分组仍需在正式提交时确认。
- 新许可自包含迁移提交的下一个 Android 发布版本起在 Release 说明中注明。

## 2. 授权范围（精确路径）

### 2.1 PolyForm Noncommercial 1.0.0：自研代码

- `www/` 下的 Web 内核与资源（`www/index.html`、`www/sw.js`、`www/manifest.json` 等）；
- `capacitor.config.json`、`update.json` 等配置与发布脚本；
- `package.json` / `package-lock.json` 中本项目自身的许可证元数据（`"license": "PolyForm-Noncommercial-1.0.0"`）。

`android/` 原生工程中由 Android/Gradle/Capacitor 生成的文件与包装器（如 `gradlew`、`gradlew.bat`）保留其原始许可头（Apache-2.0 等）；`android/app/build.gradle` 等工程配置的既有未提交改动不属于本次许可修改，本次不改动其业务配置。

### 2.2 素材与 MIT 白名单

- `www/presets/`（Git 跟踪 36 个文件：26 个 `*_w.png` 与 10 个 `.gif`）为第三方相机/手机品牌标识素材，商标与版权归各权利人，按第 3 节处理。
- `www/icons/`、`cwm.ico` 为本项目自有标识，商标权保留。
- `www/templates/`（`frames.js`、`text-presets.js`、`README.md`、`LICENSE`）为 Git 跟踪的自有内置模板**数据**目录，按 MIT 授权；模板渲染与交互逻辑仍在 `www/index.html`，适用 PolyForm NC 1.0.0。`android/app/src/main/assets/public/templates/` 是 Capacitor 同步的本地构建副本（该 `assets/public/` 路径被 `.gitignore` 忽略，不由本 Git 仓直接分发），授权相同。
- DLC 素材在独立仓库 `camera-watermark-dlc-assets`（MIT + DJI 上游 MIT）。后续新增官方模板包目录将以精确 glob 追加到 MIT 范围。

### 2.3 第三方代码与依赖

- `www/index.html` 内联的 JSZip、pako 等库保留文件内原始 MIT/双许可版权块，不得删除。
- Capacitor 及 npm 依赖许可以 `package-lock.json` 与各依赖 LICENSE 为准。
- Gradle Wrapper 为 Apache-2.0；AndroidX/Capacitor 原生依赖按各自许可。

## 3. 商标

品牌名称与图形仅用于 EXIF 识别、兼容性说明、摄影署名或用户自选水印；本文件不授予任何商标权，不代表权利人赞助或背书。

## 4. 商用作品许可

按《[COMMERCIAL-WORK-PERMISSION.md](COMMERCIAL-WORK-PERMISSION.md)》，用户使用本 App 制作并交付商业摄影作品、自媒体内容等不受新增核心代码许可限制；但软件核心代码本身的商业再分发、SaaS/代处理、嵌入式商业集成需另行书面授权。

## 5. 关于页与打包

- “关于”弹窗许可行（`www/index.html` 内 `aboutHTML()`）已同步更新。
- Android 不使用 NSIS 式安装许可页；许可文本随仓库与 `www/` 资源分发，关于页提供许可类型说明。
- 2026-12-18 已用无头 Edge/CDP 加载 `www/index.html`，确认模板数据初始化、文字预设套用与画框切换无 JS 异常；未执行 Gradle/APK 构建与发布。
- 不修改水印、EXIF、相册导出、更新等业务逻辑。
