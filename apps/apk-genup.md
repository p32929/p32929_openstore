---
title: APK GenUp
icon: screenshots/apk-genup/icon.png
screenshots:
  - screenshots/apk-genup/1.png
  - screenshots/apk-genup/2.png
  - screenshots/apk-genup/3.png
  - screenshots/apk-genup/4.png
category: Developer Tools
kind: personal
summary: Desktop app that builds and signs your Android apps (Flutter, React Native, Expo, native) with your own keys and sends them to Google Play
tags: [Android build, APK, App Bundle, Keystore, Google Play, Flutter, Expo, Windows, macOS, Linux]

platforms:
  Windows:
    - version: "1.0.1"
      date: 2026-12-23
      changelog: First Windows and Linux release, same features as the Mac app
      url: https://github.com/p32929/p32929_openstore/releases/tag/apk-genup
  MacOS:
    - version: "1.0.1"
      date: 2026-12-23
      changelog: Light and dark themes, build history and insights
      url: https://github.com/p32929/p32929_openstore/releases/tag/apk-genup
  Linux:
    - version: "1.0.1"
      date: 2026-12-23
      changelog: First Windows and Linux release, same features as the Mac app
      url: https://github.com/p32929/p32929_openstore/releases/tag/apk-genup
---

APK GenUp is a desktop app for Windows, Mac and Linux for building, signing and publishing Android apps without typing commands. Add your project, pick your signing key, press Build, and get a signed APK or App Bundle. It works with native Android, Flutter, React Native and Expo projects.

I made it because building a release meant remembering a different command, keystore and version number for every app. Now it is one window.

1. **Signed builds in one click:** build an APK to install on phones, or an App Bundle (.aab) for the Play Store, signed with the key you choose. Check the version name and build number before it starts.
2. **Your signing keys in one place:** add the keystores you already have, or create a new one, and see which apps use each key. It warns you when a key file is missing.
3. **Google Play upload:** send a build to the internal, alpha, beta or production track.
4. **Build history:** every build with its result, version, key and where the file is, so you can find an old build fast.
5. **Insights:** how many builds you made, how often they succeed, what you publish and a calendar of your build days.
6. **Light and dark themes.**

Great for Android and Flutter developers who ship more than one app.

Good to know: APK GenUp needs the usual build tools for your project (for example the Android SDK, Flutter or Node) already installed on your computer. The app is not signed with a paid certificate, so Windows and macOS may warn you the first time (see below).

## Install

1. **Windows:** download the `.zip`, unzip it and double-click `APK GenUp.exe`. If SmartScreen warns you, click More info, then Run anyway.
2. **Mac (Apple Silicon and Intel):** download the `.dmg`, open it and drag APK GenUp onto Applications. The first time, right-click the app and choose Open, or open System Settings, Privacy & Security and click Open Anyway.
3. **Linux:** download the `.AppImage`, run `chmod +x APK-GenUp-1.0.1-linux-x86_64.AppImage`, then double-click it or run it. For ARM computers use the `.tar.gz` and run `apk-genup` inside.

Want a build tool that fits the way you ship apps? Contact me through my portfolio: https://p32929.github.io
