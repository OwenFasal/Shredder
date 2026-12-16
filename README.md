<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.png">
    <img alt="The Shredder" src="assets/banner-dark.png" width="100%">
  </picture>
</p>

<h3 align="center">Product videos, made and published while you sleep.</h3>

<p align="center">
  The Shredder turns marketplace products into finished review videos and posts them to your
  YouTube channels on a schedule. It runs on your own computer, with your own accounts.
</p>

<p align="center">
  <a href="https://github.com/OwenFasal/Shredder/releases/latest"><img alt="Download for macOS (Apple Silicon)" src="https://img.shields.io/badge/Download-macOS%20%C2%B7%20Apple%20Silicon-16161A?style=for-the-badge&logo=apple&logoColor=white&labelColor=FF6A2B"></a>
  &nbsp;
  <a href="https://github.com/OwenFasal/Shredder/releases/latest"><img alt="Download for Windows (x64)" src="https://img.shields.io/badge/Download-Windows%20%C2%B7%20x64-16161A?style=for-the-badge&logo=windows&logoColor=white&labelColor=FF6A2B"></a>
</p>

<p align="center">
  <a href="https://github.com/OwenFasal/Shredder/releases/latest"><img alt="Latest version" src="https://img.shields.io/github/v/release/OwenFasal/Shredder?style=flat-square&label=latest&color=FF6A2B&labelColor=16161A"></a>
  <a href="GUIDE.md"><img alt="User guide" src="https://img.shields.io/badge/guide-how%20it%20works-B9BCC2?style=flat-square&labelColor=16161A"></a>
</p>

---

## What it does

You pick the products. The Shredder does the rest, one video at a time:

| | |
|---|---|
| **Allocate** | Finds products on the marketplaces your licence covers, from a search term you choose or one the AI suggests. |
| **Queue** | Lines up the products to turn into videos next. |
| **Shred** | Collects the product images, writes a short review with AI, records a voice-over, renders a 1080p video and makes a thumbnail. |
| **Upload** | Publishes finished videos to your YouTube channels, each within its own daily limit (up to 95 a day per channel). |

Turn on **Automation** and it runs every day at the times you set: it shreds new videos, uploads
them, tops up the stock and backs up your data, while you get on with something else.

Also inside: a video **Library**, a **Health** check that catches broken or unsafe videos before
they go out, a live **Activity** log, local and Dropbox **Backups**, and built-in **Help**.

## Download

Always get The Shredder from the [**latest release**](https://github.com/OwenFasal/Shredder/releases/latest).

| Computer | File to download | Needs |
|---|---|---|
| **Mac** with Apple Silicon (M1 or newer) | `The-Shredder_<version>_aarch64.dmg` | macOS 27 or later (for now) |
| **Windows** PC, 64-bit | `The-Shredder_<version>_x64-setup.exe` | Windows 10 or Windows 11 |

You also need:

- a **software key** for The Shredder (16 characters);
- **Google Chrome**, which The Shredder uses to sign in to YouTube and Amazon;
- an **API key** for the AI service that writes your reviews (OpenAI, Groq or DeepSeek);
- an internet connection.

## Install

### Mac

1. Open the `.dmg` you downloaded and drag **The Shredder** into **Applications**.
2. The first time only: in Applications, **right-click** (or Control-click) The Shredder and
   choose **Open**, then click **Open** again.
3. If your Mac says it cannot check the app, open **System Settings > Privacy & Security**, scroll
   down and click **Open Anyway** next to The Shredder, then confirm.

The app is not yet notarised by Apple, so macOS asks once. After that it opens normally.

### Windows

1. Run `The-Shredder_<version>_x64-setup.exe`. It installs for your Windows user and does not need
   administrator rights.
2. If **Windows protected your PC** appears, click **More info**, then **Run anyway**.
3. Open The Shredder from the Start menu.

The installer is not yet code-signed, so Windows SmartScreen warns the first time.

### First start

The Shredder asks for your software key, then walks you through a short setup: your details, the
AI engines, your YouTube channel, your companies and a one-time Chrome sign-in.
The [user guide](GUIDE.md) explains every step.

## Automatic updates

The Shredder checks for a new version a few seconds after it opens, and again every few hours.
When one is out, it asks:

> **Update available**
> Would you like to update to the latest version?

Choose **Update now** and it downloads the update, checks its signature, installs it and restarts.
Choose **Later** and it asks again the next time you open The Shredder. You can also check yourself in
**Settings > About > Check for updates**.

Every update is signed. An update that fails the signature check is never installed. Your
settings, videos and ledgers are kept.

## Learn more

- **[What's new](CHANGELOG.md)**: what each version fixed, added and changed.
- **[User guide](GUIDE.md)**: install, licence, setup, channels, the pipeline, automation,
  backups, updates, troubleshooting and FAQ.
- **In the app:** open **Help** (Cmd+/ on Mac, Ctrl+/ on Windows) for answers and keyboard
  shortcuts.

## Website

<table>
  <tr>
    <td width="96" align="center"><img src="assets/icon-256.png" width="72" alt=""></td>
    <td>
      <strong>The Shredder website: coming soon.</strong><br>
      Plans, pricing and video tutorials will live there.<br>
      <!-- Replace with the real address when the site is live. -->
      <sub>Link: <em>coming soon</em></sub>
    </td>
  </tr>
</table>

## Support

- **Questions and problems:** support contact coming soon.
  <!-- Replace with the support e-mail or contact page. -->
- **Something went wrong?** In the app, open **Activity > Error report** and click
  **Create error report**. It saves a zip of recent logs on your computer, without passwords or
  keys, that you can send to support.
- **Your licence:** see **Settings > About** for its status.

---

<p align="center">
  <img src="assets/icon-256.png" width="40" alt="The Shredder icon"><br>
  <sub>Copyright © 2026 The Shredder. All rights reserved.</sub><br>
  <sub>The Shredder is proprietary software. Open-source components and their licences are listed
  in the app under Settings > About.</sub>
</p>
