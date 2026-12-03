# Athanor beta

This repository is where test builds of **Athanor** are handed out. It holds only the app (as an APK file), the notes for
testers and the privacy page. The app's source code is not here and is not public.

## What Athanor is

Athanor is an Android app that runs a language model on your phone, so your chats stay on the phone. The part that runs the
model is called Aletheia. Every reply comes with a receipt: a record of which model made the reply, which tools it used, and
what the app could and couldn't check. A receipt shows what ran, not whether the answer is right. The model can still be wrong.

## Current round: Private Beta 1

- App version: **0.1.133** (versionCode 149)
- This round is **offline only**. Please use only the model on your phone and don't set up the online service (Groq).
- This is a test build. It is not finished, and some things will be slow or wrong.

## Download

Tap this link on your phone to download the APK:
**[Download Athanor Private Beta 1 (0.1.133)](https://github.com/Damien-Elliot-Smith/athanor-beta/raw/main/downloads/Athanor-0.1.133-enginetest.apk)**

The file is `Athanor-0.1.133-enginetest.apk` (15,047,228 bytes). It is also in the [downloads](downloads) folder.

## What you need

- An Android phone with Android 11 or newer.
- Free space for the model download: about 1.3 GB for Qwen3.5-2B (1,280,835,840 bytes), or about 2.7 GB for Qwen3.5-4B
  (2,740,937,888 bytes), plus room for the app.
- Wi-Fi for the one-time model download. After that, Athanor works without internet.

## Installing

1. Download the APK onto the phone.
2. Open it. Android may say it can't install apps from this source. If it does, tap Settings, allow it for the app you opened
   the file with (for example your browser or Files), then go back and tap Install.
3. Open Athanor. Its icon is a furnace.

To update later, install the new APK over this one. Don't uninstall first: uninstalling erases your chats and memories.

The full notes for testers are in [TESTER-NOTE.md](TESTER-NOTE.md).

## Checking the file (optional)

If you want to be sure the file you downloaded is the one published here, compare these fingerprints.

- APK SHA-256:
  `ff9c483d9fdb2fd731a63e7afd52dea21d9daae6c8679bd72153dc7aa4b560e8`
- Signing certificate SHA-256:
  `d66f668cd5120d6d4a4c341b369eb51ee603efa027493768b0d9690f16eb52b9`

Every Athanor build is signed with the same certificate. Android will only install a later build over this one if it carries
the same signature.

## Reporting a problem

In the app, open **Settings, Report a problem**. It explains what to write down, how to save a developer report without any
chat text in it, and the address to send it to. Athanor never sends reports by itself. You choose what to send.

## Privacy

See [PRIVACY.md](PRIVACY.md). It is the same text as the Privacy page inside the app.

## Licence

All rights reserved. Athanor is not open source. You may install and use these test builds to try the app and report
problems. You may not copy, change, redistribute or sell the app or any part of it.
