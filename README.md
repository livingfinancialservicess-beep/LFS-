# ONESERVE POINT Android App

This Android Studio project wraps the supplied `index.html` in an Android WebView.

## Build the APK
1. Open this folder in Android Studio.
2. Allow Gradle sync and install any requested Android SDK components.
3. Select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. The debug APK will be at `app/build/outputs/apk/debug/app-debug.apk`.

## Build using GitHub
Upload this project to a GitHub repository. The included GitHub Actions workflow builds a debug APK on pushes to `main` or when manually started. Download it from the repository's **Actions** run under **Artifacts**.

## Notes
- Internet access is required because the HTML loads Firebase and XLSX libraries from online CDNs and uses Firebase services.
- The app enables JavaScript, DOM storage, and the system file picker for HTML file-upload controls.
- This is a debug APK workflow. For Play Store distribution, create a signed release build and review app privacy, Firebase security rules, and production configuration.
