# Research Device & Emulator Setup

**Platform:** Hextree

**Module:** The Android Debug Bridge (adb)

**APK:** [Download adb_test_application.apk](https://storage.googleapis.com/hextree_prod_image_uploads/media/uploads/research-device-setup/adb_test_application.apk?28653649)

<img width="1481" height="452" alt="image" src="https://github.com/user-attachments/assets/507a4ed5-6d55-433a-9b0a-6dbea095206d" />

## Overview

In this challenge, I explored basic Android application analysis using ADB (Android Debug Bridge). The objective was to install the provided APK, identify its package name, discover and launch a hidden activity, and inspect application logs to retrieve all three flags.

## Steps
### 1. Installing the APK

After downloading the APK, I opened my Nox Android emulator and connected to it using ADB.

```
adb connect 127.0.0.1:62001
```

Then, I installed the APK using its file path:

```
adb install [APK_FILE_PATH]
```

<img width="1061" height="377" alt="image" src="https://github.com/user-attachments/assets/1fac1ac0-befa-4335-9245-a265168ea79e" />

Note:

***The APK did not work when I tested it on Android 7, so make sure your emulator
is running Android 12 or a newer version.***


After installation, I opened the application manually from the emulator.

<img width="525" height="485" alt="image" src="https://github.com/user-attachments/assets/bcddd4f6-de69-4248-b450-fb16a0194c6a" />


The application displayed the first flag:

```
HXT{Ready-to-Android}
```
<img width="372" height="131" alt="Screenshot 2026-12-01 204637" src="https://github.com/user-attachments/assets/1172e385-8504-45b6-a344-1b750f12b225" />

### 2. Identifying the Package Name

To identify the installed application's package name, I listed all third-party packages:

```
adb shell pm list packages -3
```

I found the following package:

```
io.hextree.adbtestapplication
```

<img width="708" height="72" alt="image" src="https://github.com/user-attachments/assets/3e917ce4-d632-40a0-a845-10c5aeebe6ee" />

### 3. Discovering Hidden Activities

Next, I inspected the application's package information to discover its activities, including activities that might not be accessible through the normal application interface.

```
adb shell dumpsys package io.hextree.adbtestapplication
```

While examining the output, I discovered a hidden activity:

```
io.hextree.adbtestapplication/.HiddenActivity
```
<img width="1326" height="621" alt="image" src="https://github.com/user-attachments/assets/afd3464b-7e0b-40b2-aed2-ba9017813f8b" />

### 4. Launching the Hidden Activity

Since I had identified the hidden activity, I used ADB Activity Manager (am) to launch it directly:

```
adb shell am start io.hextree.adbtestapplication/.HiddenActivity
```

The activity successfully opened in the emulator and revealed the second flag:

```
HXT{not-so-hidden-activity}
```

<img width="723" height="262" alt="Screenshot 2026-12-01 205045" src="https://github.com/user-attachments/assets/04237564-3a03-4272-95a5-33a6f6b6d987" />

### 5. Retrieving the Flag from Logcat

The challenge then indicated that another flag was available in the application logs.

Android provides logcat to display system and application log messages.

I used the following command to filter the output and display only messages with the MainActivity tag at verbose level:

```bash
adb logcat "MainActivity:V *:S"
```

Where:
- "MainActivity:V" : displays messages from the MainActivity tag with verbose priority and higher(like info, debug,and etc).
- "*:S" : Hides log messages from all other tags.

After running the command, I found the third and final flag:

```
HXT{log-all-the-cats}
```

<img width="1426" height="87" alt="image" src="https://github.com/user-attachments/assets/a265b258-41dd-42b6-a460-c8c02fd2f9ac" />


Alhamdulillah, I successfully completed the module and retrieved all three flags.

## Flags

| Flag | Discovery Method |
|---|---|
| HXT{Ready-to-Android} | Opening the application |
| HXT{not-so-hidden-activity} | Launching the hidden activity |
| HXT{log-all-the-cats} | Filtering application logs using Logcat |

----
[The Module link](https://app.hextree.io/courses/research-device-setup/the-android-debug-bridge-adb)

See you in the next writeup!

سبحانك اللهم وبحمدك، أشهد أن لا إله إلا أنت، أستغفرك وأتوب إليك.
