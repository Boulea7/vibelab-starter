# VibeLab Starter · 你好，空间 / Hello Space

**最小高质量的 PICO Spatial Compose 应用模板**：一个干净的白色液态玻璃 “Hello Space” 空间应用，包含主窗口与独立第二窗口的多窗口演示、中英文切换、减少透明度、60dp 人因热区，以及一整套对齐 [PICO Vibe Lab 云打包规则](docs/VIBELAB_RULES.md) 的工程、物料管线与校验器。Fork 之后，按下面的 5 分钟路径即可走到 Vibe Lab 提交。

- 技术栈：Kotlin 2.1.20 · Jetpack Compose（PICO Spatial Compose）· PICO Spatial SDK BOM 6.3.4 · Gradle wrapper 8.13 · AGP 8.13.2
- 云构建口径：**JDK 17**、`compileSdk/targetSdk = 35`、`minSdk = 32`、仅 `arm64-v8a`、16 KB ELF 页对齐
- 仓库形态：仓库根 = Gradle 根，单一 `:app` Application module，产物仅 APK，无 `mavenLocal()`，无任何签名密钥

> 规则依据与每条红线的官方来源见 [`docs/VIBELAB_RULES.md`](docs/VIBELAB_RULES.md) 与机器可读的 [`tools/vibelab_rules.json`](tools/vibelab_rules.json)（证据基准日 2026-12-04）。提交前请按文档第 10 节复核平台当期口径。

---

## 这是什么

`VibeLab Starter` 从团队已验证的 `pico-space-pro-kit/examples/spatial-compose-kotlin` 样板复制而来（未修改源仓库），并完成了模板化改造：

- **Hello Space 界面**：白色液态玻璃主窗口，三个原生 Spatial Compose 页签（问候 / 规格 / 多窗），底部 `Augment` 状态条，右侧 `Subwindow` 检视窗，以及通过 `LocalSpatialNavigator.openWindowContainer(...)` 打开的**独立第二窗口** `HelloSpaceCompanion`。所有窗口共享同一个 `HelloStarterController`，计数状态实时同步——直接对应 Space Program 评分中“多窗口是基本要求”。
- **中文默认 + English**：应用内语言状态默认简体中文，底部按钮一键切换；`res/values*` 同时提供中/英资源。
- **减少透明度**：规格页开关把所有玻璃表面切换为纯白实底，选择通过 SharedPreferences 持久化。
- **空间人因**：所有可点区域 `≥ 60dp`，相邻控件间距 `16dp`，破坏性操作间距 `24dp`，正文 `17sp` / 说明 `15sp`；选中才有触觉与空间音效反馈（悬停零震动）。
- **提交就绪**：`vibelab.yaml` 清单、`tools/make_icon.py`（一张 1024 PNG → 上传 JPG + PXRC-Package-R1001 三层 PNG + SDF 深度掩码）、`tools/make_poster.py`（2560×1440 海报/详情图/方海报，内置 OFL 中文字体）、`tools/rename_package.py`（一键改包名）、`tools/vibelab_check.py`（规则校验器）与 `.github/workflows/ci.yml`（JDK 17 + assembleRelease + 校验 + APK 产物）。

---

## 5 分钟路径：从 Fork 到 Vibe Lab 提交

1. **Fork 并克隆**：在 GitHub 上 Fork 本仓库到你的账号，然后
   ```sh
   git clone https://github.com/<你的用户名>/vibelab-starter.git
   cd vibelab-starter
   ```
2. **改包名（首次提交前必须，且之后不可再改）**：
   ```sh
   python3 tools/rename_package.py io.github.<你的用户名>.<你的应用名>
   # 先预览：加 --dry-run
   ```
   脚本会移动 `app/src/main/kotlin/...` 包目录，并重写 Gradle、Kotlin、XML、YAML、Markdown 中的全部包引用。包名不能沿用 `io.github.boulea7.vibelabstarter` 或任何 `template`/`example` 默认值。
3. **改应用名与文案**：编辑 `app/src/main/res/values/strings.xml`、`values-zh-rCN/strings.xml`、`values-en/strings.xml` 的 `app_name`，以及根目录 `vibelab.yaml` 的 `app.name / slogan / description / version.notes`（长度与 Markdown 白名单见规则文档 §5.2）。
4. **生成物料**（图片脚本需要 Pillow；`rename_package.py` 与 `vibelab_check.py` 只用 Python 标准库）。在 macOS 自带 / Homebrew / uv 管理的 Python 上，`python3 -m pip install --user pillow` 可能因 PEP 668「externally managed」被拒绝，推荐先建虚拟环境：
   ```sh
   python3 -m venv .venv && .venv/bin/pip install --quiet pillow
   # 用你自己的 1024x1024 透明 Logo 替换 store/source/icon-source-1024.png 后：
   .venv/bin/python tools/make_icon.py
   # 用头显实拍的 2560x1440 截图生成海报与详情图（不带 --screenshot 时使用内置占位 mock）：
   .venv/bin/python tools/make_poster.py --screenshot store/source/你的截图.png \
       --title "你的作品名" --title-en "Your App Name"
   ```
   也可用 `uv venv && uv pip install pillow && uv run python tools/make_icon.py`；在允许用户级安装的 Python 上仍可 `python3 -m pip install --user pillow` 后直接 `python3 tools/make_icon.py`。
   产物落在 `store/`（`icon-1024.jpg`、`poster-2560x1440.jpg`、`detail-1.jpg`、`square-poster-1024.jpg`）与 `app/src/main/res/`（R1001 三层图标、SDF、launcher）。
5. **如实填写 AI 字段**：`vibelab.yaml` 的 `build.ai_tool` 与 `build.ai_model` 在 Vibe Lab 面向用户展示，必须按你这件作品**真实的生产工具链**填写（预设：Claude Code / Codex CLI / Cursor / Trae CLI / GitHub Copilot；模型名可自定义）。同时把 `build.repo_url` 改成你的仓库地址，按真机实际能力调整 `build.features`（至少 1 项枚举）。
6. **本地构建验证**（JDK 17 或 21 均可，工程字节码目标 ≤ 17）。前置：本机有 JDK 17/21 与 Android SDK（`platforms;android-35`、`build-tools;35.0.0+`，装 Android Studio 即自带）。全新克隆后若直接构建报 `SDK location not found`，先导出 SDK 路径（macOS Android Studio 默认位置），或用 Android Studio 打开一次工程让它生成已被 `.gitignore` 忽略的 `local.properties`：
   ```sh
   export ANDROID_HOME="$HOME/Library/Android/sdk"
   ```
   ```sh
   ./gradlew assembleDebug
   ./gradlew assembleRelease          # 默认无签名配置 -> app-release-unsigned.apk，无需任何密钥
   # 想把 release 装到自己的头显上：用 debug keystore 本地签名（默认关闭，CI/云不启用）
   ./gradlew assembleRelease -Pvibelab.localDebugSigning=true
   ```
7. **跑规则校验器**：
   ```sh
   python3 -I tools/vibelab_check.py
   # 已构建出 APK 时，裸命令会自动探测 vibelab.yaml 的 build.apk_path 与
   # app/build/outputs 标准产物，追加 APK 三项检查；也可显式指定：
   python3 -I tools/vibelab_check.py --apk app/build/outputs/apk/release/app-release-unsigned.apk
   ```
   它按 `tools/vibelab_rules.json` 校验 YAML 契约、枚举勘误、物料尺寸/体积、仓库与 Gradle 静态规则、ABI 与 16KB 对齐；检测到 APK 时还会执行 `zipalign -c -P 16` 与原生库 ELF `p_align ≥ 0x4000` 强制检查（找不到 build-tools/zipalign 时该项给 WARN，ELF 解析仍由标准库完成）。
8. **提交并锁定 Commit**：
   ```sh
   git add -A && git commit -m "feat: my spatial app"
   git push origin main
   git rev-parse HEAD                 # 完整 40 位 Commit ID
   ```
9. **在 Vibe Lab 提交**：登录 <https://developer-cn.picoxr.com/vibelab/myapp> → 发布作品 → 填写信息、上传 `store/` 物料 → 提交审核时填入 GitHub 仓库 URL 与第 8 步的 40 位 SHA，技术栈选 **Android Spatial**。私有仓库需先在 GitHub `Settings → Deploy keys` 添加平台提供的、标题为 **PICO Vibe Lab** 的只读公钥。云端会拉取该 Commit 执行 JDK 17 + Gradle 8.13 打包校验，通过后进入人工审核；拒绝原因与构建日志在作品详情页可见，可直接把日志交给 AI Agent 定位。

> 也可以走 CLI 路线：`npm install -g @picoxr/pico-release-cli-cn@latest --registry https://registry.npmjs.org`（Node ≥ 20），用 `pico-release-cli-cn add / push / commit / push --wait` 完成同样流程；`vibelab.yaml` 即该 CLI 的清单文件。

### 参赛提示（PICO Space Program 2026 中国区）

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
├── docs/VIBELAB_RULES.md           # Vibe Lab 规则全集（权威人类可读依据）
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

- 云端与 CI 使用 **JDK 17**；本地 JDK 21 亦可（本模板交付时已在 Temurin 21 与 Temurin 17 下分别跑通 `assembleDebug` / `assembleRelease`）。工程不指定 `org.gradle.java.home`，Java/Kotlin 字节码目标为 11（≤ 17 上限）。
- 依赖只来自 `google()`、`mavenCentral()`、`gradlePluginPortal()` 与 PICO SDK 的公开仓库 `https://artifact.bytedance.com/repository/Volcengine`；**没有 `mavenLocal()`、没有私有凭据源**。
- Release 默认**不配置签名**：Vibe Lab 云端用平台密钥统一签名，因此 `./gradlew assembleRelease` 在没有任何 keystore 的环境也能成功，产物为 `app/build/outputs/apk/release/app-release-unsigned.apk`。
- 仅当你想在本地把头显装上 release 包时，加 `-Pvibelab.localDebugSigning=true`，release 变体才复用 AGP 自动生成的 debug keystore 签名，产出 `app-release.apk`。该开关默认关闭，CI 与云端构建都不会设置它。
- 原生库打包 `jniLibs.useLegacyPackaging = false`（`extractNativeLibs="false"`），配合 AGP 8.13 / NDK 27 产出 16 KB 页对齐的 arm64-v8a `.so`；校验器对 APK 按 `p_align >= 0x4000` 与 `zipalign -P 16` 强制检查——构建后裸跑 `python3 -I tools/vibelab_check.py` 会自动探测产物并执行（或显式 `--apk <apk>`；CI 显式传 `--apk`）。官方文档当前对 Android Spatial 正文为 warn 口径，模板按 enforce 自检，见规则文档 §3.5 待复核 #4。

---

## 常见拒绝原因与本模板的对应防护（FAQ）

| 云端/审核拒绝原因 | 本模板的做法 |
| --- | --- |
| 仓库根不是 Gradle 根、一个仓多个 Application module、漏提交 `gradle/wrapper` jar 或 `gradlew` | 仓库根即工程根；仅 `:app` 一个 application 模块；wrapper 与 gradlew 全部入库 |
| Gradle 非 8.13 / AGP 非 8.13.x / 云端 JDK 非 17 / 字节码目标 > 17 | wrapper 固定 8.13；版本目录 AGP 8.13.2、Kotlin 2.1.20；CI 与文档统一 JDK 17；target 11 |
| `compile/targetSdk` 不在 {35,36} 或 `minSdk > 35` | compile/target 35、min 32 |
| 使用 `mavenLocal()`、私有/需凭据/内网仓库 | settings 仅四个公开白名单仓库 |
| 仓库含 `local.properties`、keystore、签名密码、token、`.env`、部署私钥 | `.gitignore` 全覆盖；release 无签名配置；无任何密钥文件 |
| Android Spatial 配置了 release 签名且签名文件缺失导致构建失败 | 默认无 signingConfig；本地 debug 签名走显式 property 且默认关闭 |
| 包名沿用模板默认 / 与他人重复 / 首次提交后修改 | `rename_package.py` 强制改成你的唯一包名；规则要求首次提交前定好 |
| 仅 32 位 ABI 或 native 库未 16KB 对齐 | `abiFilters = ["arm64-v8a"]` + `useLegacyPackaging=false` + checker ELF 检查 |
| 单文件 > 100 MB（GitHub 限制） | 最大入库文件为 17.8 MB 的 OFL 字体；APK/build 产物不入库 |
| 图标/海报/详情图尺寸、格式、体积不符；R1001 背景内切圆透明 | `make_icon.py` / `make_poster.py` 精确出图并自检；`icon_3d_layer_0.png` 内切圆 alpha=255 校验通过（与 spatial-lint SP-PXRC-R1001 同几何） |
| 名称/简介超长、Markdown 用了白名单外语法、标签超 10 个或自定义标签超 10 字符、特性标签非法、AI 字段缺失或占位 | `vibelab.yaml` 按 schema 填写并由 `vibelab_check.py` 校验；README 与规则文档给出长度/枚举表 |
| AI 工具/模型虚标 | yaml 中明确标注 TODO，要求按真实生产工具链填写（该字段用户可见） |
| 内容合规 / 无简体中文隐私政策 / UGC 无审核 | 模板为无 UGC、无敏感权限的纯本地演示；创作者若加入联网/UGC/数据采集，须按规则文档 §7.4 补齐隐私政策与内容检测 |
| 本地构建成功但云端失败 | 以锁定 Commit 的云端日志为准；把拒绝日志贴给 AI Agent，对照 `docs/VIBELAB_RULES.md` 第 7.3 节逐条排查 |

更多细节（账号、区域、CLI 契约、状态机、赛事时间线、13 项待复核规则）见 [`docs/VIBELAB_RULES.md`](docs/VIBELAB_RULES.md)。

---

## 许可证与字体

- 代码与模板：[MIT](LICENSE) © 2026 Boulea7。
- `tools/fonts/NotoSansSC-VF.ttf`：Noto Sans SC 可变字体，SIL Open Font License 1.1，许可证全文见 `tools/fonts/NotoSansSC-OFL.txt`，来源与校验和见 `tools/fonts/README.md`。

---

# English

## What it is

**VibeLab Starter** is the smallest high-quality PICO Spatial Compose app template that is aligned with the [PICO Vibe Lab cloud build and submission rules](docs/VIBELAB_RULES.md). It ships a clean white liquid-glass **Hello Space** app with a main window plus an independent second window (the multi-window baseline the Space Program scores on), runtime Simplified-Chinese/English switching, a reduce-transparency switch, 60 dp gaze/pinch hit targets, and a full submission toolkit: `vibelab.yaml`, an icon pipeline (`tools/make_icon.py`: one 1024 PNG → 1024 JPG upload icon + PXRC-Package-R1001 three-layer PNGs + SDF masks), a poster pipeline (`tools/make_poster.py`: 2560×1440 poster/detail JPGs and a 1024 square contest poster with a bundled OFL font), a package renamer (`tools/rename_package.py`), a rule checker (`tools/vibelab_check.py`), and a JDK 17 CI workflow.

Toolchain: Kotlin 2.1.20, PICO Spatial SDK BOM 6.3.4, Gradle 8.13 wrapper, AGP 8.13.2; cloud JDK 17; `compileSdk/targetSdk = 35`, `minSdk = 32`; `arm64-v8a` only; 16 KB ELF alignment (`useLegacyPackaging = false`). The repository root is the Gradle root with a single `:app` module, only public Maven repositories (google / mavenCentral / gradlePluginPortal / the Volcengine PICO mirror), no `mavenLocal()`, and no signing secrets — Vibe Lab signs the release APK in the cloud.

## Five-minute path to submission

1. Fork and clone.
2. Rename the package before the first submission (immutable afterwards):
   `python3 tools/rename_package.py io.github.<you>.<app>` (add `--dry-run` to preview).
3. Set `app_name` in `app/src/main/res/values*/strings.xml` and fill `app.*` / `version.*` in `vibelab.yaml`.
4. The image scripts need Pillow (the renamer and checker are stdlib-only). On macOS/Homebrew/uv Python, `python3 -m pip install --user pillow` may be rejected by PEP 668 ("externally managed"); use a virtualenv instead: `python3 -m venv .venv && .venv/bin/pip install --quiet pillow`, then replace `store/source/icon-source-1024.png` with your 1024×1024 logo and run `.venv/bin/python tools/make_icon.py`; capture a 2560×1440 headset screenshot and run `.venv/bin/python tools/make_poster.py --screenshot <png> --title "..." --title-en "..."`. (`uv venv && uv pip install pillow && uv run python tools/make_icon.py` also works; `pip install --user` works on non-externally-managed Pythons.)
5. Fill `build.ai_tool` and `build.ai_model` truthfully — these are shown to Vibe Lab users — plus `build.repo_url` and at least one valid `build.features` enum.
6. Build: `./gradlew assembleDebug` and `./gradlew assembleRelease` (keyless unsigned output). Prerequisites: JDK 17 or 21 and an Android SDK with `platforms;android-35` and `build-tools;35.0.0+` (Android Studio provides both). On a fresh clone, if Gradle fails with `SDK location not found`, export `ANDROID_HOME="$HOME/Library/Android/sdk"` (the default macOS Android Studio path) or open the project in Android Studio once to generate the gitignored `local.properties`. For a debug-signed installable release locally only: `./gradlew assembleRelease -Pvibelab.localDebugSigning=true` (flag defaults OFF; CI/cloud never set it).
7. Run `python3 -I tools/vibelab_check.py`. Once an APK exists, the bare command auto-detects it from `vibelab.yaml`'s `build.apk_path` / the standard `app/build/outputs` locations and additionally runs `zipalign -c -P 16` and the ELF `p_align >= 0x4000` gate; pass `--apk <path>` to point at an explicit APK (CI does so).
8. Commit, push, and copy the full 40-char SHA from `git rev-parse HEAD`.
9. Open <https://developer-cn.picoxr.com/vibelab/myapp>, create the work, upload the `store/` assets, and submit with the GitHub URL + Commit SHA and tech stack **Android Spatial**. For a private repo, add the platform's read-only **PICO Vibe Lab** deploy key first.

The official CLI route (`@picoxr/pico-release-cli-cn`, Node ≥ 20) is also supported; `vibelab.yaml` is its manifest.

## Multi-window demo in the app

`mainApp` registers the default planar main container and a second planar `WindowContainer` (`HelloSpaceCompanion`). The main screen opens it with `LocalSpatialNavigator.current.openWindowContainer(SECOND_WINDOW_ID, SECOND_WINDOW_ID, Bundle())`; the companion closes itself with `closeWindowContainer(...)`. A native `Subwindow` inspector on the right demonstrates the Subwindow lifecycle and the Android 13+ back callback (controller Y/B dismisses the inspector first, then returns to the Hello tab). All surfaces observe the same `HelloStarterController`, so the greeting counter is synchronized across windows.

## Rules and rejection FAQ

The authoritative rulebook is [`docs/VIBELAB_RULES.md`](docs/VIBELAB_RULES.md) (Chinese, with official source URLs and an unverified-rules list) and [`tools/vibelab_rules.json`](tools/vibelab_rules.json). The most common cloud-build rejections — wrong repo shape, wrong Gradle/AGP/JDK/SDK versions, `mavenLocal()` or private repositories, committed `local.properties`/keystores/secrets, release signing that fails without a keystore, template package names, non-arm64 or misaligned native libraries, oversized files, and asset/text spec violations — are each prevented by a concrete setting or script in this template; see the Chinese FAQ table above for the full mapping.

## License

MIT for the template code and content (see [LICENSE](LICENSE), © 2026 Boulea7). The bundled Noto Sans SC font is under SIL OFL 1.1 (`tools/fonts/NotoSansSC-OFL.txt`).
