# Athanor Private Beta 1 (0.1.133): notes for testers

Thank you for trying Athanor. It runs a language model on your phone, so your chats stay on the phone. This is a test build. It is
not finished, and some things will be slow or wrong. Telling us when that happens is the most useful thing you can do.

## What you need

- An Android phone with Android 11 or newer.
- Free space for the model download: about 1.3 GB for Qwen3.5-2B (1,280,835,840 bytes), or about 2.7 GB for Qwen3.5-4B
  (2,740,937,888 bytes), plus room for the app.
- Wi-Fi for the one-time model download. After that, Athanor works without internet.

## Installing

1. Download `Athanor-0.1.133-enginetest.apk` onto the phone from the
   [Private Beta 1 download link](https://github.com/Damien-Elliot-Smith/athanor-beta/raw/main/downloads/Athanor-0.1.133-enginetest.apk).
2. Open it. Android may say it can't install apps from this source. If it does, tap Settings, allow it for the app you opened the
   file with (for example your browser or Files), then go back and tap Install.
3. Open Athanor. Its icon is a furnace.

To update later, install the new APK over this one. Don't uninstall first: uninstalling erases your chats and memories.

## First start and choosing a model

Three welcome pages explain the app. You can read them again later from Settings, Show the welcome again. On the last page, tap
Choose a model.

Athanor suggests a model based on your phone's memory:
- **Qwen3.5-4B** (about 2.7 GB) if it should fit. It gives better answers but is slower.
- **Qwen3.5-2B** (about 1.3 GB) otherwise. This one is for phones with less memory. If replies are very slow or the app closes on
  its own, switch to the 2B model.

Allow notifications when asked, so the download can carry on in the background. Long chats get slower as they grow, and the phone
can get warm while a reply is being written. Both are normal.

## Stay offline for this round

Athanor can also use an online service called Groq. **Please don't set it up for this test round.** Leave it alone and use only
the model on your phone. Nothing you type leaves the phone unless you turn on an online service yourself.

## What the receipt is

Every reply comes with a receipt, shown as the line under the reply. Tap it to open the receipt. It records how the reply was made:
- which model made it, and whether it ran on the phone or online;
- any tools it used, such as the clock or an alarm;
- what Athanor could check, and what it couldn't.

Receipts are kept in a chain on the phone, so a record that is changed later can be noticed. A receipt shows what ran, not whether
the answer is right: the model can still be wrong. If a receipt doesn't match what happened, please tell us. That is the kind of
problem we most want to hear about.

The app can't give medical, legal or money advice you should rely on. Please don't use it for those.

## Reporting a problem

In the app, open Settings, Report a problem. It shows these steps:
1. Write down what you did, what you expected, what happened, and roughly when. A screenshot helps.
2. Save a developer report: tap Open developer tests, then Run tests, save JSON. Leave "Include my chat and memory text" **off**,
   and the report holds no chat text, only how the app and the model are running. The report is saved in
   Documents/Athanor/Reports on the phone.
3. Email your note and the report file to the address on that page. You can tap Copy the email address.

Athanor never sends reports by itself. You choose what to send.

Please also tell us about anything that reads oddly, looks wrong, or takes longer than you'd expect.
