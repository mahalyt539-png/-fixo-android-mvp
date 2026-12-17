# Fixo Android MVP starter
This first build is a Flutter UI prototype with:
- Customer home, service categories and sample professional cards
- Demo booking form
- Bookings and profile tabs
- Customer/Worker view switch and sample worker dashboard

IMPORTANT: This is not yet a live marketplace. It has no real authentication, persistent bookings, follow/review backend, payment processing, commission settlement, location tracking, or admin backend. These need Firebase/backend integration, server-side validation and security rules before public launch.

## Build an APK using GitHub Actions from your Android phone
1. Create/sign in to GitHub and create a repository named `fixo-android-mvp`.
2. Upload the contents of this ZIP to the repository, preserving folders.
3. Open the repository's Actions tab and enable Actions if asked.
4. Run the workflow named `Build Fixo Android APK`, or push to the `main` branch.
5. When it succeeds, open the workflow run and download artifact `fixo-debug-apk`.
6. Extract it and install `app-debug.apk` on Android. Allow installs from the browser/file manager if Android asks.

This is a debug APK for testing only. A signed release build, privacy policy, full testing, backend and Play Console review are required before public launch.
