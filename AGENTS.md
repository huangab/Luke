# AGENTS.md

## Cursor Cloud specific instructions

### Project Overview

LuKe (路客) is a native Android social/lifestyle app (package `com.hyp.luke`). There is no local backend — all server functionality uses Bmob BaaS (cloud service). The `AndroidStudyCode-master/` directory is an unrelated reference project and can be ignored.

### Environment Requirements

- **JDK 8** (`/usr/lib/jvm/java-8-openjdk-amd64`) — AGP 3.0.1 + retrolambda require Java 8.
- **Android SDK** at `/opt/android-sdk` — platform 25, build-tools 25.0.2.
- `JAVA_HOME` and `ANDROID_HOME` are configured in `~/.bashrc`.

### Build Commands

| Task | Command |
|---|---|
| Debug APK | `./gradlew assembleDebug` |
| Release APK | `./gradlew assembleRelease` (will fail on `lintVitalRelease` due to pre-existing lint errors) |
| Unit tests | `./gradlew test` |
| Lint | `./gradlew lint` (pre-existing errors cause abort; lint report at `app/build/reports/lint-results.html`) |
| Clean | `./gradlew clean` |

### Important Gotchas

- **No emulator available in Cloud VM** — this is a headless environment so you cannot run the APK on an emulator. Build verification is limited to `assembleDebug` + unit tests.
- **Signing config** — the debug signing config uses a generated keystore at `LuKe.jks` in the project root. The original Windows path (`E:/bb/LuKe.jks`) was replaced with an env-var-driven path (`LUKE_KEYSTORE` env var, falling back to `${rootProject.projectDir}/LuKe.jks`).
- **Duplicate JAR cleanup** — the older `MobCommons-2017.0321.1624.jar` and `MobTools-2017.0321.1624.jar` were removed from `app/libs/` because they conflicted with the newer versions (0412). The `BmobSMS` JAR was also cleaned to remove bundled Gson classes that conflicted with the Bmob SDK AAR.
- **Repository mirrors** — JCenter is shut down; the Aliyun public mirror (`https://maven.aliyun.com/repository/public`) is added as a fallback for old artifacts. Google Maven (`https://dl.google.com/dl/android/maven2/`) is used for AGP and support libraries.
- **AGP upgrade** — the original AGP 2.3.3 is no longer available in any public repository. The project was upgraded to AGP 3.0.1 with Gradle 4.1. The `compile` configuration (deprecated) still works but may show warnings.
- **Freeline removed** — the Alibaba Freeline incremental build plugin (0.8.7) is no longer available and was removed from the build.
