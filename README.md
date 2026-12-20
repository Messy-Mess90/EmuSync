# EmuSync

A lightweight, native Android app (Kotlin + Jetpack Compose) that automatically locates and wirelessly syncs emulator save folders back and forth between multiple Android gaming handhelds (e.g., Retroid Pocket Duo, Retroid Pocket 6, Retroid Pocket Nova, AYN Odin 2, AYN Odin 3 Portal, Anbernic RG405M) on the same Wi-Fi network — strictly on demand with **no background services**.

> **Download the latest signed APK:** [Releases → Latest `EmuSync.apk`](https://github.com/Messy-Mess90/EmuSync/releases/latest)

## Supported Emulators (Strict Same-Emulator Sync)

- **Peanuts** (Switch — `dev.nxnative.android.peanuts`, `files/saves/<TitleID>/`, automatically cleans stale `.work`/`.lock` files)
- **Eden** (Switch — `dev.eden.eden_emulator` / `dev.legacy.eden_emulator` / `org.eden.eden`, automatic 32-hex user profile UUID mapping)
- **Azahar RF** (3DS — `io.github.rfandango.azahar` / `org.azahar_emu.azahar` / `azahar.rf` / `azaharplus` / `lime3ds` + built-in storage & removable microSD `/Azahar`, `/azahar-rf`, `/citra-emu`; syncs `sdmc/Nintendo 3DS/.../title/00040000/<lowId>/data/00000001/`)
- **Dolphin** (GameCube & Wii — `org.dolphinemu.dolphinemu` / `mmjr`; syncs `GC/<Region>` GCI folders + `.raw` memory cards and per-game `Wii/title/<high>/<low>/data/`)
- **M64Plus FZ / Pro** (Nintendo 64 — `org.mupen64plusae.v3.fzurita.pro` / `org.mupen64plusae.v3.fzurita`; syncs `SramData/` cartridge saves plus `SlotSaves/` and `AutoSaves/` inside `GameData/<Game Folder>/` while leaving each handheld's `CoreConfig.cfg` untouched)

---

## First-Time Setup Guide

### 1. Install EmuSync on Each Handheld
1. Download and install the latest signed **`EmuSync.apk`** from [GitHub Releases](https://github.com/Messy-Mess90/EmuSync/releases/latest) on each Android handheld.
2. Connect both handhelds to the **same Wi-Fi network** and open EmuSync on both—they will automatically appear in each other's **Handhelds** sidebar (or connect via **Manual IP** if mDNS is blocked on your router).
3. On your first wireless update inside EmuSync, allow **Install unknown apps** when prompted—all future updates install wirelessly in one tap from the bottom-right **Check Updates** button.

### 2. Unlocking Emulator Save Folders (Peanuts, Eden, Azahar RF, Dolphin)
- **Launch each emulator at least once** so Android creates its `Android/data/<package>/files/` folder.
  - On handhelds with **Direct** access or **Shizuku** running, EmuSync automatically creates any missing saves subfolder (`saves/`, `GameData/`, `nand/user/save/0000000000000000/`) and unlocks with zero prompts (and never creates folders for emulators you don't have installed).
  - On strict Android 13–15 Scoped Storage devices without Shizuku, tap **Unlock Folder** once per emulator and tap **Use this folder** → **Allow**.
- **Azahar RF / Dolphin on a custom folder:** If your Azahar or Dolphin user data lives in a custom folder (e.g., `/storage/emulated/0/Azahar` or on a microSD card), EmuSync auto-detects common paths or lets you pick it once via **Folder**.

### 3. M64Plus FZ / Pro (Nintendo 64) Setup
By default on modern Android versions, M64Plus FZ stores saves inside its private locked app sandbox (`/data/user/0/...`), which Android blocks other apps from reading. Follow these quick steps **once on each handheld** so EmuSync can see and sync your N64 saves and save states:

1. Open **M64Plus FZ / Pro** (if a game is running, exit back to the main library screen).
2. Tap the **☰ menu** (top-left) → **Settings** → **Data**.
3. Tap **Game data storage** (or **App data location**) and switch it from **Internal** to **External**.
   - *(Note: in Android terminology, **"External"** means your handheld's **built-in shared storage** `/storage/emulated/0/`, NOT necessarily your removable microSD card. Keep it on built-in storage so EmuSync can sync saves wirelessly between handhelds without swapping SD cards.)*
4. When Android's folder picker opens at the root of your device's built-in storage (where **`USE THIS FOLDER`** is greyed out with *"To protect your privacy, choose another folder"*):
   - Tap **`CREATE NEW FOLDER`** near the top-right.
   - Name the folder **`M64PlusFZ`** and tap **OK**.
   - Tap the blue **`USE THIS FOLDER`** button at the bottom → **Allow**.
5. If M64Plus FZ asks to migrate your existing data, tap **OK / Yes**.
6. Open **EmuSync**, switch to **M64Plus FZ** (hold or tap the active emulator pill in the top bar, or press `L1` / `R1`), and tap **Rescan** (or press `Y`). Your N64 cartridge saves (`SramData/`) and save states (`SlotSaves/` & `AutoSaves/`) will appear automatically!

*(Tip: Native cartridge saves in `SramData/` work across all handhelds regardless of plugins. Save states in `SlotSaves/` and `AutoSaves/` work best when both handhelds run the same M64Plus FZ version and emulation profile.)*

---

## Features

1. **Translucent Radial Emulator Wheel & Gamepad Controls**
   - Hold or tap the active emulator pill in the top bar to open a frosted translucent radial wheel—it stays open after you lift your finger so you can tap any emulator or pick with **D-Pad + A** (tap outside or press **B** to dismiss).
   - Quick shortcuts: **`L1` / `R1`** cycle emulators, **`A` / Tap** selects, **`Y`** rescans.
2. **Game Art Tiles & Offline Multi-Console TitleDB**
   - Crisp rounded game art tiles beside every save row and inside the single-game sync dialog, combining local emulator cover caches (Dolphin `Cache/GameCovers/`, M64Plus FZ `CoverArt/`) with a bundled **33,544-title art index** (Switch eShop square icons, 3DS box art, Wii covers) cached permanently on-device for instant offline loading.
   - Bundles an offline **32,326-title TitleDB** (`assets/titledb.tsv`) plus local `peanuts-native` readiness fallback so games display their real titles alongside their IDs.
3. **Zero-Config Path Detection, Shizuku & One-Tap SAF**
   - Supports **Shizuku** (`dev.rikka.shizuku:api` + AIDL `UserService`), **Direct** access, and **One-Tap SAF** (`ACTION_OPEN_DOCUMENT_TREE`) with hybrid `0777`/`0666` permissions so emulators on Android 13–16 `f2fs` mounts always read synced saves cleanly.
4. **Automatic Peer Discovery (NSD / mDNS) + Manual IP**
   - Advertises and discovers `_peanutssync._tcp.` peers strictly while open (`onStart`/`onStop`, zero background services) plus Manual IP fallback (port `47821`).
5. **One-Tap Push / Pull Sync & Atomic Backups**
   - Side-by-side timestamp comparison with clear **`→ Push`**, **`← Pull`**, and **`✓ Synced`** badges (with FUSE/SAF synced-timestamp preservation).
   - Automatic pre-overwrite ZIP backup into `/storage/emulated/0/PeanutsSaveSync_Backups/` (keeping the last 5 backups per emulator + game) and atomic temp-folder replacement.
6. **Wireless Over-The-Air (OTA) Self-Updates**
   - **GitHub Releases OTA**: Automatically checks `https://api.github.com/repos/Messy-Mess90/EmuSync/releases/latest` on launch (or on demand via **Check Updates** in the bottom-right corner), downloads the signed `EmuSync.apk` with live progress, and installs in place via `FileProvider`.
   - **Peer-to-Peer Wi-Fi OTA**: If any handheld on your local Wi-Fi is running a newer signed build of EmuSync, other handhelds automatically detect it via `/api/info` and can pull the update APK directly over LAN (`GET /api/app/apk`).

---

## Building

```bash
# Debug build + unit tests
./gradlew testDebugUnitTest assembleDebug

# Signed Release build (requires keystore.properties or EMUSYNC_KEYSTORE_* env vars)
./gradlew testDebugUnitTest assembleRelease
```

The signed release APK is written to `app/build/outputs/apk/release/app-release.apk`.

## Publishing an OTA Update (GitHub Actions)

The workflow at `.github/workflows/release.yml` automatically builds a signed `EmuSync.apk` and creates a GitHub Release whenever a `v*` tag is pushed (or triggered manually via **Actions → Build & Publish EmuSync OTA Release**).

Configure these four repository secrets under **Settings → Secrets and variables → Actions**:
- `EMUSYNC_KEYSTORE_BASE64`: Base64-encoded contents of `emusync-release.jks`
- `EMUSYNC_KEYSTORE_PASSWORD`: Keystore password
- `EMUSYNC_KEY_ALIAS`: Key alias (`emusync`)
- `EMUSYNC_KEY_PASSWORD`: Key password

Then tag and push a new version:
```bash
git tag v1.4.0
git push origin v1.4.0
```
Within ~2 minutes, all handhelds running EmuSync will show the green **`Update v1.4.0`** pill in the bottom-right corner for one-tap wireless installation.
