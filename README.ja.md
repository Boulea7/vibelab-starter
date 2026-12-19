# VibeLab Starter · Hello Space

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · [Русский](README.ru.md)

PICO Spatial Compose で、2 つの独立したウィンドウがあいさつの回数を共有する Android アプリを作れます。チームの `pico-space-pro-kit/examples/spatial-compose-kotlin` を基にした Hello Space には、ストア画像の生成ツール、申請用マニフェスト、APK 検証ツールが付属します。

![Hello Space · Compose / JVM](store/screens/real-hello-en.png)

Kotlin 2.1.20 · PICO Spatial SDK BOM 6.3.4 · Gradle 8.13 · AGP 8.13.2 · Android API 32+ · `arm64-v8a`

## ヘッドセットで試す

フォーク後、`YOUR_ACCOUNT` を自分の GitHub ユーザー名に置き換えます。JDK 17、Android SDK 35、Build Tools 35.0.0 を用意し、デバッグを許可した PICO ヘッドセットを接続します。SDK が見つからない場合は `ANDROID_HOME` を設定するか、Android Studio でプロジェクトを開いてください。

```sh
git clone https://github.com/YOUR_ACCOUNT/vibelab-starter.git
cd vibelab-starter
./gradlew assembleDebug
./gradlew installDebug
```

初期表示は簡体字中国語です。画面下部で英語に切り替え、**Windows → Open second window** を選びます。**Hello** であいさつを増やすと、もう一方の表示も更新されます。右側のインスペクターを開き、戻る操作で閉じることを確認します。**Craft** で透明度を下げ、再起動後も設定が残るか確認してください。

[Main.kt](app/src/main/kotlin/io/github/boulea7/vibelabstarter/Main.kt) → `HelloSpaceCompanion` + `Subwindow` → [HelloStarterController.kt](app/src/main/kotlin/io/github/boulea7/vibelabstarter/state/HelloStarterController.kt) · [SpatialTokens.kt](app/src/main/kotlin/io/github/boulea7/vibelabstarter/tokens/SpatialTokens.kt) (60 dp)

## 自分のアプリに変更する

初回申請後はパッケージ名を変更できません。両方のコマンドで例の ID を固有のものに置き換えます。最初に差分を確認し、次にメインのソースディレクトリを移動してコード、設定、ドキュメント内の参照を更新します。

```sh
python3 tools/rename_package.py io.github.mystudio.orbit --dry-run
python3 tools/rename_package.py io.github.mystudio.orbit
```

`app/src/main/res/values*/strings.xml` の 3 ファイルで `app_name` を更新し、[vibelab.yaml](vibelab.yaml) の名前、キャッチコピー、説明、更新内容、リポジトリ URL を編集します。コンテストに参加しない場合は説明の先頭行を削除します。公開される `build.ai_tool` と `build.ai_model` には実際に使ったものを、`build.features` には実機で確認した項目を 1 つ以上指定します。

## ストア画像を更新する

`store/source/icon-source-1024.png` を透過 PNG（1024×1024）に差し替え、下のタイトルを変更します。アイコン用ツールが R1001 の 3 層と SDF マスクを生成します。UI を変更したら JVM で画像を再生成し、古い画面がポスターに残らないようにします。画像がない場合は模式図が使われることがあります。実機の画像は `--screenshot store/source/capture.png` で指定できます。

```sh
python3 -m venv .venv
.venv/bin/python -m pip install pillow
.venv/bin/python tools/make_icon.py
./gradlew :app:recordStoreScreens
.venv/bin/python tools/make_poster.py --title "星轨" --title-en "Orbit"
```

[画像仕様](store/README.md) · [1024×1024](store/icon-1024.jpg) · [2560×1440](store/poster-2560x1440.jpg) · [detail-1.jpg](store/detail-1.jpg)

## APK の検証と申請

署名はクラウドで行います。ローカルでリリース版にデバッグ署名を付けてインストールする場合だけ `-Pvibelab.localDebugSigning=true` を追加します。パスを省略して APK が見つからない場合は APK 検査が省かれます。`FAIL 0` を確認し、`zipalign` の不足や AI 欄の仮入力などの `WARN` をすべて確認します。

```sh
./gradlew assembleRelease
python3 -I tools/vibelab_check.py --apk app/build/outputs/apk/release/app-release-unsigned.apk
```

[CI](.github/workflows/ci.yml) · `zipalign -c -P 16` · ELF `p_align >= 0x4000` (16 KB)

変更をコミットしてプッシュし、`git rev-parse HEAD` で 40 桁の SHA を取得します。[Vibe Lab](https://developer-cn.picoxr.com/vibelab/myapp) で **Android Spatial** を選び、GitHub の URL と SHA を入力して `store/` の JPG をアップロードします。非公開リポジトリには事前にプラットフォーム提供の読み取り専用デプロイキー **PICO Vibe Lab** を登録します。Node ≥ 20 と `@picoxr/pico-release-cli-cn` でもマニフェストを利用できます。

[規則（中国語） · 2026-12-04](docs/VIBELAB_RULES.md) · [JSON](tools/vibelab_rules.json) · [vibelab-publish](skills/vibelab-publish/SKILL.md)

## 開発への参加とライセンス

[貢献ガイド](CONTRIBUTING.md) · [MIT](LICENSE) © 2026 Boulea7 · [Noto Sans SC](tools/fonts/README.md) ([SIL OFL 1.1](tools/fonts/NotoSansSC-OFL.txt))
