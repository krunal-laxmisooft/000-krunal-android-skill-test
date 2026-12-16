---
name: android-app-generator
description: Generate or extend a buildable native Android application from an app name, package ID, and requirements prompt. Use when asked to scaffold or implement an Android app.
---

# Android App Generator

## Inputs
- `APP_NAME`: user-visible application name.
- `PACKAGE_ID`: Android application ID, e.g. `com.example.notes`.
- `APP_PROMPT`: features, screens, design, integrations and constraints.

Ask for missing required inputs. Validate package ID: at least two dot-separated segments, each starting with a letter and containing only ASCII letters, digits or underscores; reject Kotlin/Java reserved words in source package segments. Prefer lowercase. Never silently change the requested ID.

## Execution rules
1. Inspect the working directory, existing project, repository instructions, JDK, Android SDK and Gradle tooling. Preserve unrelated files and user changes. Do not overwrite an existing app without approval.
2. Translate the prompt into screens, navigation, data models, acceptance criteria and required permissions. Make reasonable reversible assumptions and report them. Ask about essential ambiguities only.
3. Default to Kotlin, Jetpack Compose, Material 3, single Activity, Navigation Compose, ViewModel, coroutines and StateFlow. Use layered MVVM with repository interfaces and domain use cases where complexity warrants them. Prefer manual dependency injection for small apps; use Hilt when justified. Use Room for structured local data, DataStore for preferences, and a network client only when needed.
4. Choose mutually compatible stable Android Gradle Plugin, Kotlin, Compose, Gradle and JDK versions using available official documentation or installed tooling. Pin versions in a version catalog. Use an appropriate installed compile SDK and target SDK; default min SDK 24 unless requirements differ. Do not claim current Play compliance without verification.
5. Create actual project files in the working directory, not merely code snippets. Use the package ID for namespace, applicationId and Kotlin source path in new projects. Set the app label from APP_NAME in string resources.

## Project layout

```text
<project>/
  settings.gradle.kts
  build.gradle.kts
  gradle.properties
  gradle/libs.versions.toml
  gradle/wrapper/gradle-wrapper.properties
  gradle/wrapper/gradle-wrapper.jar
  gradlew
  gradlew.bat
  .gitignore
  README.md
  app/
    build.gradle.kts
    proguard-rules.pro
    src/main/
      AndroidManifest.xml
      java/<package/path>/
        MainActivity.kt
        navigation/
        ui/theme/
        ui/screens/
        ui/components/
        data/local/
        data/remote/
        data/repository/
        domain/model/
        domain/repository/
        domain/usecase/
        di/
      res/values/strings.xml
      res/values/themes.xml
      res/drawable/
    src/test/java/<package/path>/
    src/androidTest/java/<package/path>/
```

Create only directories and dependencies actually needed. Generate the Gradle wrapper using trusted Gradle tooling; never fabricate its binary JAR. Include required launcher resources and manifest declarations. Do not commit local.properties, signing keys, credentials, build outputs or machine-specific paths.

## Implementation
- Implement every requested screen and feature end to end where possible; do not leave silent TODOs, dead buttons or fake success messages.
- Use immutable UI state, unidirectional data flow, lifecycle-aware state collection, and explicit loading, empty, error and success states where relevant.
- Support light/dark themes, accessible labels, scalable text, appropriate touch targets and system insets. Keep UI strings in resources.
- Request only necessary permissions, at runtime where required. Handle denial. Avoid logging personal information. Never embed secrets; document configuration and use safe local examples. Do not invent backend endpoints or credentials. Clearly label mock implementations and missing integrations.
- Add focused unit tests for business logic and state, and UI/instrumentation tests for critical flows where practical.

## Build and verification
Run available commands from the project root (use `gradlew.bat` on Windows):

```sh
./gradlew :app:assembleDebug
./gradlew :app:testDebugUnitTest
./gradlew :app:lintDebug
# With an available emulator or device:
./gradlew :app:connectedDebugAndroidTest
```

Fix actionable failures and rerun. Do not claim a build or test passed unless it actually ran successfully. If SDK, network, wrapper or device is unavailable, report the exact blocker and commands to run locally. A successful debug build normally produces `app/build/outputs/apk/debug/app-debug.apk`. Verify existence before reporting it. Do not sign a release, publish, push or deploy without explicit authorization.

## Final deliverables
- Complete Android source project and README with setup, architecture, configuration and build instructions.
- Summary of implemented features, assumptions, remaining gaps and changed files.
- Actual build/test/lint results and APK path if verified.
- Instructions to open the project in Android Studio and run on a device.
