# OpenMW Android 0.51 — Custom Mali / Valhall Build (`OpenMW-0.51-Mali-Valhall`)

## Repository & Goal
- **Fork:** `Unlimbo03/OpenMW-Android` (forked from `Andiweli/OpenMW-Android`)
- **Primary Test Device:** Infinix GT 20 Pro (MediaTek Dimensity 8200 Ultimate, ARM Mali-G610 MC6)
- **Supported Hardware Scope:** General ARM64 devices with ARM Mali / Valhall GPUs (from entry/mid-tier Mali-G57, G68, G77, G78 up to flagship Mali-G610, G710, G715, and Immortalis series).
- **Target Performance:** Native resolution, OMWFX Shaders ON, Shadows ON, stable 60 FPS without graphical glitches.
- **Project Note:** Personal experimental hobby fork built with AI assistance. Tested and tuned primarily for ARM Mali GPUs.

## Modified Files
1. `.github/workflows/build-infinix-gt20-pro.yml`
   - Automated Ubuntu 22.04 GitHub Actions workflow (`Build OpenMW Mali Valhall (60 FPS)`) to compile ARM64 `libopenmw.so`, extract `android_optics_051.omwfx`, recalculate SHA-256 checksum, assemble `mainlineRelease` APK, sign it, and upload `OpenMW-0.51-Mali-Valhall.apk` as an artifact.
2. `source/buildscripts/build.sh`
   - Added ARM64 Cortex-A78 & ARMv8.2-A compiler optimization flags (`-mcpu=cortex-a78 -mtune=cortex-a78 -O3 -DNDEBUG -flto=thin`) for native engine builds.
3. `source/app/build.gradle`
   - Updated `verifyOpenMwPayload` so Mali-tuned OMWFX shaders and runtime settings pass build verification.
4. `source/app/src/main/java/ui/activity/MainActivity.kt`
   - Tuned `selectedAndroidShadowQualityProfile()` to cap shadow map resolution at `1024`/`2048` and `9-tap` PCF (replacing heavy `4096` + `64-tap` Cubic PCF that bottlenecks Mali memory bandwidth).
   - Forced `"terrain shadows" to "false"` in `applyShadowSettings()` to prevent Mali bandwidth bottlenecks and shadow acne while keeping player, actor, and object shadows active.

## Community Testing & Bug Reports (Issues Tab)
If you are testing `OpenMW-0.51-Mali-Valhall` on another ARM Mali device (lower-tier or higher-tier SoC) and encounter low FPS, shader glitches, or crashes, please open an Issue and attach:
1. Your **Device Model & SoC / Mali GPU** (e.g., Dimensity 7020 / Mali-G57, Dimensity 9200 / Immortalis-G715, Exynos, etc.).
2. Your **`openmw.log`** and **`osg.log`** files (found inside your OpenMW `config/` folder) after 3–5 minutes of gameplay.
