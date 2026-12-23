# Moto Buds Widget Enabler (Non-Motorola Devices)

Patched **Motorola Buds** (`com.motorola.motobuds`) APKs to enable the home screen widget on non-Motorola Android devices (tested on **Samsung Galaxy S23**), plus a complete step-by-step guide so you can repeat this for future app versions or other apps.

## Contents

- `apk/Buds_widget_enabled.apk` — Patched base APK (aligned & signed with debug key)
- `apk/split_config.arm64_v8a_signed.apk` — Matching `arm64-v8a` split APK (aligned & signed with the same debug key)
- `.gitignore` — Excludes temp/decoded directories, `.idsig` files, and keystores

> **Note for GitHub:** `Buds_widget_enabled.apk` is ~70 MB, which is under GitHub's 100 MB per-file limit, so it can be pushed directly (or via Git LFS if you prefer).

---

## Why the Widget Was Missing

1. **Manifest export restriction:** In `AndroidManifest.xml`, both widget receivers were declared with `android:exported="false"`:
   - `com.motorola.motobuds.widget.BudsResizeWidgetProvider`
   - `com.motorola.motobuds.dolby.MotorolaWidgetReceiver`
2. **Runtime disable check (root cause):** Even with `exported="true"`, the app itself disables `BudsResizeWidgetProvider` at startup when `Utils.t()` returns `false` (on non-Motorola devices), calling:
   ```java
   packageManager.setComponentEnabledSetting(
       new ComponentName(this, BudsResizeWidgetProvider.class),
       PackageManager.COMPONENT_ENABLED_STATE_DISABLED,
       PackageManager.DONT_KILL_APP
   );
   ```
   Verified via:
   ```powershell
   adb shell dumpsys package com.motorola.motobuds
   # disabledComponents:
   #   com.motorola.motobuds.widget.BudsResizeWidgetProvider
   ```
3. **Split APK requirement:** Installing only the base APK fails with:
   ```text
   Failure [INSTALL_FAILED_MISSING_SPLIT: Missing split for com.motorola.motobuds]
   ```
   The companion `split_config.arm64_v8a.apk` must be signed with the **exact same key** and installed together using `adb install-multiple`.

---

## Exact Patches Applied

### 1. `AndroidManifest.xml`
Changed `android:exported="false"` to `android:exported="true"` on both widget receivers:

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

### 2. `smali_classes2/com/motorola/motobuds/MotoBudsApplication.smali`
Replaced the conditional jump after `Utils.t()` with `nop` so the app always executes the **enabled** branch (`COMPONENT_ENABLED_STATE_ENABLED = 1`):

```smali
    invoke-static {}, Lcom/motorola/motobuds/common/Utils;->t()Z
    move-result v1

    # Before:
    # if-eqz v1, :cond_6
    # After (patched):
    nop

    invoke-virtual {p0}, Landroid/content/Context;->getPackageManager()Landroid/content/pm/PackageManager;
    move-result-object v1
    invoke-virtual {v1, v0, v3, v3}, Landroid/content/pm/PackageManager;->setComponentEnabledSetting(Landroid/content/ComponentName;II)V
```

---

## Tools Required (Windows)

- **Java JDK** (bundled with Android Studio):
  `C:\Program Files\Android\Android Studio\jbr\bin\java.exe`
  `C:\Program Files\Android\Android Studio\jbr\bin\keytool.exe`
- **Android SDK Build-Tools** (`zipalign` & `apksigner`):
  `C:\Users\<USER>\AppData\Local\Android\Sdk\build-tools\36.0.0\`
- **Android SDK Platform-Tools** (`adb`):
  `C:\Users\<USER>\AppData\Local\Android\Sdk\platform-tools\adb.exe`
- **Apktool** (`apktool.jar` v3.0.3+):
  Download from https://github.com/iBotPeaches/Apktool/releases/latest

---

## Quick Install (Using the Pre-Patched APKs)

1. Enable **USB debugging** on your phone (**Settings → Developer options → USB debugging**) and allow your PC when prompted.
2. Uninstall the original app (required because signatures differ):
   ```powershell
   & "$env:LOCALAPPDATA\Android\Sdk\platform-tools\adb.exe" uninstall com.motorola.motobuds
   ```
3. Install both signed APKs together:
   ```powershell
   & "$env:LOCALAPPDATA\Android\Sdk\platform-tools\adb.exe" install-multiple ".\apk\Buds_widget_enabled.apk" ".\apk\split_config.arm64_v8a_signed.apk"
   ```
4. **Open the Moto Buds app once** so `MotoBudsApplication` runs and enables `BudsResizeWidgetProvider`.
5. Check your launcher's widget picker for **Moto Buds**.

---

## Step-by-Step Guide to Patch a New Version Yourself

### Step 1: Pull the APKs from your phone
Modern Play Store apps are delivered as **split APKs** (App Bundles):
- `base.apk` — app code, UI, resources, and manifest
- `split_config.arm64_v8a.apk` — native `.so` libraries for your phone's CPU

Find all APK paths for the installed app:
```powershell
$adb = "$env:LOCALAPPDATA\Android\Sdk\platform-tools\adb.exe"
& $adb shell pm path com.motorola.motobuds
```
Example output:
```text
package:/data/app/.../base.apk
package:/data/app/.../split_config.arm64_v8a.apk
```
Pull each reported file (base + all split APKs):
```powershell
& $adb pull "<path-to-base.apk>" base.apk
& $adb pull "<path-to-split_config.arm64_v8a.apk>" split_config.arm64_v8a.apk
```

### Step 2: Decompile the base APK (with smali)
```powershell
$java = "C:\Program Files\Android\Android Studio\jbr\bin\java.exe"
& $java -jar apktool.jar d -f -o buds_full base.apk
```

### Step 3: Edit `AndroidManifest.xml`
In `buds_full\AndroidManifest.xml`, set `android:exported="true"` on:
- `com.motorola.motobuds.widget.BudsResizeWidgetProvider`
- `com.motorola.motobuds.dolby.MotorolaWidgetReceiver`

### Step 4: Find and patch the runtime disable check
Search for `BudsResizeWidgetProvider` in `buds_full\`:
```powershell
Get-ChildItem -Path buds_full -Filter "*.smali" -Recurse |
  Select-String -Pattern "BudsResizeWidgetProvider"
```
Look for the `setComponentEnabledSetting` call inside `MotoBudsApplication.smali` (or whichever class checks `Utils;->t()Z`) and replace `if-eqz v1, :cond_6` with `nop`.

### Step 5: Rebuild the base APK
```powershell
& $java -jar apktool.jar b -f -o Buds_unsigned.apk buds_full
```

### Step 6: Create a keystore (one-time)
```powershell
$keytool = "C:\Program Files\Android\Android Studio\jbr\bin\keytool.exe"
& $keytool -genkey -v -keystore debug.keystore -storepass android `
  -alias androiddebugkey -keypass android -keyalg RSA -keysize 2048 `
  -validity 10000 -dname "CN=Android Debug,O=Android,C=US"
```

### Step 7: Zipalign and sign BOTH the base APK and all split APKs
Use the **exact same keystore** for every APK in the set:
```powershell
$env:JAVA_HOME = "C:\Program Files\Android\Android Studio\jbr"
$bt = "$env:LOCALAPPDATA\Android\Sdk\build-tools\36.0.0"

# Base APK
& "$bt\zipalign.exe" -p -f 4 Buds_unsigned.apk Buds_aligned.apk
& "$bt\apksigner.bat" sign --ks debug.keystore --ks-key-alias androiddebugkey `
  --ks-pass pass:android --key-pass pass:android `
  --out Buds_widget_enabled.apk Buds_aligned.apk
& "$bt\apksigner.bat" verify Buds_widget_enabled.apk

# Split APK
& "$bt\zipalign.exe" -p -f 4 split_config.arm64_v8a.apk split_aligned.apk
& "$bt\apksigner.bat" sign --ks debug.keystore --ks-key-alias androiddebugkey `
  --ks-pass pass:android --key-pass pass:android `
  --out split_config.arm64_v8a_signed.apk split_aligned.apk
& "$bt\apksigner.bat" verify split_config.arm64_v8a_signed.apk
```

### Step 8: Install and verify
Because this is a split APK app, you must use the `adb install-multiple` command (it is an `adb` subcommand, not a file) to install the base APK and all split APKs together in a single session:
```powershell
# Uninstall original first if switching signatures
& $adb uninstall com.motorola.motobuds

# Install both together
& $adb install-multiple -r Buds_widget_enabled.apk split_config.arm64_v8a_signed.apk
```
Open the app once, then verify the widget is registered:
```powershell
& $adb shell dumpsys package com.motorola.motobuds | Select-String "disabledComponents|enabledComponents|BudsResize" -Context 0,3
```

---

## Troubleshooting

- **`App not installed` / `INSTALL_FAILED_MISSING_SPLIT`:** You tried to install only the base APK. Install all split APKs together with `adb install-multiple`, all signed with the same key.
- **`INSTALL_FAILED_UPDATE_INCOMPATIBLE`:** The original Play Store app (signed with Motorola's key) is still installed. Uninstall it first.
- **`SecurityException` on `adb shell pm enable`:** Non-root shell cannot override a third-party app's component state; patch the smali call instead.
- **Widget still hidden after install:** Open the app once so `Application.onCreate()` executes the patched `setComponentEnabledSetting` branch.
- **Updates:** Play Store will not auto-update a debug-signed APK.

---

## Notes & Disclaimer

- This guide is for **educational and personal use only** and is not affiliated with or endorsed by Motorola.
- **No APKs are included** in this repository. Pull your own legally installed copy from your device via `adb pull`.
- Do **not** commit `debug.keystore` or any APK files (already excluded by `.gitignore`).
