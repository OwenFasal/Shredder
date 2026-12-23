# What's new in The Shredder

Every version, newest first: what was fixed, what was added and what changed.
The app updates itself: when a new version is out, it asks
**"Would you like to update to the latest version?"**

---

## 1.1.2 (23 December 2026)

### New
- **A ding when The Shredder needs you.** When a question pops up, such as an Amazon check, a
  sign-in or an upload that needs your answer, the app now plays a short sound. It also rings
  when a job or an upload fails. It works while the app is hidden. Turn it off in
  **Settings → Appearance → Alert sound**.
- **The log tells you when a step is stuck.** If a shred makes no progress for 60 seconds, the
  log names the step and the product. Slow steps can still finish by themselves.

### Bugs fixed
- **Windows: shredding froze on Thumbnail.** The first thumbnail could wait forever, with no
  error in the log. Thumbnails are now made normally.
- **A very slow image download could hold up a shred.** It now stops after about 90 seconds and
  the app tries again or uses the next image.
- **Thumbnail problems now show the real reason in the log**, instead of only "No valid image
  found".

---

## 1.1.1 (23 December 2026)

### Bugs fixed
- **Shredding stopped with "The video overlay file is missing" on new installs.** Setup turns on
  the video overlay and background music, but a new install has no files for them, so every
  shred stopped before the video was made. Videos are now made without them until you choose
  your own files in **Settings → Video**. If a file you chose goes missing, the app still
  tells you.
- **Chrome could fail to start when an old ChromeDriver was installed on the computer.** The
  Shredder now gets the driver that matches your version of Chrome first.

---

## 1.1.0 (17 December 2026)

### New
- **Upgrade button.** On the free trial or Basic, an **Upgrade** button sits at the bottom of
  the sidebar (an icon when the sidebar is narrow) and in **Settings → Operator → Plan**. It
  opens [wizzrev.com/pricing](https://wizzrev.com/pricing/) in your browser. Pro doesn't show it.
- **Your plan in the sidebar.** Just above "Core connected" and the version, the sidebar now
  shows your plan: **Trial Plan · 12 days left**, **Basic Plan** or **Pro Plan**. When the trial
  is over it says **Trial ended**.

### Changed
- **The free trial lasts 30 days, then stops.** The trial now ends 30 days after the day you
  signed up. After that, The Shredder doesn't make or upload videos (and scheduled runs don't
  start) until you upgrade to Basic or Pro. The app still opens, so you can see your screens and
  settings, and a message at the top says the trial has ended, with **Upgrade**, **Check again**
  (after you've upgraded) and **Enter a key** buttons. Basic and Pro aren't affected.

---

## 1.0.9 (17 December 2026)

### Bugs fixed
- **Picking 10 parallel renders didn't stick.** In **Settings → Performance**, choosing 10
  parallel renders still made 9 videos at a time on some Macs, because the number was lowered
  to fit the CPU cores setting. The number you pick is now the number of videos made at once.
  If your CPU cores setting is low, each video simply gets fewer cores. **Auto** still picks a
  safe number for your computer, and the free trial and Basic still allow up to half of what's
  recommended.
- **The Plan row showed the old "VIP" name.** **Settings → Operator** showed the raw licence
  package (for example "VIP") above your plan. The row is now called **Plan** and only shows
  your plan (Trial, Basic or Pro) and what it includes. Licences from the earlier VIP plan are
  still Pro. **Settings → About** and the **Setup** screen show the plan name too.

### Improvements
- **Up to 12 parallel renders.** **Settings → Performance → Parallel renders** now goes up to 12
  (it was 10), and so does Auto with Multi-Shred on bigger computers. Pro only: the free trial
  and Basic keep their limit.

### New
- **Change your user name.** **Settings → Operator → User Name** is now a text field: type your
  name (up to 60 characters, accents welcome) and click **Save**. The new name shows everywhere
  the app shows it. Your existing products stay yours in the database and keep being queued.
  You can't change it while settings are locked.

---

## 1.0.8 (16 December 2026)

### New
- **Plans: Free trial, Basic and Pro.** The Shredder now follows the plan on your licence:

  | | Free trial | Basic | Pro |
  |---|---|---|---|
  | YouTube channels | 1 | 1 | 2 |
  | Videos per day | up to 49 | up to 95 | up to 95 per channel |
  | Multi-Shred | — | — | ✓ |
  | CPU cores and memory | up to 50% | up to 50% | all |
  | Parallel renders | half of recommended | half of recommended | up to 10 |
  | Upload channels at the same time | — | — | ✓ |

  - Licences from the earlier VIP plan get everything in Pro.
  - Settings shows your plan, and for the free trial the days left. Features your plan doesn't
    include show a **Pro** badge with an **Upgrade** link.
  - Nothing in your settings is deleted. If your plan allows fewer channels than you've set up,
    the first ones in your list keep uploading and the app tells you which ones are paused.
- **Community** section in the sidebar, under App: **Website** opens wizzrev.com, and
  **Discord** shows your personal 16-character code and opens The Shredder Discord. Paste the
  code in **#verify** to get your plan's role (Trial Plan, Basic Plan or Pro Plan).

### Bugs fixed
- **Uploads stopped with "Failed to switch channel: Timed out … waiting for clickable".**
  Before uploading, The Shredder opens YouTube's channel list and clicks the channel by its
  exact name. This failed when the name in The Shredder differed even slightly from YouTube's
  display name, and on accounts with only one channel, which YouTube may not list.
  - The channel name now matches regardless of capitals, extra spaces or an @ in front.
  - If the channel still isn't in YouTube's list, The Shredder skips the switch and opens the
    channel's YouTube Studio page instead. Uploads only start when the channel ID there
    matches the channel's **Studio link** (Companies → Channels), so a video can never go to
    the wrong channel. Make sure each channel's Studio link looks like
    `https://studio.youtube.com/channel/UC…`.

---

## 1.0.7 (16 December 2026)

### Bugs fixed
- **Amazon could not be chosen in first-time setup on Windows.** The store list greyed out
  Amazon when the app reported its Amazon module as not working on that computer. Amazon
  is built into every copy of The Shredder, so that report no longer blocks you: Amazon can
  always be chosen when your licence includes it. If the module reports a problem, setup
  shows a short note and **Health** has the details after setup.

---

## 1.0.6 (16 December 2026)

### New
- **Upload channels at the same time** (an option in the **Upload videos** panel, off by
  default). Each YouTube channel uploads in its own Chrome window at the same time, so two
  channels upload about twice as fast.
  - Each channel needs its own Chrome profile (**Companies → Channels**, then **Sign in…** on
    the channel's row). Channels that share a profile still upload one after another, and
    the panel warns you about it.
  - Videos are shared out safely: a video is never uploaded twice, each channel keeps its own
    daily limit, and a folder moves to *completed* only once.
  - If one channel has a problem (a crash, YouTube's daily limit, a question you cancel),
    only that channel stops and the others keep going. **Stop** stops them all; **Pause**
    pauses them all between videos.
  - Live uploads shows one row per channel, and log lines start with the channel name, for
    example `[@SkyloxTransit]`.

### Bugs fixed
- **Uploads stopped with "YouTube language detected: 'en-GB' — must be EN".** The upload
  checks that YouTube is in English, because it finds buttons such as "Next" and "Publish"
  by their English names. It only accepted English (US). A Chrome profile signed in for the
  first time follows your Google account's language, which can be English (UK). Every
  English variant (en-GB, en-US and others) is now accepted, since those buttons are named
  the same. If YouTube is in another language, The Shredder first switches it to English by
  itself and only asks you if that doesn't work.

---

## 1.0.5 (16 December 2026)

### New
- **Multi-Shred** (Settings → Performance → **Enable Multi-Shred**). It is **off by default**
  because it uses a lot more CPU, memory and power. When it is on:
  - **AI review** runs for up to 4 products at once. If the AI service says "too many
    requests", The Shredder waits and tries again automatically.
  - **Voice** is made for up to 4 products at once on Mac. On Windows it stays one at a time.
  - **Mixed encoding:** up to 2 videos use the Mac's video encoder chip (VideoToolbox) while
    the other videos are encoded on the CPU at the same time. Before, every video queued
    for the same encoder chip and the CPU sat mostly idle. The log shows which encoder each
    video used, and the timing line shows the split, for example
    "10 at a time: 2 VideoToolbox + 8 CPU".
  - **Auto** chooses more parallel videos when Multi-Shred is on (9 on an 18-core Mac).
  - Image collection stays one product at a time, because it uses your signed-in Chrome
    window for Amazon.

### Changed
- **Parallel renders** now goes up to **10** (was 8).
- The queue and the live run show every product being worked on at the same time, in every
  step, not only in the video step.

---

## 1.0.4 (16 December 2026)

### Bugs fixed
- **Only one video showed as "Video" while several were rendering.** With parallel renders,
  the queue now shows every video that is being made, and starting a new one no longer
  resets the others to "Next: Video".
- **"Time left" jumped around.** It is now based on how fast videos are actually finishing,
  divided across the parallel renders, and the display is smoothed so it stays steady.
  "Done about" matches it. The Pipeline and Dashboard cards use the same estimate.

### New
- **Progress bar for each video:** every rendering video in the queue gets a thin orange bar
  next to "Video" that fills as the video is made.
- **Rendering N videos:** with parallel renders, the live run card lists every video being
  made, each with its own bar.
- **Computer usage panel** on the Pipeline screen, between the live run and the queue:
  **CPU**, **GPU**, **RAM** and **SSD**. Each shows the current use, how much The Shredder is
  using, and a one-minute trend. GPU shows "—" if your computer doesn't report it.

---

## 1.0.3 (16 December 2026)

### Faster videos
- **Each video renders several times faster** (about 5–10× in testing) and looks exactly the
  same. The blurred background and centred photo of every slide used to be redrawn for every
  frame of the video; now each slide is built once. Product photos are downloaded once
  before the render (3 tries) instead of during it.
- **Several videos at once:** the video step can now make several videos at the same time.
  **Settings → Performance → Parallel renders**: *Auto* picks a safe number for your
  computer, or choose 1–8 (1 = one at a time, as before).
- **Mac hardware encoding (VideoToolbox)** is now on by default on Apple Silicon Macs that
  have not chosen a setting yet.
- **Stage timing:** at the end of every run the log shows how long each step took, for
  example `⏱ Stage timing: … Video 215 × 35.1 s`.

### New
- **Settings → Performance:** shows your computer's CPU, GPU, memory and free disk space,
  what The Shredder recommends and the minimum it needs, and lets you choose how many CPU
  cores and how much memory it may use. The memory limit works by limiting how many videos
  render at the same time.
- **Keeps running in the background:**
  - **Mac:** *Quit* from the Dock, Cmd+Q or closing the window hides The Shredder. Jobs keep
    running and the Dock icon goes away. Use the menu bar icon at the top of the screen:
    **Open Dashboard** or **Quit The Shredder completely**.
  - **Windows:** the system tray does the same.
  - Logging out, restarting and shutting down still close it properly, and updates still
    restart it.

### Changed
- **The Shredder now works only with Amazon and YouTube.** Other upload sites (Bitchute,
  Bunny, Dailymotion, Instagram, Odysee, Rumble, TikTok, Twitter) and other marketplaces are
  hidden and can't be switched on. Their old settings are kept, not deleted.

### Notes
- **Quit The Shredder completely** from the menu bar stops running jobs straight away,
  without asking first.

---

## 1.0.2 (16 December 2026)

### Bugs fixed
- **Every video failed with "ffmpeg exited with code 251".** The video maker built into the
  app could not download the product photos from Amazon, because it could not find the list of
  trusted website certificates on your computer. It now uses the certificate list that ships
  with the app. Security checks stay switched on.
- Products that failed for this reason were never lost: they stayed in the queue and render
  again after the update when you press **Start**.

### Improvements
- When a video fails, the log now says **why** (for example "Input/output error") instead of
  only an error code.

---

## 1.0.1 (16 December 2026)

### Bugs fixed
- **Channels showed "No company" and Publish said "No active platform".** Ticking a channel
  on a company's page needed a separate **Save channels** button that could be hidden under
  the log panel. Ticks now save immediately.
- **First-time setup did not link your channel to your company.** It now does, so uploads
  have somewhere to go straight away.

### New
- **Company picker on every channel** (Companies → Channels): link or unlink companies right
  from the channel's row.
- **Add YouTube channel asks which companies it is for**, with all active companies ticked by
  default.
- **Amazon "I am human" check:** when Amazon shows its checkpoint page, the job now pauses
  and asks you to tick the box in the Chrome window, then carries on with the same product.
  Nothing is skipped or marked as failed. The app never ticks it for you. Scheduled runs that
  nobody is watching stop with a clear message.

---

## 1.0.0 (16 December 2026): first release of the new app

A complete rebuild of The Shredder as a modern desktop app for Mac (Apple Silicon) and Windows.

### New
- **New design:** dashboard, pipeline, library, publish, activity, companies, automation,
  settings, health, backups and help, all in one window.
- **Channels:** add, edit and remove YouTube channels for each company, each with its own
  daily limit and Chrome profile.
- **YouTube daily upload limit raised to 95** per channel (the maximum), from 50.
- **Sign in with Chrome:** a **Sign in…** button opens Chrome so you can sign in to YouTube
  and Amazon yourself. Close Chrome and the sign-in stays saved.
- **Automatic updates:** the app checks for new versions and asks before installing them.
  **Settings → Check for updates** checks by hand.

### Notes
- Installers are not yet signed by Apple or Microsoft. On Mac, right-click the app and choose
  **Open** the first time. On Windows, choose **More info → Run anyway**.
- The Mac version needs macOS 27 or newer.
