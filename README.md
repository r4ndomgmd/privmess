# PrivMess

PrivMess is a lightweight messenger prototype with nickname-based accounts. No phone number is required.

## Features

- Create an account with a nickname
- Edit your profile and “About me” text
- Set your profile to private
- Find other accounts by nickname and open a chat
- Send text messages
- Delete a chat’s conversation history
- Build a debug Android APK with GitHub Actions

## Requirements

- Node.js
- GitHub account, if you want to build the APK using GitHub Actions

## Run the server

```bash
npm start
The server listens on port 8080 by default. To choose another port:
PORT=3000 npm start
The server stores account and message data in the data directory.
Connect the Android app
Set the server address in the app’s profile and settings screen.

For an Android emulator, http://10.0.2.2:8080 points to the host computer. For phones and other networks, deploy the server to a host with a public HTTPS address.
Build the Android APK
1. Push the project to a GitHub repository.
2. Open the repository’s Actions tab.
3. Select Build Android APK and run the workflow.
4. When it finishes, download messenger-debug-apk from the run’s Artifacts.
Current limitations
This is an early prototype. Image messaging and avatar editing are not yet connected in the Android client. The private profile setting is stored by the server, but access controls for private profiles are not implemented yet.
