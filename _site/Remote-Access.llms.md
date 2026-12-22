# Science Operations Remote Access

A step-by-step guide to Evergreen’s MyWorkstation service

Author

David Geeraerts

Published

December 22, 2026

![](./assets/images/RDP-gemini-mermaid-final.svg)

## 1 Overview

Use Evergreen’s [MyWorkstation](https://myworkstation.evergreen.edu) service to connect to Science Operations Gateway computer [SC-Fire](#sc-fire). Once connected to SC-Fire, you can RDP into other computers on the network. E.g. You can remote into mini-HPC system SC-CAL-R-00

> **CAUTION:**
>
> Don’t bring down the network with your personal device, so if you have your work computer, use that. Otherwise make sure your personal device is up to date with the latest security patches.

> **NOTE:**
>
> - RDP Gateway to other computers on the LAN.
> - On the office network.
> - Runs Gigatrak Testing & Development instance.

### 1.1 At a glance

1.  Non-Windows devices: Ensure you have necessary apps installed (Windows App for Mac, Remote Desktop for Chromebook).
2.  Sign in to [MyWorkstation](https://myworkstation.evergreen.edu).
3.  Launch Workstation from [MyWorkstation](https://myworkstation.evergreen.edu) and open the downloaded `.rdp` file.
4.  Sign out or disconnect from the remote Windows session when you’re finished.

> **WARNING:**
>
> **RDP files are time sensitive and expire after a period of time.** If you try to use an expired RDP file, you will need to download a new one from the MyWorkstation portal. RDP files are used to establish a remote desktop connection to a Windows machine. They contain the necessary information to connect to the remote computer, such as the IP address, port number, and authentication details.

## 2 Before you begin

> **IMPORTANT:**
>
> [Microsoft MFA (multi-factor authentication)](https://portal.microsoft.com/) is required for Evergreen accounts using the [MyWorkstation service](https://myworkstation.evergreen.edu).
>
> ***All browsers should work, but if you run into an issue/error, try another browser.***
>
> [TABLE]
>
> - boutique browsers {Brave, Vivaldi, LadyBird} may work, but are not officially supported.
> - Mac users should note that ***Safari*** uses WebKit, which is older than the other engines and may not support all features.

> **NOTE:**
>
> - Easiest is to use the [Microsoft Authenticator](https://play.google.com/store/apps/details?id=com.azure.authenticator&hl=en-US) app on your phone.
> - It’s possible to use Google Authenticator, but that requires additional setup. See your [System Administrator](https://github.com/DavidGeeraerts) for guidance.

> **NOTE:**
>
> - Easiest is to use the [Microsoft Authenticator](https://www.microsoft.com/en-us/security/authenticator/mobile-app?ocid=authenticator_marketing_qrcode#) app on your phone.

## 3 Prepare your computer for remote desktop protocol (RDP)

> **NOTE:**
>
> Windows includes a Remote Desktop client. No separate app installation is normally required.

> **NOTE:**
>
> **Install Windows App from the Apple App Store before connecting.** The app was previously called Microsoft Remote Desktop.
>
> [Get Windows App from the Mac App Store](https://apps.apple.com/us/app/windows-app/id1295203466?mt=12)
>
> After you launch a workstation from MyWorkstation, open the downloaded `.rdp` file with **Windows App**. If macOS asks which app to use, select Windows App.

> **NOTE:**
>
> The original handout points Chromebook users to Microsoft’s **Remote Desktop (Preview)** app on Google Play. App names and availability can change, so check [Evergreen’s MyWorkstation guidance](https://helpwiki.evergreen.edu/wiki/index.php/Guidelines_for_Using_MyWorkstation) for current Chromebook instructions before installing or connecting.
>
> [Open the Remote Desktop app listing on Google Play](https://play.google.com/store/apps/details?id=com.microsoft.rdc.androidx)

## 4 Connect to a workstation

### 4.1 Open the MyWorkstation portal

In a browser, go to [myworkstation.evergreen.edu](https://myworkstation.evergreen.edu).

Use your `@evergreen.edu` account to sign in.

### 4.2 2. Sign in and verify your identity

Enter your Evergreen account password. Complete MFA; this will require using the authentication app, or other method available from Microsoft, to verify your identity.

![](./assets/images/M365-Login-Window.jpg)

MFA

> **NOTE:**
>
> If you are already signed into Microsoft 365 on your device, you may not be prompted for your password or MFA. If you are prompted, follow the instructions to complete the sign-in process.

### 4.3 Launch the workstation

Select **Access workstation** (or the workstation tile you need, such as a two-monitor option if one is available). The portal downloads a Remote Desktop connection file with the `.rdp` extension.

![](./assets/images/TESC-Access-Workstation.jpg)

> **TIP:**
>
> If you don’t see the download, check your browser’s download list or your device’s **Downloads** folder.

![](./assets/images/RDP-File.jpg)

#### 4.3.1 Open the connection file

- **Windows:** Open the downloaded `.rdp` file to start Remote Desktop Connection.
- **Mac:** Open the `.rdp` file with **Windows App**.
- **Chromebook:** Follow the current Evergreen Chromebook instructions linked above.

### 4.4 Confirm the connection

Your device may display a publisher or certificate confirmation before connecting. Continue only if you started this connection from the official MyWorkstation portal and the prompt matches the connection you expect. If anything looks unexpected, cancel and contact Evergreen support rather than approving it.

> **WARNING:**
>
> Depending on your device security settings, you may see a warning about opening the RDP file. This is normal for RDP connections.
>
> ![](./assets/images/RDP-Warning.jpg)

> **WARNING:**
>
> You will receive a warning about the certificate for the remote computer. This is normal for RDP connections. If you started this connection from the official MyWorkstation portal and the prompt matches the connection you expect, you can continue.
>
> ![](./assets/images/RDP-Certificate.jpeg)

### 4.5 Work in the remote desktop

> **NOTE:**
>
> From SC-Fire, you can RDP to other computers on the network.
>
> - For example, you can remote into mini-HPC system SC-CAL-R-00.
> - you can remote into SSC Staff computers.

> **WARNING:**
>
> - Files and applications inside the remote session may be separate from those on your own device. Save your work to an approved location you can access later.
> - Your desktop shortcuts and internet bookmarks will not be accessible in SC-Fire and will need to be saved to your OneDrive folder prior to using the RDP.
> - Save your work to an approved location you can access later. OneDrive is a good choice for saving files you want to access later from your own device.

### 4.6 Microsoft OneDrive

- If you see OneDrive in the system tray greyed out, it means you are not logged into OneDrive. You will need to log in to use OneDrive. ![OneDrive greyed out](./assets/images/OneDrive-system-tray.jpg)

- If you don’t see OneDrive in the system tray, open it from the Windows start menu. You will need to log in to use OneDrive.

![](./assets/images/OneDrive-app.jpg)

OneDrive App

- Log into OneDrive with your Evergreen account. You may need to verify your identity with MFA.

> **WARNING:**
>
> - Files saved to the desktop while using the RDP will be accessible on a future RDP session but will not be available on your desktop from other devices. Save files to OneDrive or another approved location if you want to access them later from your own device.

### 4.7 Standard Applications on SC-Fire

#### 4.7.1 SumatraPDF

![PDF Reader](./assets/images/Sumatra-PDF.jpg) - PDF Reader

#### 4.7.2 IRfanview

![Image Viewer](./assets/images/Irfanview.jpg) - Image Viewer

## 5 Tips & Tricks (Best Practices)

- Clipboard should be available between your local device and the remote desktop. Copy and paste text or files as needed.
- If you rely heavily on browser bookmarks, consider setting up an account with the browser provider (e.g., Firefox, Chrome) and signing in to sync bookmarks across devices. This will allow you to access your bookmarks from the remote desktop.

## 6 Sign out or disconnect when finished

- ***Sign out*** will close (terminate) all programs and end the session. You will need to start a new session next time you connect.
- ***Disconnect*** will leave programs running on the remote computer. You can reconnect later to continue your work.

## 7 Troubleshooting

| What happened | What to try |
|----|----|
| The portal won’t open | Check your internet connection and confirm the address is `myworkstation.evergreen.edu`. |
| You can’t complete sign-in | Confirm you’re using your Evergreen account and the verification method registered to it. Use Evergreen’s account-help resources if access or verification details need updating. |
| No `.rdp` file appeared | Check your browser’s downloads and allow downloads from the MyWorkstation portal. Then select the workstation tile again. |
| The `.rdp` file won’t open on Mac | Confirm **Windows App** is installed from the Mac App Store, then open the file with Windows App. |
| A publisher or certificate prompt looks unfamiliar | Cancel the connection. Reopen MyWorkstation using the official link and try again; contact Evergreen support if the warning persists. |
| The remote desktop is covering your screen | Use the remote desktop toolbar to minimize it and return to your local desktop. |
