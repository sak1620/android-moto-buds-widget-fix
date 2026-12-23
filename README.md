# Moto Buds Widget Enabler (Non-Motorola Devices)

A complete, concrete, step-by-step guide to enable the **Motorola Buds** (`com.motorola.motobuds`) home screen widget on non-Motorola Android devices (tested on **Samsung Galaxy S23**).

> **No APKs or signing keys are included** in this repository. You pull your own legally installed copy from your phone via `adb`, patch it locally, sign it with your own debug keystore, and install it back.

---

## Table of Contents

1. [Why the Widget Is Hidden](#why-the-widget-is-hidden)
2. [What You Need (Tools & Setup)](#what-you-need-tools--setup)
3. [Phone Setup (USB Debugging)](#phone-setup-usb-debugging)
4. [Step-by-Step Patching Guide](#step-by-step-patching-guide)
   - [Step 1: Pull All APKs (Base + Splits)](#step-1-pull-all-apks-base--splits)
   - [Step 2: Decompile the Base APK with Smali](#step-2-decompile-the-base-apk-with-smali)
   - [Step 3: Edit `AndroidManifest.xml`](#step-3-edit-androidmanifestxml)
   - [Step 4: Find & Patch the Runtime Disable Check](#step-4-find--patch-the-runtime-disable-check)
   - [Step 5: Rebuild the Base APK](#step-5-rebuild-the-base-apk)
   - [Step 6: Create a Debug Keystore (One-Time)](#step-6-create-a-debug-keystore-one-time)
   - [Step 7: Zipalign & Sign Both Base and Split APKs](#step-7-zipalign--sign-both-base-and-split-apks)
   - [Step 8: Uninstall Original & Install with `adb install-multiple`](#step-8-uninstall-original--install-with-adb-install-multiple)
   - [Step 9: Activate & Verify the Widget](#step-9-activate--verify-the-widget)
5. [Troubleshooting (Every Common Error)](#troubleshooting-every-common-error)
6. [Important Caveats & Disclaimer](#important-caveats--disclaimer)

---

## Why the Widget Is Hidden

Three things stop the Moto Buds widget from working out of the box on non-Motorola phones:

1. **Manifest export restriction:** In `AndroidManifest.xml`, both widget receivers are set to `android:exported="false"`:
   - `com.motorola.motobuds.widget.BudsResizeWidgetProvider`
   - `com.motorola.motobuds.dolby.MotorolaWidgetReceiver`
2. **Runtime disable check (root cause):** Even when `exported="true"`, `MotoBudsApplication` checks `com.motorola.motobuds.common.Utils;->t()Z` at app startup. On non-Motorola devices it returns `false`, and the app calls `PackageManager.setComponentEnabledSetting()` to disable its own widget receiver:
   ```text
   disabledComponents:
     com.motorola.motobuds.widget.BudsResizeWidgetProvider
   ```
   A non-root `adb shell pm enable` fails with `SecurityException`, so this check must be patched in smali.
3. **Split APK requirement:** Play Store delivers the app as a **split APK bundle** (`base.apk` + `split_config.arm64_v8a.apk`). Installing only the base APK fails with `INSTALL_FAILED_MISSING_SPLIT`. Both APKs must be signed with the **exact same keystore** and installed together via `adb install-multiple`.

---

## What You Need (Tools & Setup)

On **Windows** (with Android Studio installed, most tools are already on disk):

| Tool | Purpose | Typical Path |
| --- | --- | --- |
| `java.exe` | Runs `apktool.jar` | `C:\Program Files\Android\Android Studio\jbr\bin\java.exe` |
| `keytool.exe` | Creates `debug.keystore` | `C:\Program Files\Android\Android Studio\jbr\bin\keytool.exe` |
| `zipalign.exe` | Aligns APK archives | `%LOCALAPPDATA%\Android\Sdk\build-tools\36.0.0\zipalign.exe` |
| `apksigner.bat` | Signs & verifies APKs | `%LOCALAPPDATA%\Android\Sdk\build-tools\36.0.0\apksigner.bat` |
| `adb.exe` | Pulls/installs/inspects APKs | `%LOCALAPPDATA%\Android\Sdk\platform-tools\adb.exe` |
| `apktool.jar` | Decompiles & rebuilds APKs | Download latest `apktool_*.jar` from [Apktool Releases](https://github.com/iBotPeaches/Apktool/releases/latest) (tested with **v3.0.3**) |

Create a working folder (e.g., `C:\work\buds_patch\`) and place `apktool.jar` inside it. Set these helper variables in PowerShell:

```powershell
$work    = "C:\work\buds_patch"
$java    = "C:\Program Files\Android\Android Studio\jbr\bin\java.exe"
$keytool = "C:\Program Files\Android\Android Studio\jbr\bin\keytool.exe"
$bt      = "$env:LOCALAPPDATA\Android\Sdk\build-tools\36.0.0"
$adb     = "$env:LOCALAPPDATA\Android\Sdk\platform-tools\adb.exe"
$env:JAVA_HOME = "C:\Program Files\Android\Android Studio\jbr"

Set-Location $work
```

> **Note:** Setting `$env:JAVA_HOME` is required so `apksigner.bat` can find `java.exe`.

---

## Phone Setup (USB Debugging)

1. Go to **Settings → About phone → Software information**.
2. Tap **Build number** 7 times to unlock Developer options.
3. Go to **Settings → Developer options** and turn on **USB debugging**.
4. *(Samsung only)* Go to **Settings → Security and privacy → Auto Blocker** and turn it **Off** temporarily while sideloading.
5. Connect your phone via USB. Unlock the screen, check **"Always allow from this computer"**, and tap **Allow** on the USB debugging popup.
6. Verify connection:
   ```powershell
   & $adb devices
   ```
   You should see your device listed as `device` (not `unauthorized`).

---

## Step-by-Step Patching Guide

### Step 1: Pull All APKs (Base + Splits)

Modern Play Store apps are delivered as **split APKs**:
- `base.apk` — app code (`.dex`), UI, resources, and `AndroidManifest.xml`
- `split_config.arm64_v8a.apk` — native `.so` libraries for your phone's CPU

List all APK paths for `com.motorola.motobuds`:

```powershell
& $adb shell pm path com.motorola.motobuds
```

Example output:

```text
package:/data/app/~~ZSwL1sK2sx3ZaB1mZ9KzJA==/com.motorola.motobuds-zSfIx8zOBObrL6iUBQEgNQ==/base.apk
package:/data/app/~~ZSwL1sK2sx3ZaB1mZ9KzJA==/com.motorola.motobuds-zSfIx8zOBObrL6iUBQEgNQ==/split_config.arm64_v8a.apk
```

Pull **every** file listed (replace the `/data/app/...` paths with your exact output):

```powershell
& $adb pull "/data/app/.../base.apk" "$work\base.apk"
& $adb pull "/data/app/.../split_config.arm64_v8a.apk" "$work\split_config.arm64_v8a.apk"
```

---

### Step 2: Decompile the Base APK with Smali

Decompile `base.apk` **without** `-s` so that `classes.dex` and `classes2.dex` are baksmaled into editable `.smali` files:

```powershell
& $java -jar "$work\apktool.jar" d -f -o "$work\buds_full" "$work\base.apk"
```

> Expect this to take ~1–3 minutes. You only need to decompile `base.apk` — leave `split_config.arm64_v8a.apk` as-is (it only needs to be re-signed later).

---

### Step 3: Edit `AndroidManifest.xml`

Open `buds_full\AndroidManifest.xml` and find both widget receivers:

```powershell
Select-String -Path "$work\buds_full\AndroidManifest.xml" `
  -Pattern "BudsResizeWidgetProvider|MotorolaWidgetReceiver"
```

Change `android:exported="false"` to `android:exported="true"` on both lines:

```xml
<!-- Before -->
<receiver android:exported="false" android:name="com.motorola.motobuds.widget.BudsResizeWidgetProvider">
<!-- After -->
<receiver android:exported="true" android:name="com.motorola.motobuds.widget.BudsResizeWidgetProvider">

<!-- Before -->
<receiver android:exported="false" android:name="com.motorola.motobuds.dolby.MotorolaWidgetReceiver">
<!-- After -->
<receiver android:exported="true" android:name="com.motorola.motobuds.dolby.MotorolaWidgetReceiver">
```

---

### Step 4: Find & Patch the Runtime Disable Check

Search the decoded smali files for `BudsResizeWidgetProvider`:

```powershell
Get-ChildItem -Path "$work\buds_full" -Filter "*.smali" -Recurse |
  Select-String -Pattern "BudsResizeWidgetProvider"
```

Look for the hit inside `MotoBudsApplication.smali` (typically `smali_classes2\com\motorola\motobuds\MotoBudsApplication.smali`). Around that line you will see:

```smali
    new-instance v0, Landroid/content/ComponentName;
    const-class v1, Lcom/motorola/motobuds/widget/BudsResizeWidgetProvider;
    invoke-direct {v0, p0, v1}, Landroid/content/ComponentName;-><init>(Landroid/content/Context;Ljava/lang/Class;)V

    invoke-static {}, Lcom/motorola/motobuds/common/Utils;->t()Z
    move-result v1

    if-eqz v1, :cond_6

    invoke-virtual {p0}, Landroid/content/Context;->getPackageManager()Landroid/content/pm/PackageManager;
    move-result-object v1
    invoke-virtual {v1, v0, v3, v3}, Landroid/content/pm/PackageManager;->setComponentEnabledSetting(Landroid/content/ComponentName;II)V
    goto :goto_8

    :cond_6
    invoke-virtual {p0}, Landroid/content/Context;->getPackageManager()Landroid/content/pm/PackageManager;
    move-result-object v1
    const/4 v2, 0x2
    invoke-virtual {v1, v0, v2, v3}, Landroid/content/pm/PackageManager;->setComponentEnabledSetting(Landroid/content/ComponentName;II)V
```

- When `v1` is `0` (`false`), it jumps to `:cond_6` and sets state `0x2` (`COMPONENT_ENABLED_STATE_DISABLED`).
- Replace `if-eqz v1, :cond_6` with `nop` so it **always** executes the enabled branch (`state = 1`, `COMPONENT_ENABLED_STATE_ENABLED`):

```smali
    # Patched: always enable BudsResizeWidgetProvider regardless of Utils.t()
    nop
```

---

### Step 5: Rebuild the Base APK

```powershell
& $java -jar "$work\apktool.jar" b -f -o "$work\Buds_unsigned.apk" "$work\buds_full"
```

This recompiles `smali`, `smali_classes2`, and resources into `Buds_unsigned.apk`.

---

### Step 6: Create a Debug Keystore (One-Time)

If you don't already have a `debug.keystore`, generate one:

```powershell
& $keytool -genkey -v `
  -keystore "$work\debug.keystore" `
  -storepass android `
  -alias androiddebugkey `
  -keypass android `
  -keyalg RSA `
  -keysize 2048 `
  -validity 10000 `
  -dname "CN=Android Debug,O=Android,C=US"
```

> **Critical:** Every APK in a split set (`base` + all `split_config.*`) **must** be signed with this exact same keystore.

---

### Step 7: Zipalign & Sign Both Base and Split APKs

```powershell
# 1. Base APK
& "$bt\zipalign.exe" -p -f 4 "$work\Buds_unsigned.apk" "$work\Buds_aligned.apk"
& "$bt\apksigner.bat" sign `
  --ks "$work\debug.keystore" `
  --ks-key-alias androiddebugkey `
  --ks-pass pass:android `
  --key-pass pass:android `
  --out "$work\Buds_widget_enabled.apk" `
  "$work\Buds_aligned.apk"
& "$bt\apksigner.bat" verify "$work\Buds_widget_enabled.apk"

# 2. Split APK (using the exact same keystore!)
& "$bt\zipalign.exe" -p -f 4 "$work\split_config.arm64_v8a.apk" "$work\split_aligned.apk"
& "$bt\apksigner.bat" sign `
  --ks "$work\debug.keystore" `
  --ks-key-alias androiddebugkey `
  --ks-pass pass:android `
  --key-pass pass:android `
  --out "$work\split_config.arm64_v8a_signed.apk" `
  "$work\split_aligned.apk"
& "$bt\apksigner.bat" verify "$work\split_config.arm64_v8a_signed.apk"
```

If you had additional splits from Step 1 (e.g., density or language splits), repeat the zipalign + sign step for each one with the same keystore.

---

### Step 8: Uninstall Original & Install with `adb install-multiple`

`install-multiple` is an **`adb` subcommand** (not a file). It installs the base APK and all split APKs together in a single install session.

1. **Uninstall the original Play Store app** (only needed the first time, because its signature is Motorola's, not yours):
   ```powershell
   & $adb uninstall com.motorola.motobuds
   ```
2. **Install all signed APKs together:**
   ```powershell
   & $adb install-multiple -r `
     "$work\Buds_widget_enabled.apk" `
     "$work\split_config.arm64_v8a_signed.apk"
   ```
   *(For future patched updates signed with the same `debug.keystore`, you can skip `uninstall` and just run `install-multiple -r`.)*

---

### Step 9: Activate & Verify the Widget

1. **Open the Moto Buds app once** on your phone so `MotoBudsApplication` runs and calls `setComponentEnabledSetting(..., ENABLED)`.
2. Verify via `adb` that `BudsResizeWidgetProvider` is no longer in `disabledComponents`:
   ```powershell
   & $adb shell dumpsys package com.motorola.motobuds |
     Select-String -Pattern "disabledComponents|enabledComponents|BudsResize" -Context 0,3
   ```
3. Long-press your home screen → **Widgets** → search for **Moto Buds**.

---

## Troubleshooting (Every Common Error)

| Error | Cause | Fix |
| --- | --- | --- |
| `adb.exe: device unauthorized` | PC not yet approved on phone | Unlock phone, check *Always allow from this computer*, tap **Allow** (replug USB if popup doesn't appear). |
| `ERROR: JAVA_HOME is not set` | `apksigner.bat` can't find Java | Run `$env:JAVA_HOME = "C:\Program Files\Android\Android Studio\jbr"`. |
| `App not installed` (via file manager) | Installing only base APK, signature mismatch, or Auto Blocker | Use `adb install-multiple` after uninstalling the original app; turn off Samsung **Auto Blocker**. |
| `INSTALL_FAILED_MISSING_SPLIT` | Used `adb install` on only the base APK | Pull all splits from `adb shell pm path com.motorola.motobuds`, sign them with the same keystore, and use `adb install-multiple`. |
| `INSTALL_FAILED_UPDATE_INCOMPATIBLE` | Original Play Store app (Motorola signature) is still installed | Run `adb uninstall com.motorola.motobuds` first. |
| `SecurityException` on `adb shell pm enable` | Non-root shell cannot change a third-party app's component state | Patch `MotoBudsApplication.smali` (Step 4) instead. |
| Widget still missing after install | App hasn't been launched yet | Open **Moto Buds** once so `Application.onCreate()` runs the patched branch. |

---

## Important Caveats & Disclaimer

- **Updates:** Google Play will **not** auto-update a debug-signed APK. To update later, either uninstall and reinstall from the Play Store, or repeat Steps 1–8 with the new version (reuse the same `debug.keystore` so you can install with `install-multiple -r` without losing data).
- **Disclaimer:** This guide is for **educational and personal use only** and is not affiliated with or endorsed by Motorola.
- **Repository hygiene:** Never commit `.apk`, `.idsig`, or `.keystore`/`.jks` files to a public repository (all are excluded by `.gitignore`).
