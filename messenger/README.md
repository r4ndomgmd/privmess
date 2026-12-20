# Messenger

## Server
Install Node.js, run `npm start`; default port is 8080. For a phone outside the same network, deploy this folder to a Node.js host and use its public HTTPS address in the app.

## APK via GitHub Actions
Create an empty GitHub repository, upload this folder, then open **Actions → Build Android APK → Run workflow**. Download `messenger-debug-apk` from the completed run's Artifacts section.

The initial app is a lightweight native Android client with nickname account creation, profile/about, privacy toggle, chat list, text conversations, and chat deletion. Android image upload and avatar editing are not yet wired into this first client build.
