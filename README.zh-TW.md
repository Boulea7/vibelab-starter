# VibeLab Starter · 你好，空間 / Hello Space

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · [Русский](README.ru.md)

用 PICO Spatial Compose 建立 Android 應用程式，讓兩個獨立視窗共用同一個計數器。Hello Space 改編自團隊的 `pico-space-pro-kit/examples/spatial-compose-kotlin`，隨附圖示與海報產生工具、送審清單和 APK 檢查工具。

![Hello Space · Compose / JVM](store/screens/real-hello-zh.png)

Kotlin 2.1.20 · PICO Spatial SDK BOM 6.3.4 · Gradle 8.13 · AGP 8.13.2 · Android API 32+ · `arm64-v8a`

## 在頭戴裝置上試用

建立 Fork 後，將 `YOUR_ACCOUNT` 換成自己的 GitHub 帳號。使用 JDK 17、Android SDK 35 和 Build Tools 35.0.0，連接已授權偵錯的 PICO 頭戴裝置。若找不到 SDK，請設定 `ANDROID_HOME` 或用 Android Studio 開啟專案。

```sh
git clone https://github.com/YOUR_ACCOUNT/vibelab-starter.git
cd vibelab-starter
./gradlew assembleDebug
./gradlew installDebug
```

啟動後在「多窗」開啟第二個視窗，回到「问候」增加計數，確認另一個視窗同步更新。開啟右側檢視窗後按返回鍵，應先關閉檢視窗。在「规格」開啟降低透明度，重新啟動後應保留設定。預設為簡體中文，可從底部切換至英文。

[Main.kt](app/src/main/kotlin/io/github/boulea7/vibelabstarter/Main.kt) → `HelloSpaceCompanion` + `Subwindow` → [HelloStarterController.kt](app/src/main/kotlin/io/github/boulea7/vibelabstarter/state/HelloStarterController.kt) · [SpatialTokens.kt](app/src/main/kotlin/io/github/boulea7/vibelabstarter/tokens/SpatialTokens.kt) (60 dp)

## 改成自己的應用程式

第一次送審前就要決定唯一的套件名稱，之後無法變更。請換掉範例 ID，先預覽再執行。指令碼會移動主程式原始碼目錄，並更新程式碼、設定及文件中的套件名稱。

```sh
python3 tools/rename_package.py io.github.mystudio.orbit --dry-run
python3 tools/rename_package.py io.github.mystudio.orbit
```

更新 `app/src/main/res/values*/strings.xml` 三份資源的 `app_name`，以及 [vibelab.yaml](vibelab.yaml) 的名稱、簡介、說明、版本資訊與儲存庫網址。若未參賽，請移除說明首行。據實填寫公開顯示的 `build.ai_tool`、`build.ai_model` 和至少一項經實機驗證的 `build.features`。

## 產生商店圖片

將 `store/source/icon-source-1024.png` 換成自己的 1024×1024 透明 PNG，並修改下方標題。工具會產生 R1001 三層圖示與 SDF 遮罩。修改介面後請重新在 JVM 上產生截圖，以免海報沿用範本畫面。缺圖時可能改用示意圖，也可加上 `--screenshot store/source/capture.png` 指定實機截圖。

```sh
python3 -m venv .venv
.venv/bin/python -m pip install pillow
.venv/bin/python tools/make_icon.py
./gradlew :app:recordStoreScreens
.venv/bin/python tools/make_poster.py --title "星轨" --title-en "Orbit"
```

[圖片規格](store/README.md) · [1024×1024](store/icon-1024.jpg) · [2560×1440](store/poster-2560x1440.jpg) · [detail-1.jpg](store/detail-1.jpg)

## 檢查與送審

雲端負責簽署。只有在本機安裝 release 版本時才加上 `-Pvibelab.localDebugSigning=true` 使用偵錯簽章。未指定路徑且找不到 APK 時，工具會略過 APK 檢查。確認 `FAIL 0` 並逐一檢視 `WARN`，尤其是 AI 欄位的預填值及缺少的 `zipalign`。

```sh
./gradlew assembleRelease
python3 -I tools/vibelab_check.py --apk app/build/outputs/apk/release/app-release-unsigned.apk
```

[CI](.github/workflows/ci.yml) · `zipalign -c -P 16` · ELF `p_align >= 0x4000` (16 KB)

提交變更並推送後，用 `git rev-parse HEAD` 取得完整的 40 位 SHA。在 [Vibe Lab](https://developer-cn.picoxr.com/vibelab/myapp) 選擇 **Android Spatial**，填入 GitHub 網址和 SHA，上傳 `store/` 的 JPG。私人儲存庫須先設定平台提供的唯讀部署公鑰 **PICO Vibe Lab**。亦可用 Node ≥ 20 和 `@picoxr/pico-release-cli-cn` 讀取清單。

[規則（簡中） · 2026-12-04](docs/VIBELAB_RULES.md) · [JSON](tools/vibelab_rules.json) · [vibelab-publish](skills/vibelab-publish/SKILL.md)

## 參與貢獻與授權

[貢獻指南](CONTRIBUTING.md) · [MIT](LICENSE) © 2026 Boulea7 · [Noto Sans SC](tools/fonts/README.md) ([SIL OFL 1.1](tools/fonts/NotoSansSC-OFL.txt))
