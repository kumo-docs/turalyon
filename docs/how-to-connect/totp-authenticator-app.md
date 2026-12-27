---
title: Use the Turalyon Authenticator app
sidebar_label: Turalyon Authenticator app
description: Install Turalyon Authenticator, an open-source TOTP app for Android and iOS, connect it to Turalyon, and import accounts from other authenticator apps.
keywords: [authenticator, 2fa, TOTP, MFA]
authors: [IZUMI-Zu]
---

This guide explains how to install [Turalyon Authenticator](https://app.casdoor.ai/), connect it to your Turalyon instance, and move accounts from other authenticator apps into it.

---

#### Learning outcomes

- Install the app on Android or build it for iOS.
- Connect the app to Turalyon and sync accounts.
- Import accounts from Google Authenticator and Microsoft Authenticator.

#### What you need

- An Android or iOS device
- To sync accounts: a Turalyon instance and an account on it

---

## About Turalyon Authenticator

Turalyon Authenticator is an open-source app ([source code](https://github.com/casdoor/casdoor-authenticator)) for time-based one-time passwords (TOTP), like Google Authenticator and Microsoft Authenticator. It is a second factor for multi-factor authentication (MFA).

A TOTP code is computed from a secret that the app shares with the service and from the current time ([RFC 6238](https://tools.ietf.org/html/rfc6238)). A code is valid for 30 seconds, and the app needs no network connection to generate it.

| Feature | Description |
|---|---|
| MFA | Generates TOTP codes for any service that supports them |
| Offline use | Generates codes without an internet connection |
| Sync | Syncs accounts between devices through Turalyon |
| Privacy | Encrypts the stored data |

| Android | iOS |
|---------|-----|
| ![android](/img/totp-authenticator-app/android.png) | ![ios](/img/totp-authenticator-app/ios.png) |

## Install the app

- **Android**: [Download the latest APK](https://github.com/casdoor/casdoor-authenticator/releases/latest/download/casdoor-authenticator.apk), or choose a version on the [Releases page](https://github.com/casdoor/casdoor-authenticator/releases).
- **iOS**: The app isn't on the App Store yet. [Build it from source](https://github.com/casdoor/casdoor-authenticator#building-from-source).

## Turn on account storage in Turalyon

This step is optional. To store the TOTP accounts of the app in Turalyon, so that they sync between devices, add **MFA accounts** to the **Account items** of the organization in the Turalyon admin console.

![MFA accounts setting in Turalyon](/img/totp-authenticator-app/mfa-account-setting.png)

## Connect the app to Turalyon

Open the app and connect in one of three ways:

| Method | Steps |
|--------|--------|
| **Manual** | Tap **Enter Server Manually**, enter server URL, client ID, and organization name, then sign in. |
| **QR code** | Tap **Scan QR Code**, scan the QR from **My Account** → **MFA accounts** on the Turalyon server. |
| **Demo** | Tap **Try Demo Server** to use the preconfigured demo instance. |

![Connection options in the app](/img/totp-authenticator-app/login.png)

The app now shows your TOTP codes, and you can add and manage accounts.

## Import accounts from another app {#migration-from-other-authenticators}

### Import from Google Authenticator

1. In Google Authenticator, open the menu and tap **Transfer accounts**.
1. Select the accounts and tap **Export**. Google Authenticator shows a QR code.

   ![Export screen of Google Authenticator](/img/totp-authenticator-app/google-export.png)

1. In Turalyon Authenticator, scan the QR code.

   ![Recording of the import from Google Authenticator](/img/totp-authenticator-app/import-totp-google.gif)

### Import from Microsoft Authenticator

This import works on Android only and needs root access, because the data of Microsoft Authenticator is in the private directory `/data/data/com.azure.authenticator/databases/`.

1. On the device with Microsoft Authenticator, copy the `PhoneFactor` database file from that directory.
1. In Turalyon Authenticator, open the import menu and tap **Import from Microsoft Authenticator**.
1. Select the `PhoneFactor` file. The app imports the TOTP accounts.

   ![Recording of the import from Microsoft Authenticator](/img/totp-authenticator-app/import-totp-microsoft.gif)

## See also

- [Multi-factor authentication](/docs/user/multi-factor-authentication)
- [MFA items](/docs/organization/mfa-items)
