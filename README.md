# Motor Fuel – APK builder (GitHub Actions)

This repository turns `MotoFuel.html` into an Android app called **Motor Fuel**. GitHub builds it for you – no Android Studio needed.

## One-time setup
1. Create a new **private or public** repository on GitHub (e.g. `motor-fuel`).
2. Upload **everything in this folder** (keep the folder structure, including the hidden `.github` folder). Easiest: on the repo page press **Add file → Upload files** and drag the whole folder contents in. If the hidden `.github` folder does not upload from the browser, create the file `.github/workflows/build-apk.yml` with **Add file → Create new file** and paste the workflow text.
3. Open the **Actions** tab. If GitHub asks, press **I understand my workflows, enable them**.

## Build the APK
1. **Actions → Build Motor Fuel APK → Run workflow** (green button). It also runs automatically whenever you upload a new `MotoFuel.html`.
2. Wait about 6–10 minutes. Open the finished run and download **MotorFuel-APK** from *Artifacts* (it is a zip containing `MotorFuel-debug.apk`).
3. Copy the APK to the phone and install it (allow "install unknown apps" when Android asks). The app appears on the home screen as **Motor Fuel**.

## Updating the app later
Replace `MotoFuel.html` in the repository with the new version (Add file → Upload files, same name) and commit. The build starts by itself; install the new APK over the old one – your data stays, because every build uses the same app id (`com.waqarahmed.motorfuel`), the same signing key (`keystore/motorfuel-debug.keystore`, included) and a rising build number. **Tip:** always download a backup (.json) before updating; if Android ever refuses to update, uninstall → install → Restore. Do not delete the `keystore` folder.

## Where backups and PDFs go
Inside this APK, **Download backup, CSV export and PDF** are written to the phone's **Documents/MotorFuel** folder (open the *Files* app → Documents → MotorFuel). If Android blocks that folder, a share window opens so you can choose where to save the file (Drive, Files, WhatsApp, …).
**Autosave** (the save icon at the top right of the app) writes `Motor Fuel autosave.json` to the same Documents/MotorFuel folder after every change once you turn it on. If Android refuses that folder it uses the app's private storage instead and tells you.

## Optional: signed release APK (for Play Store or a permanent key)
The debug APK is fully usable. To also get a release APK signed with your own key:
1. Create a keystore once (on any computer with Java): `keytool -genkeypair -v -keystore release.keystore -alias motorfuel -keyalg RSA -keysize 2048 -validity 10000`
2. Convert it to text: `base64 -w0 release.keystore` (Windows PowerShell: `[Convert]::ToBase64String([IO.File]::ReadAllBytes("release.keystore"))`).
3. In the repo: **Settings → Secrets and variables → Actions → New repository secret**, add `KEYSTORE_BASE64` (that text), `KEYSTORE_PASSWORD`, `KEY_ALIAS` (`motorfuel`) and optionally `KEY_PASSWORD`.
4. Run the workflow again: `MotorFuel-release.apk` appears next to the debug file. **Keep the keystore safe – you need the same one for every future update.**

## Change name / icon
* Name: `appName` in `capacitor.config.json` (now "Motor Fuel").
* Icon: the 3D icon is made of `assets/icon-only.png` (whole icon), `assets/icon-foreground.png` and `assets/icon-background.png` (Android adaptive icon layers), all 1024×1024. Replace those three files to change it (`preview-icon.png` is only a preview).
* App id: `appId` in `capacitor.config.json` (changing it makes Android treat it as a different app).

## Back button
Pressing the phone's Back button asks **"Do you want to quit?"** with **Yes** (quits the app) and **No** (stays exactly where you were). If a pop-up window is open, Back closes that window first.

## Notes
* Your data lives inside the app (internal storage). It is **not** moved over from an older WebIntoApp APK – make a backup there and use *Restore from backup file* here.
* This builder was written without being able to run a real GitHub build, so if the first run shows a red cross, open the failed step and send me its last lines.
