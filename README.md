# Blood Donor Bangladesh — Legacy IT

Flutter UI starter. This starter does **not** connect to a donor database yet.

## Repository layout

Upload the contents of this folder (not the enclosing folder) to the root of a GitHub repository:
- `.github/workflows/build-apk.yml`
- `lib/main.dart`
- `pubspec.yaml`
- `.gitignore`
- `README.md`

## Build APK on GitHub
1. Create a GitHub repository (Private recommended).
2. Upload all files and folders listed above to the repository root. Make sure `.github/workflows/build-apk.yml` is included.
3. Open the Actions tab and select **Build Android APK**.
4. Press **Run workflow** on branch `main`.
5. After it succeeds, open the run and download **Blood-Donor-Bangladesh-APK** from Artifacts.
6. Extract the artifact ZIP; it contains `app-release.apk`.

The workflow generates Android platform files during the CI run, so the repository does not need to contain an `android/` folder initially.
