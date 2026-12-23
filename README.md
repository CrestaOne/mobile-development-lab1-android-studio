# Лабораторная работа 1. Знакомство с Android Studio

Дисциплина: «Разработка мобильных приложений»  
Учебное заведение: Кемеровский государственный университет (КемГУ)  
Выполнил: Вовк Глеб Алексеевич, группа ПИз-241  
Год: 2026

## Требование к версии Android

Минимальная версия Android для всех трёх приложений: 8.0 (API 26) или выше.
В каждом файле `app/build.gradle.kts` установлено `minSdk = 26`.

Приложения собраны с `compileSdk = 37` и `targetSdk = 34`. Проверка на эмуляторе
выполнена на Android 8.0 (API 26), поэтому требование минимальной версии
подтверждено фактическим запуском.

## Состав репозитория

| Папка | Название приложения | Назначение |
|---|---|---|
| `FirstApp/` | First App | Первое приложение из шаблона Empty Activity с текстом `Hello World!` |
| `LinearLayout/` | LinearLayout | Вертикальная линейная компоновка и три компонента `TextView` |
| `Components/` | Components | Компоненты `EditText`, `ImageView` и `Button` в `LinearLayout` |

В каждой папке находится самостоятельный проект Android Studio:

```text
FirstApp/
├── app/
│   ├── build.gradle.kts
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/example/firstapp/MainActivity.kt
│       └── res/layout/activity_main.xml
│       └── res/values/strings.xml
│       └── res/values/themes.xml
├── build.gradle.kts
├── gradle.properties
├── gradle/wrapper/
├── gradlew
├── gradlew.bat
└── settings.gradle.kts
```

Аналогичная структура у проектов `LinearLayout` и `Components`.

## Что сделано

### 1. First App

Создан проект с одной активностью `MainActivity`. В `activity_main.xml`
расположен `TextView` с текстом `@string/hello_world` (`Hello World!`),
выровненный по центру. В теме приложения задан фиолетовый цвет верхней панели.

### 2. LinearLayout

В `activity_main.xml` используется вертикальный `LinearLayout`. В нём три
`TextView`:

1. Первый содержит жёстко заданную в разметке строку
   `Вовк Глеб Алексеевич ПИз-241`.
2. Второй содержит жёстко заданное в разметке стихотворение:

   ```text
   Если б мишки были пчелами,
   То они бы нипочём
   Никогда и не подумали
   Так высоко строить дом!
   ```

3. Третий выводит английский перевод из строкового ресурса
   `poem_english` в файле `app/src/main/res/values/strings.xml`:

   ```text
   If bears were bees
   Then they would not care
   Never thought
   Building a house so high!
   ```

### 3. Components

В вертикальном `LinearLayout` размещены:

- `EditText` с текстом по умолчанию `@string/student_name_group`
  (`Вовк Глеб Алексеевич ПИз-241`). Строка хранится в
  `res/values/strings.xml`, а не в разметке.
- `ImageView` с системной иконкой приложения по умолчанию
  `@android:drawable/sym_def_app_icon`.
- `Button` с текстом `@string/ok` (`ОК`), фиолетовым фоном и белой надписью.

## Сборка и запуск

Проект можно открыть в Android Studio: File -> Open -> выбрать папку
`FirstApp`, `LinearLayout` или `Components`. Версия Android Studio:
AI-261.26222.65.2614.16379836. Android Gradle Plugin 9.5.3, Gradle 9.9.4.

Сборка из командной строки Windows:

```powershell
cd FirstApp
.\gradlew.bat assembleDebug
```

Linux / macOS:

```bash
cd FirstApp
bash ./gradlew assembleDebug
```

Готовый отладочный APK появляется в
`app/build/outputs/apk/debug/app-debug.apk`. Для других проектов достаточно
заменить имя папки на `LinearLayout` или `Components`.

## Проверка

Для всех трёх проектов выполнена команда `assembleDebug`:

```text
FirstApp:     BUILD SUCCESSFUL
LinearLayout: BUILD SUCCESSFUL
Components:   BUILD SUCCESSFUL
```

По данным `aapt2 dump badging`, у всех APK:

```text
minSdkVersion: 26
targetSdkVersion: 34
compileSdkVersion: 37
```

Приложения установлены на эмулятор Pixel 2 с Android 8.0 (API 26),
устройство имеет размер экрана 1080x1920. Все три активность успешно
запущены:

- `com.example.firstapp/.MainActivity`
- `com.example.linearlayout/.MainActivity`
- `com.example.components/.MainActivity`

### Скриншоты с эмулятора

| First App | LinearLayout | Components |
|---|---|---|
| <img src="docs/screenshots/FirstApp.png" width="240" alt="First App"> | <img src="docs/screenshots/LinearLayout.png" width="240" alt="LinearLayout"> | <img src="docs/screenshots/Components.png" width="240" alt="Components"> |

