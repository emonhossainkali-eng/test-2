# Android Bengali AI Assistant — GitHub Actions build starter

This repository is configured to build a debug APK in GitHub Actions.

## Build the APK with GitHub

1. Create a new GitHub repository.
2. Upload all files from this project (keep the `.github/workflows/build-apk.yml` path).
3. Push to `main` or `master`, or open **Actions → Build Android APK → Run workflow**.
4. Open the completed workflow run.
5. In **Artifacts**, download `BengaliAssistant-debug-apk`.
6. Extract the ZIP and install `app-debug.apk` on your Android phone.

## Current status / important limitations

This is a build-ready Android starter shell, not the finished voice assistant.
It currently contains a basic Compose app and microphone permission request.
The ElevenLabs Android SDK dependency is included, but a live authenticated
conversation session is not wired yet. No API key is embedded in the app.

Not implemented yet:
- "Hey Assistant" on-device wake-word engine
- Lock-screen / always-on microphone foreground service
- ElevenLabs secure token/backend integration and live voice session
- Bengali male voice selection and end-to-end device testing
- Android phone actions

Android restricts microphone foreground services and background starts.
A true always-on wake word requires explicit user consent, a compliant
foreground service, and device-specific testing. Do not expect this starter
APK to listen while locked.

## Toolchain

- Android Gradle Plugin 8.9.2
- Gradle 8.11.1
- JDK 17
- compileSdk / targetSdk 36
- minSdk 26
