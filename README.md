# NEXORA

NEXORA is a Flutter Android app project.

## Current milestone

The current code is an early client-side prototype. The Discover dashboard and AI message box are UI-only; the AI box does not connect to an AI service. Social, messaging, verification, and monetization still need implementation.

## Build the APK with GitHub Actions

1. Push this project to the `main` branch of your GitHub repository.
2. Open **Actions** and choose **Build NEXORA Android APK**.
3. Select **Run workflow** (or push a commit).
4. After a successful run, download `NEXORA-Android-APK` from the run's **Artifacts** section.

The workflow runs `flutter analyze` before building.

## Production requirements

Real accounts, OTP verification, cloud posts, real-time chat, ads, and subscriptions require backend/provider setup, security rules, privacy controls, and testing. They are not enabled by this starter project. Do not place private API keys or payment secrets in the Flutter app.
