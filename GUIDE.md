<p align="center">
  <img src="assets/icon-256.png" width="96" alt="The Shredder icon">
</p>

<h1 align="center">The Shredder: user guide</h1>

<p align="center">How to install The Shredder, set it up and run it every day.<br>
No technical knowledge needed.</p>

---

## Contents

1. [How it works in one minute](#1-how-it-works-in-one-minute)
2. [Install](#2-install)
3. [Activate your licence](#3-activate-your-licence)
4. [First-time setup](#4-first-time-setup)
5. [Finding your way around](#5-finding-your-way-around)
6. [Settings and API keys](#6-settings-and-api-keys)
7. [Companies and channels](#7-companies-and-channels)
8. [Signing in with Chrome](#8-signing-in-with-chrome)
9. [The YouTube daily upload limit](#9-the-youtube-daily-upload-limit)
10. [Making videos: Allocate, Queue, Shred, Upload](#10-making-videos-allocate-queue-shred-upload)
11. [Automation: let it run every day](#11-automation-let-it-run-every-day)
12. [Library and Health](#12-library-and-health)
13. [Moving from an earlier version](#13-moving-from-an-earlier-version)
14. [Backups](#14-backups)
15. [Activity and error reports](#15-activity-and-error-reports)
16. [Updates](#16-updates)
17. [Where your data lives](#17-where-your-data-lives)
18. [Keyboard shortcuts](#18-keyboard-shortcuts)
19. [Troubleshooting](#19-troubleshooting)
20. [FAQ](#20-faq)

---

## 1. How it works in one minute

The Shredder is a video studio that runs on your computer.

> **The Shredder works with Amazon and YouTube.** Amazon is the only marketplace, and videos are
> uploaded only to YouTube (as many YouTube channels as you like).

- A **company** is a marketplace you make videos for, such as Amazon. Your licence decides which
  companies you can use.
- A **channel** is a YouTube channel that publishes those videos.
- Every video goes through four steps:

| Step | What happens |
|---|---|
| **Allocate** | The Shredder finds products for a company and puts them in its stock. |
| **Queue** | You pick how many of those products become videos next. |
| **Shred** | For each product it collects the images, writes a review with AI, records a voice-over, renders the video and makes a thumbnail. |
| **Upload** | Finished videos go to the company's YouTube channels, never more than each channel's daily limit. |

You can run each step yourself with a button, or switch on **Automation** and let The Shredder do
all of it at set times every day.

The Shredder uses your own Google Chrome to upload, signed in with your own accounts. You sign in
once; after that it works on its own.

---

## 2. Install

Download the latest version from the
[Releases page](https://github.com/OwenFasal/Shredder/releases/latest).

### Mac (Apple Silicon, macOS 27 or later for now)

1. Download `The-Shredder_<version>_aarch64.dmg` and open it.
2. Drag **The Shredder** into the **Applications** folder.
3. The first time only: open Applications, **right-click** The Shredder and choose **Open**, then
   click **Open** again.
4. If the Mac still will not open it, go to **System Settings > Privacy & Security**, scroll down
   to the message about The Shredder and click **Open Anyway**.

Why the extra step? The app is not yet notarised by Apple, so macOS asks you to confirm once. After that it opens like any other app.

### Windows (64-bit, Windows 10 or 11)

1. Download `The-Shredder_<version>_x64-setup.exe` and run it.
2. If a blue box says **Windows protected your PC**, click **More info**, then **Run anyway**.
3. Follow the installer. It installs just for your Windows user, so you do not need an
   administrator password.
4. Open **The Shredder** from the Start menu.

Why the warning? The installer is not yet code-signed, so Windows SmartScreen does not recognise it
the first time.

### You will also need

- **Google Chrome**, installed normally. The Shredder uses it to sign in to YouTube and Amazon.
- An **API key** from the AI service that writes the reviews: OpenAI, Groq or DeepSeek.
- Your **software key** for The Shredder.

---

## 3. Activate your licence

The first time you open The Shredder it shows **Activate The Shredder**.

- **Enter key**: type your 16-character software key (letters and digits) and confirm. The app
  unlocks as soon as the key is accepted.
- **Request a key**: if you do not have a key yet, enter your name and e-mail address. The
  Shredder saves a key request for this computer and tells you what happens next.

Good to know:

- A key belongs to **one computer**. To move to a new computer, contact support first.
- The Shredder checks your licence regularly. If you are offline for a while it keeps working on
  its last successful check for a short grace period.
- You can see your licence status at any time in **Settings > About**.

### Plans

Your licence comes with one of three plans. **Settings > Operator** shows yours under
**Plan**, with what it includes (and, on the Trial, the days left).

| | Trial | Basic | Pro |
|---|---|---|---|
| YouTube channels | 1 | 1 | 2 |
| Uploads a day per channel | 49 | 95 | 95 |
| CPU, memory and parallel renders | Up to half of this computer | Up to half of this computer | All of it |
| Multi-Shred | No | No | Yes |
| Upload channels at the same time | No | No | Yes |

- The **Trial** is free for one month. It includes everything Basic does except that each day
  uploads stop at 49 videos. It lasts 30 days from the day you signed up: the sidebar shows
  **Trial Plan · N days left**, and when the 30 days are over The Shredder stops running work
  (you can still open your screens and settings) until you click **Upgrade** and move to Basic
  or Pro.
- Locked options show a **Pro** badge and an **Upgrade** link to
  [wizzrev.com/pricing](https://wizzrev.com/pricing/).
- If you already have more channels switched on than your plan allows, nothing is deleted: the
  first channel(s) in the list upload and the others are skipped until you upgrade or switch
  channels.
- Older VIP keys work as Pro.

---

## 4. First-time setup

After activation a short setup walks you through everything. You can go back to any step, and you
can change all of it later in Settings.

| Step | What you do |
|---|---|
| **Welcome** | A quick overview. |
| **Previous installation** | If you used an earlier version of The Shredder, bring your settings across. See [section 13](#13-moving-from-an-earlier-version). |
| **Operator** | Your name, e-mail and brand name. |
| **AI engines** | Choose the AI service for reviews and the voice for voice-overs, and paste your AI API key. |
| **Platforms** | Your YouTube channel: its Channel ID (starts with `UC`) or its YouTube Studio link, its handle, and whether it is monetised. |
| **Companies** | The marketplaces your licence covers. |
| **Data folder** | Where your videos and records are kept. The suggested folder is fine for most people. |
| **Review** | Check everything before it is saved. |
| **Chrome sign-in** | Optional, and recommended: sign in once so uploads can run unattended. See [section 8](#8-signing-in-with-chrome). |
| **Finish** | You are ready to go. |

---

## 5. Finding your way around

The sidebar on the left holds every screen:

| Screen | What it is for |
|---|---|
| **Dashboard** | Today at a glance: uploads against each channel's limit, what is running, what needs you. |
| **Pipeline** | Allocate, Queue and Shred for each company, and the history of every run. |
| **Library** | Every finished video, with search by title or product. |
| **Publish** | Upload videos now and see each company's upload status. |
| **Activity** | The live log, jobs, issues and error reports. |
| **Companies** | Companies, channels, assignments and Chrome profiles. |
| **Automation** | The daily schedule. |
| **Health** | Checks your videos for problems before they are uploaded. |
| **Backups** | Back up and restore your data. |
| **Settings** | Everything you can change. |
| **Help** | Answers to common questions, an assistant, and the keyboard shortcuts. |

The bar at the bottom shows what is running right now. Press **Cmd+K** (Mac) or **Ctrl+K**
(Windows) to jump anywhere by typing.

---

## 6. Settings and API keys

Open **Settings** to change how The Shredder works. The main sections are:

| Section | What you can change |
|---|---|
| **Operator** | Your name (type it under **User Name** and click **Save**), your details, your licence and this computer. |
| **AI** | The AI service (OpenAI, Groq or DeepSeek), the model and your API key. |
| **Voice** | The voice used for voice-overs. |
| **Video** | Video length, encoding, background music and intro. |
| **Brand & assets** | Your music, thumbnail and overlay files. |
| **Automation** | Schedule times (also on the Automation screen). |
| **Prohibited words** | Words that must never appear in a video. Products that contain them are blocked. |
| **Performance** | What your computer has, how much of it rendering may use, and **Multi-Shred**. |
| **Backups** | Backup options (also on the Backups screen). |
| **Appearance** | Light or dark theme. |
| **Data folder** | Where your data is kept. |
| **About** | Version, licence status, licences of included software, and **Check for updates**. |

**About your API keys.** When you paste an API key it is stored in your computer's secure store
(Keychain on Mac, Credential Manager on Windows). The Shredder never shows it again and never puts
it in logs or error reports. To change a key, paste the new one over it.

**Multi-Shred (Settings → Performance).** Turn on **Enable Multi-Shred** to shred several products
at once: up to 4 AI reviews and 4 voice-overs at a time (Windows voices still one at a time), and
more videos at a time, with up to 2 on the Mac's video encoder (VideoToolbox) and the rest encoded
on the CPU at the same time. Images are still collected one product at a time, because they use
your one Chrome window. Big batches finish much faster, but your computer works a lot harder: fans,
heat, memory and battery use all go up, so it is off by default and best used on a Mac that is
plugged in. **Parallel renders** (1 to 12, or Auto) still sets how many videos are made at once.

---

## 7. Companies and channels

Open **Companies**. It has four tabs.

### Companies

Each company your licence covers has its own page:

- **Stock numbers**: In stock, Queued, Processing, Allocated, Rejected, Prohibited, Uploaded and
  Completed folders. Some rows have tidy-up buttons, for example **Reset** for products left
  half-done after an interruption.
- **Automation switches**: **Auto shred**, **Auto upload**, **Auto allocate** and **Auto stock**
  decide what the daily schedule may do for this company.
- **Chrome profile**: which Chrome sign-in this company uses.
- **Channels**: which YouTube channels this company publishes to.

A company shown as **Not included in your licence** stays visible but cannot run.

### Channels

Click **Add YouTube channel** and fill in:

| Field | What to enter |
|---|---|
| **Name** | A short name you will recognise, for example `@mychannel`. |
| **Channel** | The channel's display name. |
| **Studio link** | Open the channel in YouTube Studio and copy the address from the browser. |
| **Daily limit** | How many videos a day this channel may publish, from 1 to 95. |
| **Chrome profile** | The Chrome profile signed in to this channel. Uploads run in that profile. |
| **On** | Switch the channel off to pause its uploads without deleting it. |
| **Monetized** | Tick if the channel is in the YouTube Partner Programme. |

Then open a company and choose which channels it publishes to. A company's page also has
**Add channel**, which adds a new channel straight to that company. Each channel row has
**Sign in…** beside its Chrome profile (see [section 8](#8-signing-in-with-chrome)), the pencil to
edit the channel and the bin to delete it. Deleting a channel from The Shredder does not touch
YouTube: videos already uploaded stay there, and so do your videos and the Chrome profile's sign-in.

### Assignments

A summary of the active companies and the channels each one publishes to.

### Chrome profiles

The Shredder keeps its own Chrome profiles, separate from your everyday Chrome. Each one has its own
sign-ins. Use one profile per YouTube account. Each profile shows its state, such as **Set up**,
**Not set up** or **In use**.

---

## 8. Signing in with Chrome

Uploads run in Google Chrome using the profile you chose, so that profile must be signed in to
YouTube and to Amazon. You only do this once per profile, and again only if a site signs you out.

1. Go to **Companies > Channels** and click **Sign in…** beside the channel's Chrome profile.
   Or go to **Publish**, open the company, and in **Chrome profile** click **Sign in…**.
2. Chrome opens on that profile with two tabs:
   - **YouTube**: sign in with the Google account that owns the channel.
   - **Amazon**: sign in to the Amazon account you post for.
3. When both are signed in, **close Chrome completely**:
   - **Mac**: press **Cmd+Q** in Chrome. Closing the window alone leaves Chrome running.
   - **Windows**: close every Chrome window.

   Or click **Close Chrome** in The Shredder.
4. The Shredder confirms **Sign-in saved** for that profile. From now on uploads use it on their own.

Good to know:

- Chrome opens with a profile that belongs to The Shredder; your everyday Chrome profile stays
  untouched. You type your passwords into Chrome itself. The Shredder does not see or store them;
  Chrome keeps the sign-in.
- While that profile is open in Chrome, uploads on it can't start. If one starts meanwhile,
  The Shredder asks you to close Chrome and choose **Retry**, or to skip that channel.
- If an upload says it is signed out, run **Sign in…** again.

---

## 9. The YouTube daily upload limit

Each YouTube channel can publish **up to 95 videos a day** through The Shredder. 95 is the
maximum and also the starting value for new channels. You can set a lower number per channel in
**Companies > Channels**.

- The Dashboard and **Publish** show today's uploads against each channel's limit.
- When a channel reaches its limit, its uploads stop for the day and carry on tomorrow.
- Keeping a lower limit on a new channel is a good way to build it up gradually.

---

## 10. Making videos: Allocate, Queue, Shred, Upload

Everything below can also run on its own; see [Automation](#11-automation-let-it-run-every-day).

### Allocate: find products

In **Pipeline**, choose a company and click **Allocate**.

- Type a **Search term**, or tick **Allocate with an AI keyword** to let the AI choose one.
- Choose how many result **Pages** to read and how to **Sort** them.
- Pick **Allocate only**, or **Auto stock: allocate, queue, shred** to do the next steps straight
  away.
- Some companies, such as Vevor, use their own catalogue: you choose a **Product type** instead of
  a search term.

### Queue: choose what to make next

Click **Queue**, choose **How many** products to turn into videos, and confirm. The dialog shows
how many are allocated, how many are queued now and how many will be queued after.

### Shred: make the videos

Click **Shred**. Each product goes through six stages, which you can watch live:

1. **Images**: collects the product pictures.
2. **Review**: the AI writes the review script.
3. **Voice**: records the voice-over.
4. **FFmpeg**: prepares the video.
5. **Thumbnail**: makes the thumbnail.
6. **Video**: renders the final video.

If one product fails, the others carry on. The failed product stays in the queue for the next run,
and the problem is listed in **Activity**. To try one product again without starting over, select
it in the queue and click **Retry**, or **From stage** to pick the stage to start from.

### Upload: publish to YouTube

In **Publish**, click **Upload videos**, choose the company and the channels, and confirm.
The Shredder uploads from the company's finished videos, within today's limits.

**Override today's limit** uploads up to the stock, ignoring the daily limit and the
one-per-channel rule. Use it only when you are sure the channel can take more today.

**Upload channels at the same time** (off by default) opens one Chrome per channel, so a company
with two channels finishes in about half the time. Each channel needs its own Chrome profile
(**Companies › Channels**): channels that share a profile upload one after another, and the
dialog warns you when that is the case. Each channel's lines in the log start with its name,
questions say which channel they are about, and a problem on one channel (wrong channel signed
in, daily limit reached) stops only that channel. **Stop** and **Pause** act on all of them.

---

## 11. Automation: let it run every day

Open **Automation** to set the daily schedule. Each task has an on/off switch, a time (24-hour,
for example `07:30`), a countdown and **Run now**.

| Task | What it does |
|---|---|
| **Shred** | Makes videos for each company with **Auto shred** on, one company at a time. Before each company starts, **Auto Queue** and **Auto Allocate** top up its stock if they are on. |
| **Upload** | Publishes finished videos for each company with **Auto upload** on. **Stage 1** uploads one video per company. **Stage 2: All Uploads** (optional) keeps going until every channel reaches its daily limit. |
| **Backup** | Makes a local backup of your settings, logs, records and assets, and uploads it to Dropbox if you connected it. |
| **Nightly cleanup** | Deletes old upload logs. Finished video folders are kept unless you choose to archive them. |

Good to know:

- **The Shredder must be open** and the computer awake for the schedule to run. You can minimise
  it. Use your computer's power settings to stop it sleeping at the scheduled times.
- **If a run is missed** because the app was closed or the computer was asleep, choose per task:
  **Skip it** (wait for the next time) or **Run once** (catch up when it can, within a grace
  period you set).
- **Pause** stops every task from starting on its own until you **Resume**. **Run now** still
  works, and running jobs carry on.
- **Last run** and **Run history** show what happened and any failures.

---

## 12. Library and Health

### Library

Every finished video, per company. Search by title or product number, play a video, or open its
folder.

### Health

**Health** scans your video folders before they go out. It looks for missing or broken files,
reviews that are too short or failed, and prohibited words.

- For a flagged video you decide: **Continue** (keep it; later scans skip it) or delete it (it is
  marked rejected, moved to the archive and never uploaded).
- Folders that pass are not checked again for 48 hours.

---

## 13. Moving from an earlier version

If you used an earlier version of The Shredder on this computer:

- **Settings, records and companies**: the **Previous installation** step of setup copies your
  settings, ledgers, logs and assets across. The old folder is only read, never changed.
- **Videos**: in **Library**, click **Import videos** to copy your earlier video folders into the
  new data folder. The old folders are only read, and videos already in the new folder are never
  replaced.
- **Chrome sign-ins**: in **Companies > Chrome profiles**, **Copy legacy profile** copies a
  profile from the earlier version, with its Google sign-in, so you do not have to sign in again.
  The old profile is only read.

---

## 14. Backups

Open **Backups**.

- **Local backups**: a zip of your settings, logs, records and assets, kept on your computer.
  Click **Back up now** at any time, or let the daily schedule do it.
- **Ledger backups**: automatic copies of each company's product records. The Shredder keeps three
  recent copies plus one long-term copy.
- **Dropbox**: connect once in your browser and scheduled backups upload on their own. The
  connection is stored in your computer's secure store.
- **Restore**: pick a backup, see what it contains, and restore it. Before it restores anything,
  The Shredder saves a safety copy of what you have now.

---

## 15. Activity and error reports

**Activity** shows what The Shredder is doing.

| Tab | What it shows |
|---|---|
| **Log** | Every step, live. |
| **Jobs** | Each run, with its progress and result. You can pause, resume or stop a running job, and retry a failed one. |
| **Issues** | Problems that need your attention, with a suggested fix. |
| **Error report** | Everything support needs to help you. |

**If something goes wrong:** open **Activity > Error report** and click **Create error report**.
It saves a zip of recent logs and jobs on your computer. Nothing is uploaded, and passwords and
keys are removed. Click **Show in Finder** (Mac) or **Show in Explorer** (Windows) and send the
file to support.

**Copy diagnostics** copies a short plain-text summary (versions, connection and the latest
failures) that you can paste into a message. It contains no secrets, company names or job settings.

---

## 16. Updates

The Shredder updates itself.

- A few seconds after it opens, and every few hours while it is open, it checks for a new version.
- When there is one, you see **Update available**: *"Would you like to update to the latest
  version?"*
  - **Update now** downloads the update, checks its signature, installs it and restarts
    The Shredder.
  - **Later** hides the message until the next time you open The Shredder.
- If a job is running, The Shredder tells you first: updating cancels the job before the restart.
- Every update is signed. If an update fails its security check, nothing is installed and you keep
  your current version.
- Your settings, videos, records and sign-ins are kept across updates.
- To check yourself: **Settings > About > Check for updates**.

You can also download the newest installer from the
[Releases page](https://github.com/OwenFasal/Shredder/releases/latest) and install it over the top.

---

## 17. Where your data lives

Your videos, records, logs and settings are kept in one **data folder**. You can see it in
**Settings > Data folder**. By default it is:

- **Mac**: `Library/Application Support/The Shredder` in your home folder.
- **Windows**: `%APPDATA%\The Shredder`.

API keys and other secrets are not in that folder: they are in your computer's secure store.

Uninstalling the app does not delete your data folder. Back it up before you delete it.

---

## 18. Keyboard shortcuts

On Mac use **Cmd**; on Windows use **Ctrl**.

| Shortcut | Opens |
|---|---|
| Cmd/Ctrl + 1 | Dashboard |
| Cmd/Ctrl + 2 | Pipeline |
| Cmd/Ctrl + 3 | Library |
| Cmd/Ctrl + 4 | Publish |
| Cmd/Ctrl + 5 | Activity |
| Cmd/Ctrl + 6 | Companies |
| Cmd/Ctrl + 7 | Automation |
| Cmd/Ctrl + , | Settings |
| Cmd/Ctrl + / | Help |
| Cmd/Ctrl + K | Search and jump anywhere |

The full list is in **Help**.

---

## 19. Troubleshooting

**Mac says the app "is damaged" or "can't be checked for malicious software".**
Go to **System Settings > Privacy & Security**, scroll down and click **Open Anyway** next to
The Shredder. If there is no such button, contact support.

**Windows says "Windows protected your PC".**
Click **More info**, then **Run anyway**. This appears because the installer is not yet
code-signed.

**"Google Chrome was not found" or Chrome does not open.**
Install Google Chrome from Google in the normal way, then try again.

**An upload says the Chrome profile is in use.**
That profile is open in Chrome. Close Chrome completely (Cmd+Q on Mac, every window on Windows), then
choose **Retry**.

**An upload says the channel is signed out.**
Run **Sign in…** for that company's Chrome profile again ([section 8](#8-signing-in-with-chrome)).

**Nothing uploads today.**
Check that the channel is **On**, that the company has **Auto upload** on and publishes to that
channel, that the channel has not reached its daily limit, and that there are finished videos in
stock.

**A shred stops with a message about a missing key.**
Open **Settings > AI** and paste your AI API key again. Check that your AI account has credit.

**The schedule did not run.**
The Shredder must be open and the computer awake at the set time. See **Automation > Last run**.
Choose **Run once** for missed runs if you want it to catch up.

**Licence messages.**

| Message | What to do |
|---|---|
| Not activated | Enter your software key ([section 3](#3-activate-your-licence)). |
| Key not recognised | Check the key for typing mistakes. |
| Registered to another computer | The key is in use on another computer. Contact support to move it. |
| Payment due | Your subscription needs attention. Contact support. |
| Offline, using last check | The Shredder could not reach the licence check and is using its last good result for now. Reconnect to the internet. |

**An update failed.**
Nothing was changed. Try again later, or download the newest installer from the
[Releases page](https://github.com/OwenFasal/Shredder/releases/latest).

**Still stuck?**
Create an error report ([section 15](#15-activity-and-error-reports)) and contact support.

---

## 20. FAQ

**Does The Shredder need to stay open?**
Yes, for the daily schedule. You can minimise it. Closing it stops any running job; if something is
running it asks before closing.

**Can I use my computer while it works?**
Yes. Rendering videos uses a lot of processing power, so the computer may feel slower while a
shred runs.

**Does it see my passwords?**
No. You sign in inside Google Chrome, and Chrome keeps the sign-in. API keys you paste into
The Shredder are kept in your computer's secure store.

**How many videos can a channel upload a day?**
Up to 95, which is the maximum. You choose the number per channel.

**Can I run several YouTube channels?**
Yes. Add each one in **Companies > Channels**, give it its own Chrome profile, and choose which
companies publish to it.

**Can I install it on more than one computer?**
Each software key works on one computer. Contact support for more.

**Do I lose anything when it updates?**
No. Settings, videos, records and sign-ins are kept.

**Which version do I have?**
**Settings > About**.

---

<p align="center">
  <sub>Copyright © 2026 The Shredder. All rights reserved.</sub>
</p>
