# Shoulder-Safe 30-Day — Android APK Builder

This package wraps your single-file web app (`www/index.html`) in **Capacitor** and uses **GitHub Actions** to compile a clean, ad-free, installable Android `.apk` in the cloud—no Android Studio required.

## Quick Steps to Get Your APK

1. **Extract this ZIP** to a folder on your computer.
2. **Create a new repository on GitHub** (free account works; public or private both work).
3. **Upload the extracted files** to the repository:
   - **Recommended:** Use Git or **GitHub Desktop** so hidden folders (`.github/`) are included automatically.
   - **Using the GitHub browser UI instead?** Upload `package.json`, `capacitor.config.json`, `README.md`, and the `www/` folder. Because browsers often skip hidden folders like `.github`, click **Add file → Create new file**, name it `.github/workflows/build-apk.yml`, paste the contents of `.github/workflows/build-apk.yml` from this ZIP, and commit.
4. **Wait for the build:** Go to the **Actions** tab in your GitHub repository. You should see **Build Android APK** running (takes ~2–4 minutes). If it doesn't start automatically, click **Build Android APK → Run workflow**.
5. **Download the APK:** Once it turns green, click the finished run and download **`shoulder-safe-30day-apk`** under **Artifacts**.
6. **Install on Android:** Unzip the downloaded artifact to get `app-debug.apk`, transfer it to your phone, and tap it to install. Allow **"Install unknown apps"** when prompted.

## Notes
- Your workout progress saves locally on the phone. Use **Export Log JSON** inside the app anytime to back up your data.
- `www/index.html` loads Tailwind CSS and the Inter font from the internet on load; all workout data and the 8 exercise illustrations are embedded directly inside the file.
