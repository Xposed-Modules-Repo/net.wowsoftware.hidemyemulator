# Hide My Emulator

![Hide My Emulator](images/thumbnail.png)

[![Download](https://img.shields.io/badge/Download-2D333B?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Xposed-Modules-Repo/net.wowsoftware.hidemyemulator/releases/latest) [![Latest Release](https://img.shields.io/badge/Latest%20Release-2F81F7?style=for-the-badge)](https://github.com/Xposed-Modules-Repo/net.wowsoftware.hidemyemulator/releases/latest)

An LSPosed module that hides your Android emulator, so apps think they run on a real phone.

Apps can tell when they run in an emulator or see root. Hide My Emulator makes them see one normal, real phone instead: the same phone in every detail, in the country you choose.

## Support / Discussion

- Website: [hidemyemulator.com](https://hidemyemulator.com)
- Install guide: [hidemyemulator.com/en/how-to-install](https://hidemyemulator.com/en/how-to-install/)
- Telegram: [t.me/hidemyemulator](https://t.me/hidemyemulator)
- Email: wowareofficial@gmail.com
- Live chat: the **Support** tab inside the app

## Requirements

- Android 9.0+ (API level 28 or newer)
- A rooted Android emulator (Magisk or another root method)
- A working LSPosed framework ([Vector](https://github.com/JingMatrix/Vector/releases) or LSPosed)
- An active Premium plan (see [Premium](#premium))

Tested on LDPlayer, BlueStacks, MuMu, Nox, MEmu and the Android Studio emulator. Any other emulator where you can install Magisk and LSPosed follows the same steps.

If you are not familiar with Xposed modules, this project may not be suitable for your setup.

## How It Works

You pick the apps. For those apps only, Hide My Emulator replaces what the emulator would reveal with the details of a real phone. Each part has its own switch, so you decide what gets hidden. Nothing else on the emulator changes.

## Feature List

### Thirteen protections, one switch each

- **Phone name and model** — Apps see a real phone brand and model, not an emulator.
- **Emulator settings and files** — Settings and files that only an emulator has are gone, just like on a real phone.
- **Sensors** — Sensors look like real phone parts, not the emulator's fake ones.
- **Battery** — Battery size, health and charging look like a real phone.
- **Touchscreen and keys** — The touchscreen and buttons carry real hardware names.
- **Phone radio** — The modem shows a normal phone version instead of nothing.
- **Camera** — Camera count and direction match a real phone.
- **Location** — The GPS position apps read matches the phone and country you chose, and so does the mobile network they see.
- **Graphics** — The graphics chip shows a real phone GPU, not the emulator's.
- **Processor** — Apps see a phone processor, not the PC chip the emulator runs on.
- **Root** — Magisk and other root tools stay out of sight, so root checks pass.
- **Xposed and LSPosed** — LSPosed and this module are hidden as well, so apps find nothing unusual.
- **VPN and proxy** — Most apps don't see that a VPN or proxy is on. Some can still notice it, especially on LDPlayer and BlueStacks.

### Pick the phone, pick the country

- **A library of real phones** — Your emulator can show itself as one of 24 real phones, from Android 9 to Android 16. The app suggests phones made for your emulator's Android version.
- **One country, everything follows** — Pick a country. The SIM carrier, phone number, language, time zone and location all change to match it.
- **Follow my IP** — With one tap, the time zone, language, location and SIM can match the country of your IP address.
- **Everything matches** — Model, Android version, chip, SIM, device name and device identifiers all describe the same phone, however an app checks.
- **Each emulator is its own phone** — Every emulator gets its own device codes and its own slightly different location, and keeps them after a restart.

Open **Device profile** from the phone card at the top of **Protection** on the **Status** tab.

### More

- **Pick your apps** — Choose which apps get the real-phone look. Turn each part on or off with one tap.
- **System Status** — The app shows at a glance whether LSPosed is active and whether the optional Proteus module is installed.
- **Emulator system apps hidden** — Apps that only an emulator ships do not show up in the app list that other apps can read.
- **Works on PC and x86 emulators** — The signs that an app is running on a PC processor are hidden too.
- **Ready for new Android** — Supports the newest Android devices and emulators, including 16 KB memory pages.
- **Nine languages** — English, 简体中文, Русский, Bahasa Indonesia, Hindi (Latin script), Français, Español, 한국어 and 日本語.

## Getting Started

1. Root your emulator and install LSPosed. The [install guide](https://hidemyemulator.com/en/how-to-install/) has step-by-step instructions for the Android Studio emulator, LDPlayer and BlueStacks.
2. Install the Hide My Emulator APK from [Releases](https://github.com/Xposed-Modules-Repo/net.wowsoftware.hidemyemulator/releases/latest). In LSPosed Manager, turn the module on and tick every app that should see a real phone.
3. Open Hide My Emulator, sign in with your HME account and get Premium.
4. On the **Status** tab, turn on the protections you want and tap **Apply**.
5. Force-stop the target app and open it again. It now sees a real phone.

Please restart your emulator after every update.

## Proteus (optional)

Proteus is an optional Zygisk module for Premium users. You do not need it. Flash it in your root manager and restart. Hide My Emulator then hands it the same phone details, so apps that dig deeper still see the same phone.

If you already have it, keep it up to date. The app tells you when Proteus needs an update, and Premium stops working until you update a Proteus that is too old.

It ships with the release: look for the Proteus zip in the Assets of each [release](https://github.com/Xposed-Modules-Repo/net.wowsoftware.hidemyemulator/releases/latest).

## Premium

Hide My Emulator is a paid module. There is no free plan: without Premium the protections stay locked.

One Premium plan unlocks everything, on as many emulators as you like.

- **On the website** — Create your HME account at [app.hidemyemulator.com](https://app.hidemyemulator.com/register) and pay there, then sign in to the app with the same account.
- **In the app** — Sign in and tap **Get Premium**.
- **Ways to pay** — PayPal or card, crypto or bank transfer, or Google Play through the [HME License](https://play.google.com/store/apps/details?id=com.wowsoftware.hmelicense) app.

See the current price at [hidemyemulator.com/en/#pricing](https://hidemyemulator.com/en/#pricing).

Premium includes every protection in the feature list, the phone and country choice, every update while Premium is on, and support by in-app chat, email and Telegram. It also works in [Hide My Android](https://www.hidemyandroid.com) once you link the two accounts, at no extra cost.

## Important Notice

System-level modification always carries risk.  
Please back up your emulator image and important data before use.

Some services also check on their own servers, so no tool can promise 100% forever.

## Disclaimer

Use at your own risk.  
By installing or using Hide My Emulator, you are solely responsible for how you use it.  
The developers are not responsible for misuse, violations of laws/platform policies, account penalties, data loss, instability, or bootloops.

## Ongoing Updates

Every release is published on the [Releases](https://github.com/Xposed-Modules-Repo/net.wowsoftware.hidemyemulator/releases) page with release notes. The app tells you when a new version is ready.

## Feature Requests

Found an app that still detects your emulator, or missing a feature? Tell us in the app's **Support** tab, on [Telegram](https://t.me/hidemyemulator) or by email.

---

From the makers of [Hide My Android](https://www.hidemyandroid.com).
