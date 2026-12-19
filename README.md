# VibeLab Starter · 你好，空间 / Hello Space

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · [Русский](README.ru.md)

用 PICO Spatial Compose 做一个在两个独立窗口间同步计数的 Android 应用。Hello Space 源自团队的 `pico-space-pro-kit/examples/spatial-compose-kotlin`，附带图标与海报生成工具、提交清单和 APK 校验器。

![Hello Space · Compose / JVM](store/screens/real-hello-zh.png)

Kotlin 2.1.20 · PICO Spatial SDK BOM 6.3.4 · Gradle 8.13 · AGP 8.13.2 · Android API 32+ · `arm64-v8a`

## 在头显上体验

Fork 后把 `YOUR_ACCOUNT` 换成自己的 GitHub 用户名。使用 JDK 17、Android SDK 35 和 Build Tools 35.0.0，连接已授权调试的 PICO 头显。若提示找不到 SDK，请设置 `ANDROID_HOME` 或用 Android Studio 打开工程。

```sh
git clone https://github.com/YOUR_ACCOUNT/vibelab-starter.git
cd vibelab-starter
./gradlew assembleDebug
./gradlew installDebug
```

启动后在「多窗」打开第二窗口，回到「问候」增加计数，确认另一个窗口同步变化。打开右侧检视窗后按返回，应先关闭检视窗。在「规格」开启减少透明度，重启后应保留选择。默认简体中文，底部可切换英文。

[Main.kt](app/src/main/kotlin/io/github/boulea7/vibelabstarter/Main.kt) → `HelloSpaceCompanion` + `Subwindow` → [HelloStarterController.kt](app/src/main/kotlin/io/github/boulea7/vibelabstarter/state/HelloStarterController.kt) · [SpatialTokens.kt](app/src/main/kotlin/io/github/boulea7/vibelabstarter/tokens/SpatialTokens.kt) (60 dp)

## 改成自己的应用

首次提交前确定唯一包名，之后不能更改。把示例 ID 换成自己的值，先预览再执行。脚本移动主源码目录，并改写代码、配置与文档中的包名。

```sh
python3 tools/rename_package.py io.github.mystudio.orbit --dry-run
python3 tools/rename_package.py io.github.mystudio.orbit
```

更新 `app/src/main/res/values*/strings.xml` 三份资源的 `app_name` 和 [vibelab.yaml](vibelab.yaml) 的名称、简介、描述、版本说明及仓库地址。非参赛作品删除描述首行。按实际情况填写公开展示的 `build.ai_tool`、`build.ai_model` 及至少一项真机验证的 `build.features`。

## 生成商店图片

用自己的 1024×1024 透明 PNG 替换 `store/source/icon-source-1024.png`，修改下方标题。脚本生成 R1001 三层图标与 SDF 遮罩。改 UI 后重新渲染 JVM 截图，否则海报可能沿用模板画面。缺图时可能回退到示意图，也可传入 `--screenshot store/source/capture.png` 使用头显截图。

```sh
python3 -m venv .venv
.venv/bin/python -m pip install pillow
.venv/bin/python tools/make_icon.py
./gradlew :app:recordStoreScreens
.venv/bin/python tools/make_poster.py --title "星轨" --title-en "Orbit"
```

[图片规格](store/README.md) · [1024×1024](store/icon-1024.jpg) · [2560×1440](store/poster-2560x1440.jpg) · [detail-1.jpg](store/detail-1.jpg)

## 验证与提交

云端负责签名。只有本地安装 release 时才加 `-Pvibelab.localDebugSigning=true` 使用调试签名。裸跑校验器找不到 APK 会跳过相应检查，显式传入路径能避免漏检。确认 `FAIL 0` 并复核所有 `WARN`，尤其是 AI 占位值和缺失的 `zipalign`。

```sh
./gradlew assembleRelease
python3 -I tools/vibelab_check.py --apk app/build/outputs/apk/release/app-release-unsigned.apk
```

[CI](.github/workflows/ci.yml) · `zipalign -c -P 16` · ELF `p_align >= 0x4000` (16 KB)

提交并推送修改后，用 `git rev-parse HEAD` 获取完整 40 位 SHA。在 [Vibe Lab](https://developer-cn.picoxr.com/vibelab/myapp) 选择 **Android Spatial**，填写 GitHub 地址和 SHA，上传 `store/` 中的 JPG。私有仓库先配置平台提供的只读部署公钥 **PICO Vibe Lab**。也可用 Node ≥ 20 和 `@picoxr/pico-release-cli-cn` 读取清单。

[规则（中文） · 2026-12-04](docs/VIBELAB_RULES.md) · [JSON](tools/vibelab_rules.json) · [vibelab-publish](skills/vibelab-publish/SKILL.md)

使用 CLI 时可执行 `npm install -g @picoxr/pico-release-cli-cn@latest --registry https://registry.npmjs.org`。创建草稿、上传和提交审核的区别见[规则文档](docs/VIBELAB_RULES.md)。提交前请按第 10 节复核当期要求。

### 历史赛事说明（PICO Space Program 2026 中国区）

- 报名与交件截止 **2026-12-19 09:00（UTC+8）**；赛事设**三条赛道**：Spatial 空间应用创作、Unity 空间应用创作、沉浸内容创作（官方规则 PDF（2026-12-04 核对））；“Android 空间应用（Kotlin Compose）”是规则定义的**四种作品类型**之一。
- 评分六维中“交互体验”明确要求**多窗口是基本要求**；开源、可被二次开发有额外加分——本模板即为此设计。
- 团队既定口径要求参赛作品在 `app.description` 首行加 `【PICO Space Program 参赛作品】`（本模板默认已加；该前缀在抓取的赛规 PDF/首页静态文本中未逐字检出，提交前请按当期表单/FAQ 复核，不参赛则删除该行）。
- 赛规另需 1024×1024 方形 JPG 海报（`store/square-poster-1024.jpg` 已由 `make_poster.py` 生成）。

---

## 目录结构

```
vibelab-starter/
├── .github/workflows/ci.yml        # JDK17 + assembleRelease + vibelab_check + APK artifact
├── app/                            # 单一 Application module
│   ├── build.gradle.kts            # SDK 35/32、arm64-v8a、16KB packaging、可选本地 debug 签名
│   └── src/main/
│       ├── AndroidManifest.xml      # Spatial Application/Activity、R1001 数组、实验 API meta-data
│       ├── assets/audio/           # 空间提示音 wav
│       ├── kotlin/io/github/boulea7/vibelabstarter/
│       │   ├── Main.kt             # mainApp：主窗口 + 第二 WindowContainer + 全部 UI
│       │   ├── i18n/StarterStrings.kt   # 中/英文案（默认中文）
│       │   ├── state/HelloStarterController.kt
│       │   ├── tokens/SpatialTokens.kt  # 颜色/字号/60dp 几何/玻璃修饰符
│       │   ├── spatial/             # 触觉反馈与空间音效
│       │   └── platform/           # SpatialApplication + OnBackInvoked LaunchActivity
│       └── res/
│           ├── drawable/icon_3d_layer_{0,1,2}.png   # R1001 三层彩色图标
│           ├── drawable/icon_3d_sdf_{0,1,2}.png     # 对应 SDF/深度掩码
│           ├── mipmap-xxxhdpi/ic_spatial_launcher.png
│           └── values{,-zh-rCN,-en}/strings.xml + values/drawables_3d.xml
├── docs/VIBELAB_RULES.md           # Vibe Lab 规则全集（按日期整理）
├── tools/
│   ├── vibelab_rules.json          # 机器可读规则表（校验器数据源）
│   ├── vibelab_check.py            # 规则校验器
│   ├── rename_package.py           # 一键改包名（仅标准库，支持 --dry-run）
│   ├── make_icon.py                # 1024 PNG -> JPG + R1001 三层 + SDF（需 Pillow）
│   ├── make_poster.py              # 2560x1440 海报/详情 + 1024 方海报（需 Pillow）
│   └── fonts/                      # 随仓分发的 Noto Sans SC（OFL 1.1）+ 许可证
├── skills/vibelab-publish/SKILL.md  # Agent 发布工作流技能（检查/物料/构建/提交边界）
├── store/                          # 提交物料（生成产物 + source/ 源图 + README）
├── gradle/wrapper/                 # Gradle 8.13 wrapper（必须随仓提交，勿删 gradle/）
├── build.gradle.kts                # 根插件声明（apply false）
├── settings.gradle.kts            # 仓库白名单 + rootProject.name + include(":app")
├── gradle/libs.versions.toml       # AGP 8.13.2 / Kotlin 2.1.20 / Spatial BOM 6.3.4
├── gradle.properties
├── gradlew / gradlew.bat
├── vibelab.yaml                    # 提交清单（含 TODO 占位，创作者必填真实信息）
├── LICENSE                         # MIT
└── README.md
```

---

## 构建与签名说明

- 云端与 CI 使用 **JDK 17**；本地 JDK 21 亦可。工程不指定 `org.gradle.java.home`，Java/Kotlin 字节码目标为 11（≤ 17 上限）。
- 依赖只来自 `google()`、`mavenCentral()`、`gradlePluginPortal()` 与 PICO SDK 的公开仓库 `https://artifact.bytedance.com/repository/Volcengine`；**没有 `mavenLocal()`、没有私有凭据源**。
- Release 默认**不配置签名**：Vibe Lab 云端用平台密钥统一签名，因此 `./gradlew assembleRelease` 在没有任何 keystore 的环境也能成功，产物为 `app/build/outputs/apk/release/app-release-unsigned.apk`。
- 仅当你想在本地把头显装上 release 包时，加 `-Pvibelab.localDebugSigning=true`，release 变体才复用 AGP 自动生成的 debug keystore 签名，产出 `app-release.apk`。该开关默认关闭，CI 与云端构建都不会设置它。
- 原生库打包 `jniLibs.useLegacyPackaging = false`（`extractNativeLibs="false"`），构建后检查 16 KB 页对齐的 arm64-v8a `.so`；校验器对 APK 按 `p_align >= 0x4000` 与 `zipalign -P 16` 检查。构建后裸跑 `python3 -I tools/vibelab_check.py` 会自动探测产物并执行（或显式 `--apk <apk>`；CI 显式传 `--apk`）。按 2026-12-04 的记录，官方文档对 Android Spatial 正文为 warn 口径，模板按 enforce 自检，见规则文档 §3.5 待复核 #4。

---

## 常见拒绝原因与本模板的对应防护（FAQ）

| 云端/审核拒绝原因 | 本模板的做法 |
| --- | --- |
| 仓库根不是 Gradle 根、一个仓多个 Application module、漏提交 `gradle/wrapper` jar 或 `gradlew` | 仓库根即工程根；仅 `:app` 一个 application 模块；wrapper 与 gradlew 全部入库 |
| Gradle 非 8.13 / AGP 非 8.13.x / 云端 JDK 非 17 / 字节码目标 > 17 | wrapper 固定 8.13；版本目录 AGP 8.13.2、Kotlin 2.1.20；CI 与文档统一 JDK 17；target 11 |
| `compile/targetSdk` 不在 {35,36} 或 `minSdk > 35` | compile/target 35、min 32 |
| 使用 `mavenLocal()`、私有/需凭据/内网仓库 | settings 仅四个公开白名单仓库 |
| 仓库含 `local.properties`、keystore、签名密码、token、`.env`、部署私钥 | `.gitignore` 列出常见敏感文件，提交前仍需检查差异。release 无签名配置；无任何密钥文件 |
| Android Spatial 配置了 release 签名且签名文件缺失导致构建失败 | 默认无 signingConfig；本地 debug 签名走显式 property 且默认关闭 |
| 包名沿用模板默认 / 与他人重复 / 首次提交后修改 | `rename_package.py` 可改包名，唯一性需自行确认；规则要求首次提交前定好 |
| 仅 32 位 ABI 或 native 库未 16KB 对齐 | `abiFilters = ["arm64-v8a"]` + `useLegacyPackaging=false` + checker ELF 检查 |
| 单文件 > 100 MB（GitHub 限制） | 最大入库文件为 17.8 MB 的 OFL 字体；APK/build 产物不入库 |
| 图标/海报/详情图尺寸、格式、体积不符；R1001 背景内切圆透明 | `make_icon.py` / `make_poster.py` 精确出图并自检；`icon_3d_layer_0.png` 内切圆 alpha=255 是校验条件（与 spatial-lint SP-PXRC-R1001 同几何） |
| 名称/简介超长、Markdown 用了白名单外语法、标签超 10 个或自定义标签超 10 字符、特性标签非法、AI 字段缺失或占位 | `vibelab.yaml` 按 schema 填写并由 `vibelab_check.py` 校验；规则文档给出长度/枚举表 |
| AI 工具/模型虚标 | yaml 中明确标注 TODO，要求按真实生产工具链填写（该字段用户可见） |
| 内容合规 / 无简体中文隐私政策 / UGC 无审核 | 模板为无 UGC、无敏感权限的纯本地演示；创作者若加入联网/UGC/数据采集，须按规则文档 §7.4 补齐隐私政策与内容检测 |
| 本地构建成功但云端失败 | 以锁定 Commit 的云端日志为准；对照 `docs/VIBELAB_RULES.md` 第 7.3 节逐条排查 |

更多细节（账号、区域、CLI 契约、状态机、赛事时间线、13 项待复核规则）见 [`docs/VIBELAB_RULES.md`](docs/VIBELAB_RULES.md)。

---

## 参与贡献与许可

[贡献指南](CONTRIBUTING.md) · [MIT](LICENSE) © 2026 Boulea7 · [Noto Sans SC](tools/fonts/README.md) ([SIL OFL 1.1](tools/fonts/NotoSansSC-OFL.txt))
