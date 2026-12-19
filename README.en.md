# VibeLab Starter · Hello Space

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · [Русский](README.ru.md)

Build an Android app that keeps a greeting counter in sync across two independent PICO Spatial Compose windows. Based on the team's `pico-space-pro-kit/examples/spatial-compose-kotlin`, Hello Space includes tools to generate store artwork, prepare a submission and check the release APK.

![Hello Space · Compose / JVM](store/screens/real-hello-en.png)

Kotlin 2.1.20 · PICO Spatial SDK BOM 6.3.4 · Gradle 8.13 · AGP 8.13.2 · Android API 32+ · `arm64-v8a`

## Try it on a headset

Fork the repository and replace `YOUR_ACCOUNT` with your GitHub username. Use JDK 17, Android SDK 35 and Build Tools 35.0.0. Connect a PICO headset with debugging authorized. If Gradle cannot locate the SDK, set `ANDROID_HOME` or open the project once in Android Studio.

```sh
git clone https://github.com/YOUR_ACCOUNT/vibelab-starter.git
cd vibelab-starter
./gradlew assembleDebug
./gradlew installDebug
```

The app starts in Simplified Chinese. Switch to English at the bottom, choose **Windows → Open second window**, then add a greeting on **Hello**. The second window should show the new count. Open the right inspector and press Back to dismiss it. Enable reduced transparency on **Craft** and relaunch to check that the setting persists.

[Main.kt](app/src/main/kotlin/io/github/boulea7/vibelabstarter/Main.kt) → `HelloSpaceCompanion` + `Subwindow` → [HelloStarterController.kt](app/src/main/kotlin/io/github/boulea7/vibelabstarter/state/HelloStarterController.kt) · [SpatialTokens.kt](app/src/main/kotlin/io/github/boulea7/vibelabstarter/tokens/SpatialTokens.kt) (60 dp)

## Make the app your own

Choose a unique package ID before the first submission. It becomes permanent. Replace the sample ID in both commands. The first previews changes. The second moves the main source tree and rewrites references in code, configuration and documentation.

```sh
python3 tools/rename_package.py io.github.mystudio.orbit --dry-run
python3 tools/rename_package.py io.github.mystudio.orbit
```

Update `app_name` in all three `app/src/main/res/values*/strings.xml` files. Edit the name, slogan, description, release notes and repository URL in [vibelab.yaml](vibelab.yaml). Remove the contest line unless entering. Users see `build.ai_tool` and `build.ai_model`, so replace the defaults with what you used. List at least one tested value in `build.features`.

## Refresh the store artwork

Replace `store/source/icon-source-1024.png` with a transparent 1024×1024 PNG and change the titles below. The icon tool creates three R1001 layers and SDF masks. Re-render the JVM screenshots after UI changes to avoid reusing template screens. The poster tool can fall back to a labelled mock if screens are missing. Pass `--screenshot store/source/capture.png` to use your own headset capture.

```sh
python3 -m venv .venv
.venv/bin/python -m pip install pillow
.venv/bin/python tools/make_icon.py
./gradlew :app:recordStoreScreens
.venv/bin/python tools/make_poster.py --title "星轨" --title-en "Orbit"
```

[Artwork guide](store/README.md) · [1024×1024](store/icon-1024.jpg) · [2560×1440](store/poster-2560x1440.jpg) · [detail-1.jpg](store/detail-1.jpg)

## Check the APK and submit

The cloud signs the release. Use `-Pvibelab.localDebugSigning=true` only to install a debug-signed release locally. Without an explicit path the checker skips APK checks if it finds no build. Look for `FAIL 0` and review every `WARN`, especially missing `zipalign` and placeholder AI fields.

```sh
./gradlew assembleRelease
python3 -I tools/vibelab_check.py --apk app/build/outputs/apk/release/app-release-unsigned.apk
```

[CI](.github/workflows/ci.yml) · `zipalign -c -P 16` · ELF `p_align >= 0x4000` (16 KB)

Commit and push your changes. Copy the full 40-character SHA from `git rev-parse HEAD`. In [Vibe Lab](https://developer-cn.picoxr.com/vibelab/myapp), choose **Android Spatial**, enter the GitHub URL and SHA, and upload the JPGs from `store/`. For private repositories, first add the platform's **PICO Vibe Lab** read-only deploy key. The manifest also works with `@picoxr/pico-release-cli-cn` on Node ≥ 20.

[Rules in Chinese · 2026-12-04](docs/VIBELAB_RULES.md) · [JSON](tools/vibelab_rules.json) · [vibelab-publish](skills/vibelab-publish/SKILL.md)

## Contributing and licenses

[Contributing](CONTRIBUTING.md) · [MIT](LICENSE) © 2026 Boulea7 · [Noto Sans SC](tools/fonts/README.md) ([SIL OFL 1.1](tools/fonts/NotoSansSC-OFL.txt))
