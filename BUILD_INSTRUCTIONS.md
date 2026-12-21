# Build and install on the phone

This tree is the v0.5.5 source project (`com.mod.smarthertz`, versionName
`0.5.5`, versionCode `2147483647`). The included APK is
`Dravion_v0.5.5_Final.apk`, built from this tree on 2026-12-21.

## Option A — install the included signed APK (fastest)

1. Copy `Dravion_v0.5.5_Final.apk` to the phone.
2. Tap the APK in Files and install it.
   - This build uses a fresh signing key, so Android will reject it as an
     update. Uninstall the old Dravion once, then install this APK. Uninstalling
     removes the old app preferences and the old Shizuku/Usage Access grants.
3. Open Dravion and run `TEST_CHECKLIST.md`.

APK SHA-256: `d00d1472405165284aa0aecf1db1f03cb555f7eaf9bb19f348016582d057e38a`

## What changed in this build

See `PATCH_FIXES_2026-12-21.txt` for the full list. Highlights:

- The `DravionEngine.canonical()` VerifyError that crashed the app on launch is
  fixed (the method returned a Boolean where a String was declared).
- The Appearance bottom sheet had eight inverted null/branch guards, so the
  panel opened blank and no control worked. All eight are fixed.
- `PermissionsActivity.onSetupClick()` no longer returns before the Shizuku
  `pm grant` step, so WRITE_SECURE_SETTINGS can actually be granted.
- The Shizuku engine now also requires Usage Access, because foreground
  detection always runs through the UsageStats poller.
- Usage Access is requested once per process instead of failing silently.
- Bahasa Melayu and Bangla have all `dr_*` strings.

## Option B — build from source with Apktool M

1. Extract the zip with MT Manager or the Files app.
2. Open **Apktool M**.
3. Open the project: choose **Select folder / Open folder** and select the
   extracted folder that contains `apktool.yml`.
4. Tap **Build** (or **Compile**). Warnings about unknown files such as `.md` or
   `.dex039` are normal. A successful build ends with `Built apk into: ...`.
5. Sign the built APK with Apktool M's sign option or MT Manager → Signature.
6. Install it. A phone-generated key differs from the included APK's key, so
   uninstall the old build first if Android reports a signature conflict.

## Quick static checks done before zipping

- Apktool build of `work/build2`: passed.
- Zipalign and apksigner verify (`minSdk 30`): passed, 0 errors.
- Re-decoded the signed APK and confirmed the corrected branch opcodes are in
  the shipped dex.
- Static register-type verifier over all touched smali: 0 conflicts.
- Null-guard polarity scanner over all Dravion classes: 0 inverted guards.
- All `com/`-project method/field references, layout IDs and drawable names
  resolve: 0 missing.
- `dr_*` key parity across `values`, `values-ms`, `values-bn`: 0 missing.
- No device or emulator test was done.

