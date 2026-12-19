# Contributing to VibeLab Starter

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · [Русский](README.ru.md)

## Find the right entry point

- Start in [Main.kt](app/src/main/kotlin/io/github/boulea7/vibelabstarter/Main.kt) for the main window, inspector and companion. Keep shared state in [HelloStarterController](app/src/main/kotlin/io/github/boulea7/vibelabstarter/state/HelloStarterController.kt). Update both languages in [StarterStrings](app/src/main/kotlin/io/github/boulea7/vibelabstarter/i18n/StarterStrings.kt).
- For a platform rule change, cite the source and date in [the rulebook](docs/VIBELAB_RULES.md). Compare [the JSON rules](tools/vibelab_rules.json) with [the checker](tools/vibelab_check.py) and add a regression case in [test_vibelab_check.py](tools/test_vibelab_check.py). Distinguish a local safeguard from a confirmed platform requirement.
- For graphics, see [the artwork guide](store/README.md). Keep the [font license](tools/fonts/NotoSansSC-OFL.txt) with the bundled font. Update all five README files when a documented command changes.

## Reproduce the checks

From the repository root, use JDK 17, Android SDK 35, Build Tools 35.0.0 and Python 3.12 as in [CI](.github/workflows/ci.yml).

```sh
python3 -m venv .venv
.venv/bin/python -m pip install pillow pyyaml
.venv/bin/python -I -m unittest discover -s tools
./gradlew testDebugUnitTest
./gradlew assembleRelease
.venv/bin/python tools/vibelab_check.py --apk app/build/outputs/apk/release/app-release-unsigned.apk
git diff --check
```

Inspect any skips and warnings. The ordinary JVM tests write images under `app/build/store-screens`. Use `./gradlew :app:recordStoreScreens` only to refresh tracked previews in `store/screens/`. Review the image diff before regenerating posters.

For UI changes, test the shared counter, Back handling, language switch and persisted transparency on a headset. Check 60 dp targets and spacing, and verify that hovering alone does not trigger haptics. JVM previews cannot verify spatial positioning, audio or controller feedback.

## Open a pull request

Explain the behavior change, list checks and warnings, and distinguish headset results from JVM renders. Include before and after images for visual changes. Leave personal package names, submission details, signing files, local SDK paths and build output out of the patch. Keep the default release unsigned and the Gradle wrapper tracked.
