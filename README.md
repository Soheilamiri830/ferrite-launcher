# Ferrite Launcher

A modular Android launcher for **Minecraft: Java Edition** with primary focus on **Horizon / Starling** (Minecraft rewritten in Rust) and pluggable adapters for additional Rust clients (**Torch Client**, **PommeMC**) as well as classic **Java Edition (JVM)** profiles.

> **Important:** No copyrighted Minecraft assets, game binaries, or prebuilt third-party runtimes are bundled in this repository. Official version metadata, client JARs, and resource objects are fetched directly from Mojang endpoints and verified via SHA-1 hashes.

## Key Features

- **Horizon / Starling Primary Engine (`HorizonStarlingEngine`)**
  - Detects device CPU ABI (`arm64-v8a` / `x86_64` primary, `armeabi-v7a` experimental warning)
  - Vulkan / OpenGL ES 3.0 backend selector and touch control layout presets
  - Detects either an installed companion APK (`com.starling.client`, `dev.horizon.android`, or custom override) or local native libraries (`libhorizon_android.so`, `libstarling.so`, `libhorizon.so`)
- **Modular Multi-Engine Architecture (`core/engine`)**
  - `EngineProvider` interface + `EngineRegistry`
  - Built-in adapters for:
    - **Horizon / Starling** (`PRIMARY`)
    - **Torch Client** (`ADAPTER_READY`)
    - **PommeMC** (`ADAPTER_READY`)
    - **Java Edition (JVM)** (`EXTERNAL_RUNTIME` — e.g. PojavLauncher / Zalith Launcher or local `libjvm.so`)
- **`.hmod` Package Manager (`core/mod/HmodManager.kt`)**
  - Imports `.hmod` (zip) archives from Android Storage Access Framework (SAF) or HTTPS URLs
  - Parses `horizon-mod.toml`, auto-classifies `Content`, `Wasm`, and `Native Rust` mods
  - Computes and displays SHA-256 hashes and per-profile toggles
- **Official Mojang Asset Manager (`core/assets/MojangAssetRepository.kt`)**
  - Fetches `https://piston-meta.mojang.com/mc/game/version_manifest_v2.json`
  - Downloads and verifies SHA-1 hashes for client JAR, asset index, and resource objects
  - Stores everything in shared app-private directories reused by all engines
- **Launch Plan Inspector**
  - Validates ABI, asset readiness, `.hmod` native warnings, and runtime presence before launching
  - Shows exact environment extras (`FERRITE_*`) passed to companion intents
- **GitHub Actions CI (`.github/workflows/build-apk.yml`)**
  - Builds a debug APK automatically using JDK 17 and Gradle 8.11.1 (no binary `gradle-wrapper.jar` required)

## Project Structure

```text
ferrite-launcher/
├── .github/workflows/build-apk.yml   # Automated APK build via GitHub Actions
├── gradle/libs.versions.toml         # Version catalog (AGP 8.7.3, Kotlin 2.0.21, Compose BOM)
├── settings.gradle.kts
├── build.gradle.kts
└── app/
    ├── build.gradle.kts
    └── src/main/
        ├── AndroidManifest.xml
        ├── res/                      # App strings, dark theme, adaptive vector icon
        └── java/dev/ferrite/launcher/
            ├── FerriteApplication.kt
            ├── MainActivity.kt
            ├── data/
            │   ├── model/LauncherModels.kt
            │   └── storage/{LauncherStorage,LauncherStateRepository}.kt
            ├── core/
            │   ├── engine/{EngineProvider,EngineRegistry,RuntimeProbe}.kt
            │   ├── engine/{HorizonStarlingEngine,TorchEngine,PommeMcEngine,JavaJvmEngine}.kt
            │   ├── mod/HmodManager.kt
            │   ├── assets/MojangAssetRepository.kt
            │   └── util/HashUtils.kt
            └── ui/
                ├── theme/Theme.kt
                ├── LauncherViewModel.kt
                ├── components/{LaunchPlanDialog,ProfileEditorDialog}.kt
                └── screens/{Home,Engines,Mods,Versions,Settings}Screen.kt
```

## Building the APK

### Option 1: GitHub Actions (Recommended if you don't have Android Studio locally)
1. Push this folder to a GitHub repository (`main` or `master` branch).
2. Open the **Actions** tab and wait for **Build Ferrite Launcher APK** to complete.
3. Download the `ferrite-launcher-debug-apk` artifact and install it on Android.

### Option 2: Android Studio / Local CLI
- Open the `ferrite-launcher/` folder in Android Studio (Ladybug or newer) with JDK 17 and Android SDK 35.
- Or run:
  ```bash
  gradle assembleDebug
  ```
  (Gradle 8.11.1+)

## Integrating a New Rust Minecraft Client

1. Add a new value to `EngineType` in `LauncherModels.kt`.
2. Implement `EngineProvider` in `core/engine/` (define metadata, `inspectRuntime`, `buildLaunchPlan`, and `executeLaunch`).
3. Register the provider inside `EngineRegistry`.
4. (Optional) Add any companion package name inside `<queries>` in `AndroidManifest.xml`.

## Linking Native Horizon / Starling JNI Libraries

To switch from **Companion App Intent** handoff to an **Embedded Native Runtime**:
1. Compile your Rust engine (`horizon-rust/horizon` or `starling-client/starling`) using `cargo-ndk` for `arm64-v8a` (and optionally `x86_64`).
2. Bundle the produced `.so` files in `app/src/main/jniLibs/<abi>/` or push them to `files/ferrite/runtimes/horizon/`.
3. Attach a `NativeActivity` / `SurfaceView` JNI host activity and update `HorizonStarlingEngine.executeLaunch(...)` for `LaunchMode.EMBEDDED_NATIVE`.
