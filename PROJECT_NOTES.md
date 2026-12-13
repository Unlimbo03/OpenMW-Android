# OpenMW Android 0.51 — Custom Build for Infinix GT 20 Pro (Mali-G610 / Dimensity 8200 Ultimate)

## Repository & Goal
- Fork: `Unlimbo03/OpenMW-Android` (from `Andiweli/OpenMW-Android`)
- Target Device: Infinix GT 20 Pro (MediaTek Dimensity 8200 Ultimate, ARM Mali-G610 MC6)
- Target Performance: Native resolution, OMWFX Shaders ON, Shadows ON, stable 60 FPS without glitches.

## Modified Files
1. `.github/workflows/build-infinix-gt20-pro.yml`
   - Automated Ubuntu 22.04 GitHub Actions workflow to compile ARM64 `libopenmw.so`, recalculate SHA-256 checksum, assemble `mainlineRelease` APK, sign with debug key, and upload artifact.
2. `source/buildscripts/build.sh`
   - Added Cortex-A78 compiler flags (`-mcpu=cortex-a78 -mtune=cortex-a78 -O3 -DNDEBUG -flto=thin`) for ARM64 builds.
3. `source/app/build.gradle`
   - Updated `verifyOpenMwPayload` so custom OMWFX shaders and Mali-tuned runtime settings pass build verification.
4. `source/app/src/main/java/ui/activity/MainActivity.kt`
   - Tuned `selectedAndroidShadowQualityProfile()` to cap shadow map resolution at `1024`/`2048` and `9-tap` PCF (replacing heavy `4096` + `64-tap` Cubic PCF).
   - Forced `"terrain shadows" to "false"` in `applyShadowSettings()` to prevent Mali bandwidth bottlenecks and shadow acne.
