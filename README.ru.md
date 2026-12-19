# VibeLab Starter · Hello Space

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · [Русский](README.ru.md)

В Hello Space два независимых окна PICO Spatial Compose показывают общий счётчик приветствий. За основу взят пример команды `pico-space-pro-kit/examples/spatial-compose-kotlin`. В комплект входят инструменты для подготовки графики, манифест для публикации и скрипт проверки APK.

![Hello Space · Compose / JVM](store/screens/real-hello-en.png)

Kotlin 2.1.20 · PICO Spatial SDK BOM 6.3.4 · Gradle 8.13 · AGP 8.13.2 · Android API 32+ · `arm64-v8a`

## Запуск на гарнитуре

Создайте форк и замените `YOUR_ACCOUNT` своим именем на GitHub. Установите JDK 17, Android SDK 35 и Build Tools 35.0.0. Подключите гарнитуру PICO и разрешите отладку. Если Gradle не видит SDK, задайте `ANDROID_HOME` или откройте проект в Android Studio.

```sh
git clone https://github.com/YOUR_ACCOUNT/vibelab-starter.git
cd vibelab-starter
./gradlew assembleDebug
./gradlew installDebug
```

По умолчанию интерфейс на упрощённом китайском. Переключитесь на английский внизу окна, выберите **Windows → Open second window** и добавьте приветствие на вкладке **Hello**. Счётчик во втором окне должен обновиться. Откройте инспектор справа и закройте его кнопкой «Назад». На вкладке **Craft** уменьшите прозрачность и проверьте, что настройка сохраняется после перезапуска.

[Main.kt](app/src/main/kotlin/io/github/boulea7/vibelabstarter/Main.kt) → `HelloSpaceCompanion` + `Subwindow` → [HelloStarterController.kt](app/src/main/kotlin/io/github/boulea7/vibelabstarter/state/HelloStarterController.kt) · [SpatialTokens.kt](app/src/main/kotlin/io/github/boulea7/vibelabstarter/tokens/SpatialTokens.kt) (60 dp)

## Настройка приложения

После первой подачи заявки имя пакета изменить нельзя. Укажите свой уникальный идентификатор в обеих командах. Первая покажет план изменений, вторая перенесёт каталог основного кода и обновит ссылки в коде, настройках и документации.

```sh
python3 tools/rename_package.py io.github.mystudio.orbit --dry-run
python3 tools/rename_package.py io.github.mystudio.orbit
```

Измените `app_name` в трёх файлах `app/src/main/res/values*/strings.xml`. В [vibelab.yaml](vibelab.yaml) обновите название, слоган, описание, примечания к версии и адрес репозитория. Уберите первую строку описания, если не участвуете в конкурсе. В публичных полях `build.ai_tool` и `build.ai_model` укажите реальные инструменты и модель. В `build.features` выберите хотя бы один вариант, проверенный на устройстве.

## Графика для магазина

Замените `store/source/icon-source-1024.png` прозрачным PNG размером 1024×1024 и измените заголовки ниже. Скрипт создаст три слоя значка R1001 и маски SDF. После правок интерфейса заново создайте снимки в JVM, иначе на постере может остаться старый экран. При отсутствии снимков возможна подстановка схемы. Для снимка с гарнитуры добавьте `--screenshot store/source/capture.png`.

```sh
python3 -m venv .venv
.venv/bin/python -m pip install pillow
.venv/bin/python tools/make_icon.py
./gradlew :app:recordStoreScreens
.venv/bin/python tools/make_poster.py --title "星轨" --title-en "Orbit"
```

[Требования к графике](store/README.md) · [1024×1024](store/icon-1024.jpg) · [2560×1440](store/poster-2560x1440.jpg) · [detail-1.jpg](store/detail-1.jpg)

## Проверка APK и отправка на модерацию

Релиз подписывается в облаке. Только для локальной установки релиза с отладочной подписью добавьте `-Pvibelab.localDebugSigning=true`. Без явного пути скрипт пропустит проверку APK, если не найдёт сборку. Убедитесь, что в отчёте указано `FAIL 0`. Разберите все `WARN`, особенно отсутствие `zipalign` и шаблонные значения полей ИИ.

```sh
./gradlew assembleRelease
python3 -I tools/vibelab_check.py --apk app/build/outputs/apk/release/app-release-unsigned.apk
```

[CI](.github/workflows/ci.yml) · `zipalign -c -P 16` · ELF `p_align >= 0x4000` (16 KB)

Создайте коммит и отправьте его на GitHub. Скопируйте все 40 символов SHA из вывода `git rev-parse HEAD`. В [Vibe Lab](https://developer-cn.picoxr.com/vibelab/myapp) выберите **Android Spatial**, укажите адрес репозитория и SHA, загрузите JPG из `store/`. Для закрытого репозитория заранее добавьте предоставленный платформой ключ развёртывания **PICO Vibe Lab** с доступом только для чтения. Манифест также поддерживает `@picoxr/pico-release-cli-cn` для Node ≥ 20.

[Правила на китайском · 2026-12-04](docs/VIBELAB_RULES.md) · [JSON](tools/vibelab_rules.json) · [vibelab-publish](skills/vibelab-publish/SKILL.md)

## Участие в разработке и лицензии

[Руководство для участников](CONTRIBUTING.md) · [MIT](LICENSE) © 2026 Boulea7 · [Noto Sans SC](tools/fonts/README.md) ([SIL OFL 1.1](tools/fonts/NotoSansSC-OFL.txt))
