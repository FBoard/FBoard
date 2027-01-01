# FBoard — Ultra-Lightweight Offline Android Keyboard

**FBoard** is a fast, ultra-lightweight, and completely offline Android keyboard designed for speed, simplicity, and distraction-free typing. Built to stay under **400 KB**, FBoard launches instantly, uses virtually zero RAM or battery, and gives you everything you need for clean everyday text input without bloat.

> **Official Distribution Repository:** This repository hosts official signed APK builds and release notes for FBoard. Download the latest release from the **[Releases](https://github.com)** page.

---

## Table of Contents

1. [Overview & Design Philosophy](#overview--design-philosophy)
2. [Key Features](#key-features)
3. [Keyboard Layout & Input Behavior](#keyboard-layout--input-behavior)
4. [Clipboard & Text Input Utilities](#clipboard--text-input-utilities)
5. [Font Styles & Customization](#font-styles--customization)
6. [Privacy & Offline Security](#privacy--offline-security)
7. [Technical Specifications & Compatibility](#technical-specifications--compatibility)
8. [Installation & Setup Guide](#installation--setup-guide)
9. [Permissions Explained](#permissions-explained)
10. [Troubleshooting & FAQ](#troubleshooting--faq)
11. [Release & Update Policy](#release--update-policy)
12. [Publisher & Contact](#publisher--contact)

---

## Overview & Design Philosophy

Modern Android keyboards have grown into massive apps exceeding 50 MB–150 MB, packed with heavy background services, cloud telemetry, and unnecessary clutter that slow down typing. **FBoard** takes the exact opposite approach:

* **Under 400 KB APK Size:** Downloads in less than a second and leaves your device storage free.
* **Zero Input Lag:** Engineered for instant key registration and responsive touch feedback on both flagship phones and older Android devices.
* **100% Offline Operation:** Works completely without an internet connection—no cloud dependencies, no syncing delays, and no background data usage.
* **Pure Typing Focus:** Designed intentionally without bloated emoji panels, sticker stores, or predictive pop-up bars that crowd the screen.

---

## Key Features

* **Ultra-Compact Footprint:** Full-featured Android input method packaged in an APK under 400 KB.
* **Clean English QWERTY Layout:** Familiar, well-spaced key layout optimized for fast, accurate typing.
* **Built-In Clipboard Support:** Quickly access and paste copied text directly while typing without switching apps.
* **Built-In Font Styles:** Switch between stylish text fonts directly from the keyboard to customize messages, bios, and posts on the fly.
* **Quick `@` Symbol Access:** Dedicated `@` key placed right on the number/symbol tab for fast email and username entry.
* **Distraction-Free Interface:** Clean, uncluttered key grid with no emoji keyboard bloat or intrusive predictive suggestion bars.
* **Broad Android Version Support:** Runs smoothly across modern Android versions as well as older devices starting from Android 7.0 (Nougat).

---

## Keyboard Layout & Input Behavior

FBoard keeps key placement predictable so muscle memory works immediately:

* **Primary Letter Layer:** Standard English `QWERTY` character grid with responsive Shift/Caps toggle and dedicated Backspace and Enter keys.
* **Number & Symbol Layer:** Single-tap switch to digits (`0–9`), punctuation, and common symbols, featuring direct placement of the `@` symbol for rapid email typing.
* **Consistent Key Spacing:** Balanced touch targets reduce accidental taps on adjacent keys during fast typing.
* **Instant Keyboard Switching:** Uses the standard Android Input Method service, allowing seamless switching between FBoard and any other installed keyboard from your navigation bar or notification shade.

---

## Clipboard & Text Input Utilities

FBoard includes practical built-in tools to speed up everyday text entry:

* **Integrated Clipboard Access:** Paste recently copied text snippets, links, and codes directly from the keyboard interface without leaving your current app.
* **One-Tap Insertion:** Insert copied text into forms, chats, browsers, and search bars in a single tap.
* **Smooth Text Entry:** Reliable character input across messaging apps, web browsers, email clients, and system search fields.

---

## Font Styles & Customization

Stand out in chats, social media bios, and comments without installing separate font-generator apps:

* **Built-In Font Switcher:** Toggle between multiple built-in Unicode font styles directly from FBoard while you type.
* **Works Everywhere:** Styled characters are standard Unicode text, meaning they display properly across messaging platforms, social apps, and browsers without requiring the recipient to install anything.
* **Instant Return to Standard Text:** Switch back to normal English QWERTY characters anytime with a single tap.

---

## Privacy & Offline Security

Your typing stays strictly on your device:

* **No Internet Permission Required:** FBoard operates 100% offline and cannot transmit keystrokes or clipboard text over the network.
* **No Analytics or Ads:** Contains zero advertising SDKs, zero trackers, and zero third-party telemetry libraries.
* **Local Execution Only:** Every keypress, font transformation, and clipboard paste happens locally on your Android device.

---

## Technical Specifications & Compatibility

| Specification | Details |
| :--- | :--- |
| **App Name** | FBoard |
| **APK File Size** | Under 400 KB (~389 KB) |
| **Minimum Android Version** | Android 7.0 (Nougat / API 24) |
| **Target Android SDK** | Android 15 (API 35) |
| **Device Support** | Android Smartphones & Tablets |
| **Network Requirement** | None (100% Offline) |
| **Developer / Publisher** | Startel Communications |

---

## Installation & Setup Guide

Follow these steps to download, install, and enable FBoard on your Android device:

### Step 1: Download the APK
1. Open the **[Releases](https://github.com)** page of this repository.
2. Find the **Latest** release at the top of the list.
3. Under **Assets**, tap the `.apk` file to download it to your device.

### Step 2: Allow Installation from Your Browser or File Manager
1. Tap the downloaded `.apk` file from your browser's **Downloads** menu or your phone's **Files** app.
2. If Android displays *"For your security, your phone is not allowed to install unknown apps from this source"*:
   * Tap **Settings** on the pop-up dialog.
   * Turn **Allow from this source** ON.
   * Press **Back** and tap **Install**.

### Step 3: Enable & Activate FBoard
1. Open **FBoard** from your app drawer (or go to **Android Settings -> System -> Languages & input -> On-screen keyboard**).
2. Tap **Manage on-screen keyboards** and toggle **FBoard** ON.
3. Tap **OK** on Android's standard input method confirmation prompt.
4. Open any app with a text box, tap the **Keyboard Switcher icon** at the bottom corner of your screen (or pull down the notification shade), and select **FBoard**.

---

## Permissions Explained

FBoard follows the principle of least privilege and avoids intrusive device permissions:

* **Standard Input Method Service (`BIND_INPUT_METHOD`):** System-level Android binding required for any keyboard app to render keys and send characters to active text fields.
* **No Sensitive Data Access:** FBoard does **not** request access to your Camera, Microphone, Contacts, Location, Call Logs, or SMS messages.

---

## Troubleshooting & FAQ

### Why does Android show a warning when I enable FBoard?
Android displays a standard system security notice whenever you enable *any* third-party keyboard (including Gboard or SwiftKey), warning that input methods can read typed text. FBoard runs completely offline and never collects or transmits anything you type.

### Why did my phone switch back to my previous keyboard after a reboot or screen lock?
* Make sure **FBoard** remains toggled ON under **Settings -> System -> Languages & input -> On-screen keyboard**.
* On phones with strict background battery optimization (such as Xiaomi, Samsung, Oppo, Vivo, or Realme), open **App Info -> FBoard -> Battery** and choose **Unrestricted** so the system does not stop the keyboard service in the background.

### Why does my browser say "File might be harmful" when downloading an APK?
Mobile browsers automatically display this standard warning for every `.apk` file downloaded outside the Google Play Store. Always make sure you download FBoard directly from this official GitHub Releases page.

---

## Release & Update Policy

* **Official Releases Only:** Download FBoard exclusively from the **[GitHub Releases](https://github.com/FBoard/FBoard.git)** tab of this repository to ensure you receive genuine signed APK builds.
* **Updating to a New Version:** Download the latest `.apk` release and install it directly over your current version—Android will update FBoard in place without needing to uninstall first.
* **Active Release Retention:** Older APK versions may be removed when new builds are published so users always download the cleanest, most compatible release.

---

## Publisher & Contact

* **Official Releases:** [FBoard on GitHub](https://github.com/FBoard/FBoard.git)
* **Publisher:** The FBoard Team
* **Contact Email:** `shihabrahmansajid618@gmail.com`
* > [!NOTE]
> **Installation Notice (Android 8.0+ / 2027 Developer Verification)**
>
> **FBoard** is an independent, closed-source Android app distributed for free without corporate developer registration. Because it is not registered with Google's paid developer verification program, **some Android phones (depending on your region) may block the standard installation** with an *"App from an unverified developer"* message.
>
> **This does not mean the APK is broken or unsafe.** If your phone installs it normally, you can ignore this notice.
>
> **What happens if you do NOT turn on the setting below:**
> * Android will completely block the installation with no **"Install anyway"** button.
> * Simply unlocking Developer Options or starting the setup without waiting the full 24 hours and turning the toggle **ON** will still block the APK (and any future updates).
>
> If Android blocks the installation, you can still install FBoard using either method below:
>
> ### Option 1: Instant Install via Shizuku (No 24-Hour Wait)
> 1. Install **Shizuku** and an ADB installer app (such as **Install with Options** or **App Manager**) on your phone.
> 2. Start Shizuku via Wireless Debugging and select the **FBoard APK** to install immediately.
>
> ### Option 2: Built-In Android Developer Options Toggle
> 1. Open **Settings > About phone** and tap **Build number** 7 times to unlock Developer Options.
> 2. Go to **Settings > System > Developer options** and turn on **Allow apps from unverified developers**.
> 3. Restart your phone and wait out Android's one-time **24-hour security delay**.
> 4. Return to **Developer options**, confirm the toggle with your PIN/fingerprint to actually turn it **ON**, and tap **Install anyway** when opening the FBoard APK.

