# Science Operations Remote Access

A step-by-step guide to Evergreen’s MyWorkstation service

Author

David Geeraerts

Published

December 16, 2026

Use Evergreen’s [MyWorkstation](https://myworkstation.evergreen.edu) portal to connect to Science Operations Gateway computer [SC-Fire](#sc-fire). Once connected to SC-Fire, you can RDP into other computers on the network.

> **CAUTION:**
>
> - RDP Gateway to other computers on the LAN.
> - On the office network.
> - Runs Gigatrak Testing & Development instance.

> **NOTE:**
>
> 1.  Non-Windows devices: Ensure you have necessary apps installed (Windows App for Mac, Remote Desktop for Chromebook).
> 2.  Sign in to [MyWorkstation](https://myworkstation.evergreen.edu).
> 3.  Launch a workstation and open the downloaded `.rdp` file.
> 4.  Sign out or disconnect from the remote Windows session when you’re finished.

## 1 Before you begin

> **IMPORTANT:**
>
> MFA (multi-factor authentication) is required for Evergreen accounts using the MyWorkstation portal.

> **NOTE:**
>
> - Easiest is to use the [Microsoft Authenticator](https://play.google.com/store/apps/details?id=com.azure.authenticator&hl=en-US) app on your phone.
> - It’s possible to use Google Authenticator, but that requires additional setup. See your [System Administrator](https://github.com/DavidGeeraerts) for guidance.

> **NOTE:**
>
> - Easiest is to use the [Microsoft Authenticator](https://www.microsoft.com/en-us/security/authenticator/mobile-app?ocid=authenticator_marketing_qrcode#) app on your phone.

## 2 Prepare your computer for remote desktop protocol (RDP)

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

## 3 Connect to a workstation

### 3.1 1. Open the MyWorkstation portal

In a browser, go to [myworkstation.evergreen.edu](https://myworkstation.evergreen.edu).

Use your `@evergreen.edu` account to sign in.

### 3.2 2. Sign in and verify your identity

Enter your Evergreen account password. Complete MFA; this will require using the authentication app, or other method available from Microsoft, to verify your identity.

![](./assets/images/M365-Login-Window.jpg)

MFA

### 3.3 3. Launch the workstation

Select **Access workstation** (or the workstation tile you need, such as a two-monitor option if one is available). The portal downloads a Remote Desktop connection file with the `.rdp` extension.

![](./assets/images/TESC-Access-Workstation.jpg)

> **TIP:**
>
> If you don’t see the download, check your browser’s download list or your device’s **Downloads** folder.

![](./assets/images/RDP-File.jpg)

### 3.4 4. Open the connection file

- **Windows:** Open the downloaded `.rdp` file to start Remote Desktop Connection.
- **Mac:** Open the `.rdp` file with **Windows App**.
- **Chromebook:** Follow the current Evergreen Chromebook instructions linked above.

### 3.5 5. Confirm the connection

Your device may display a publisher or certificate confirmation before connecting. Continue only if you started this connection from the official MyWorkstation portal and the prompt matches the connection you expect. If anything looks unexpected, cancel and contact Evergreen support rather than approving it.

![](./assets/images/RDP-Warning.jpg)

![](./assets/images/RDP-Certificate.jpeg)

### 3.6 6. Work in the remote desktop

> **NOTE:**
>
> From SC-Fire, you can RDP to other computers on the network.

> **NOTE:**
>
> Files and applications inside the remote session may be separate from those on your own device. Save your work to an approved location you can access later.

### 3.7 7. Applications

#### 3.7.1 SumatraPDF

![](./assets/images/Sumatra-PDF.jpg) - PDF Reader

#### 3.7.2 IRfanview

![](./assets/images/Irfanview.jpg) - Image Viewer

## 4 Sign out or disconnect when finished

- Sign out will close (terminate) all programs and end the session. You will need to start a new session next time you connect.
- Disconnect will leave programs running on the remote computer. You can reconnect later to continue your work.

## 5 Troubleshooting

| What happened | What to try |
|----|----|
| The portal won’t open | Check your internet connection and confirm the address is `myworkstation.evergreen.edu`. |
| You can’t complete sign-in | Confirm you’re using your Evergreen account and the verification method registered to it. Use Evergreen’s account-help resources if access or verification details need updating. |
| No `.rdp` file appeared | Check your browser’s downloads and allow downloads from the MyWorkstation portal. Then select the workstation tile again. |
| The `.rdp` file won’t open on Mac | Confirm **Windows App** is installed from the Mac App Store, then open the file with Windows App. |
| A publisher or certificate prompt looks unfamiliar | Cancel the connection. Reopen MyWorkstation using the official link and try again; contact Evergreen support if the warning persists. |
| The remote desktop is covering your screen | Use the remote desktop toolbar to minimize it and return to your local desktop. |
