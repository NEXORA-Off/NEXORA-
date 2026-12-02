# NEXORA

NEXORA is a Flutter Android app prototype with a dark premium interface.

## Included and usable in this build
- Home navigation
- Create local social posts
- Like and comment on local posts
- Local demo chat
- Profile editing
- Verification request UI (does not grant a verified badge)
- Creator rewards demo points (not cash)
- AI chat interface with an explicit demo response

## Important integration status
This ZIP is a functional **local prototype**, not a production social network yet. Posts, likes, comments, chat, profile changes and demo points are held in app memory and reset when the app process restarts. No real user accounts, cloud database, cross-user messaging, live AI provider, push notifications, moderation backend, identity verification, or cash payouts are connected. Those require backend hosting, API credentials, security rules, and provider setup. Never treat demo points or a verification request as money or approval.

## Build one-click APK
1. Upload the contents of this ZIP to the root of the `main` branch of your GitHub repository (keep `.github/workflows/dart.yml`).
2. Open **Actions** → **Build NEXORA APK** → **Run workflow**. A push to `main` also starts a build.
3. Open the successful workflow run → **Artifacts** → download `NEXORA-APK`.

The workflow generates Android platform files, gets packages, runs `flutter analyze`, builds the release APK, and uploads it as an artifact.
