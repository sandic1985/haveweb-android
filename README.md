# Have Web Android wrapper

This Android Studio project loads `https://www.haveweb.space/` inside a WebView.

## Build an APK
1. Open this folder in Android Studio (recent stable version).
2. Allow Gradle sync and install Android SDK Platform 35 if prompted.
3. Select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. Android Studio will show the generated APK location, normally `app/build/outputs/apk/debug/app-debug.apk`.

## Notes
- Requires internet access at runtime.
- The website's own backend and enquiry form remain hosted remotely.
- External links open in the device's browser; links on `haveweb.space` stay in the app.
- This is a WebView wrapper, not an offline copy of the website.
- Test enquiry submission, navigation, keyboard behavior, and any file upload flows on a real device before release.
