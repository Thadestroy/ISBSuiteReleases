# ISB Suite

A full-featured stream overlay suite for Twitch streamers. Spin wheels, run giveaways, fire alerts, manage viewer points, run chat games and community goals, and automate your entire stream from a single app.

![Windows](https://img.shields.io/badge/Windows-10%2B-blue?logo=windows)
[![Latest Release](https://img.shields.io/github/v/release/Thadestroy/ISBSuiteReleases?label=Download)](https://isbsuite.com/download)

> **ISB Suite is an ongoing project.** Feedback, bug reports, and feature ideas are fully welcomed. [Open an issue](https://github.com/Thadestroy/ISBSuiteReleases/issues) to report a bug or request a feature. To talk setups and share how you use ISB Suite, [join the Discord](https://discord.gg/w834PyCCgb). Step-by-step feature guides: [ISB Suite docs](https://isbsuite.com/).

---

## Download & Install

**[Download Latest Version](https://isbsuite.com/download)**

### Installation Steps
1. Download the installer (`ISBSuiteSetup_X.X.X.exe`)
2. Run the installer. Windows may show a protection screen because the app is not signed. The buttons differ by screen. Follow [Windows protection screens](https://isbsuite.com/download#windows).
3. Follow the setup wizard

### Requirements
- Windows 10 or later
- Twitch account (optional, but you want to connect the integration)

---

## Free vs Pro

ISB Suite is **free to download and use** with generous limits on each feature. **Pro** is a one-time license that removes all limits.

| Feature | Free limit | Pro |
|---------|------------|-----|
| Wheel presets | 3 | Unlimited |
| Automations | 15 | Unlimited |
| Chat Bot commands | 25 | Unlimited |
| Saved Lists (quotes / notes) | 3 | Unlimited |
| Alerts (per alert type) | 1 dedicated alert per type | Unlimited |
| Custom Alerts | 3 | Unlimited |
| Overlay layouts | 2 | Unlimited |
| Viewer Points currencies | 1 | Unlimited |
| Shop items (per currency) | 5 | Unlimited |
| Point drops (per currency) | 1 | Unlimited |
| Community goals | 3 | Unlimited |
| Counters | 5 | Unlimited |

**How locking works:** When you exceed a Free limit, your **oldest** items stay active and newer ones are **locked** (visible but inactive) until you upgrade to Pro or delete items to make room. Built-in system counters and counters referenced by other features (automations, wheels, viewer points, etc.) are exempt from the counter limit.

### Upgrade to Pro

- **[Purchase ISB Suite Pro](https://payhip.com/b/dXKjz)** (one-time purchase, license key)
- After purchase, copy your `TWS-...` license key from the Payhip download page or receipt email
- In ISB Suite, click **Upgrade to Pro** or **Enter License Key**, paste your key, and click **Activate**

Pro unlocks immediately. No subscription and no reinstall required.

---

## What's In ISB Suite

ISB Suite is built around several major systems that all work together:

| System | What it does |
|--------|-------------|
| **Wheel** | Spin prizes, pick winners, run giveaways |
| **Automations** | Connect any Twitch event to any action |
| **Chat Bot** | Automated chat messages triggered by stream events or commands |
| **Alerts** | On-screen overlays for follows, subs, raids, donations, and more |
| **Overlay Layout** | Drag-and-drop layout editor for your capture window, including a Chat Box, a Twitch Clip region, and an Image Flight |
| **Viewer Points** | Custom channel currency with a shop and point drops |
| **Community Goals** | Stream-wide progress bars fed by Twitch events or chat |
| **Chat Games** | Mass-entry chat games with stakes, rolls, and configurable outcomes |
| **Stream Manager** | Live desk: chat, Activity, viewers, stream info, Predictions, Polls, Channel Points, clip, and Quick Actions |
| **YouTube (Beta)** | Sign in with Google for YouTube chat beside Twitch, Super Chat and membership alerts, and `!link` to join a YouTube handle with a Twitch login |
| **Counters & Stats** | Global and per-viewer counters with tiers and CSV export |
| **Character Studio** | *(coming soon)* |

---

## Features Overview

Overview list pages (Automations, Alerts, Chat Bot, Chat Games, Community Goals, Viewer Points) include instant name search and optional **custom groups**. Create named groups, assign items from the edit form or multi-select, and filter with chip buttons. Ungrouped items list first, then each named group.

### Stream Manager
Live desk on the nav rail. Full guide: [Stream Manager](https://isbsuite.com/features/stream).
- Customizable columns (drag, hide, resize, Reset) and status cards (live, uptime, CCV, followers, subs, Twitch, Capture, overlay, ads)
- Chat on the right: send as Streamer or Bot, emotes and GIFs, Bits and Gifted leaderboards (live refresh), Slow mode, and mod actions. Gifted is who currently gifted a still-active sub (not Twitch's all-time Top Gifters)
- Chat paints Twitch-like event lines (gifts, resubs, raids, watch streaks, announcements). Official `/raid` and `/shoutout` show timed cards. Scroll up for a Latest button. Highlight text to copy
- Each Chat tile has a Show filter (bots, commands, viewer chat, events). Customize can Add Chat or Add Activity (up to 8 of each) with their own filters. Tiles can Pop out to another window (Dock back)
- **Viewers** tile lists people currently in chat (Twitch chatters, not CCV), with search. Chat has a Viewers / Chat swap like Twitch
- **Activity** lists follows, subs, bits, raids, Tiltify, wheels, giveaways, chat games, goals, timers, song requests, Viewer Points commands, and automations that ran without an alert. Filter, search, and Resend a stored alert
- **Predictions** tile: create, lock, cancel, pick a winner, and queue the next draft (Affiliate or Partner). Create Prediction is also an action on Automations and Chat Bot
- **Polls** tile: create a Twitch poll, then End (results stay) or Cancel (Twitch removes it). Channel Points extra votes stay off unless you turn them on. There is no poll queue yet. Create Poll is also an action; if a poll is already live, that fire skips it
- Stream info Edit (title, category, tags, language, labels) opens a popup. Clip from the desk tile. Optional go-live line with **Send to Twitch chat** (off by default)
- Channel Points tab: create, edit, and delete rewards ISB created. Dashboard rewards stay read-only; **Migrate to ISB** / **Migrate all** make paused ISB copies
- Quick Actions: Add Automation, Add Chat Bot, Pause / Resume Automations, plus up to 8 of your own rules

### Wheel
- Colorful animated wheel with smooth spin animations
- Custom color palettes (per-wheel or per-entry)
- Displays viewer Twitch name colors on wheel slices when viewers `!join`
- Transparent background for window capture
- Configurable winner announcement messages with variable substitution
- Remove-on-win mode, allow-duplicates mode
- Quick Launch presets: one click loads and optionally auto-spins any saved wheel

### Twitch Chat Integration
- Viewers join the wheel via `!join`
- Mods and broadcaster control spins entirely from chat
- Full built-in crash recovery and reconnect handling
- EventSub connection for channel point redemptions and all Twitch events
- Optional dedicated **bot account** on Integrations: link a second Twitch account so all chat replies (automations, alerts, chat bot, wheel outcomes, etc.) send as the bot while your broadcaster account stays for triggers. Available on Free. Mod the bot in your channel for higher chat rate limits.

### Alerts System
Animated on-screen alerts for stream events, displayed in the Alert Box widget on your overlay:

**Twitch Alerts**
- Follow, Watch Streak, New Subscription, Resubscription, Subscription Gifter, Subscription Gift Receiver
- Bits / Cheer, Power-Up, Raid, Hype Train Start, Hype Train End, Hype Train Level Up, Goal Achieved
- Ad Break (optional pre-warnings and welcome-back), Shoutout Received, Stream Went Live, Channel Point Redemption
- New Subscription and Resubscription follow Twitch chat announcements (a silent payment / badge change with no chat notice does not fire a New Subscription alert)
- Subscription Gifter is gifter-linked (bulk count). Subscription Gift Receiver fires once per recipient (`{user}` = gifted viewer, `{gifter}` = gifter)
- Watch streak length, resub months, YouTube member months, and Hype Train Level Up can be At least, Exactly, or Every X. Every 10 fires at 10, 20, 30, and so on. A streak of 109 waits until 110. A blank number still matches every event. Hype Train Start and End stay At least or Exactly

Each alert type is fully configurable:
- Custom alert image or GIF
- Custom alert text with variable substitution (`{user}`, `{amount}`, etc.)
- Configurable display duration
- TTS announcement attached to any alert
- Per-alert minimum thresholds (e.g. only alert on raids with 10+ viewers)
- Overview rows have an enable/disable light (same as Automations / Chat Bot); turning a type off and back on restores only the rules that were on before

**Appearance** (per alert)
- Layout, fonts (live preview), colors, highlight, drop shadow, text delay, and fade timings
- Save and load reusable **style presets** (copy-on-apply)
- **Motion:** enter/exit animations (Fade, slides, Scale, Bounce, and from a screen edge) and text enter (Fade, Slide up, Typewriter). Screen-edge options travel between that edge and the alert box. Enter (ms) and Exit (ms) are the travel time.
- **Preset vs Manual** image/text positioning with offset sliders (% of the Alert Box)
- Side-by-side Layout | Motion | Preview columns with inline **Test Alert** (motion, sound, and TTS). **Mute sound** on that preview skips the alert sound file; animation and TTS still play. **In Capture Window** also plays that test on the Capture Window, including the parked window OBS captures. Viewers see and hear it. Sound and speech play once, on the Capture Window, when the queue is running, the window is open, and an Alert Box is visible. Otherwise the test stays in the preview. Live alerts stay the same.
- Main Text and Subtext style editors sit side by side when the alert type supports subtext; they stack if the edit pane is narrow
- Overflow content **soft-fits** (uniform scale-down) so image and text stay visible; preview matches the live overlay
- Older alerts without a saved style keep the previous default look

**Custom Alerts**
Create alerts for trigger types that aren't covered by the built-in per-type sections, from the **Custom Alerts** section on the Alerts page:

| Trigger | Details |
|---------|---------|
| Community Goal Reached | When a community goal hits its limit |
| Counter Tier Reached | When a counter crosses into the next configured tier |
| Counter Value Changed | When a counter goes up, down, or either way (once per change) |
| First Chat Message | Walk-on / catch-all on a viewer's first message |
| Chat Command | Your own `!command` |
| Timer | Interval / countdown-driven alert |
| Action Only (Run Alert) | No event trigger — only plays when an Automation (or other Actions) uses **Run Alert** |

Custom alerts support the same overlay options as built-in alerts (image/GIF, sound, alert text, TTS, and chat response). When multiple alert rules match the same event, the most specific alert fires (exact-amount and dedicated rules beat catch-alls). Free includes **3** custom alerts; Pro is unlimited.

**Run Alert action**
On Automations, Chat Bot, Viewer Points shop items, Chat Games, and other places that use Actions, enable **Run Alert** and pick any Alerts-page alert (built-in types, Custom Alerts, or Action Only). When the parent rule fires, that alert plays with the parent event’s context (`{user}`, amounts, etc.). The chosen alert must be enabled; its own cooldown/limits still apply.

### Overlay Layout Editor
Design exactly what gets captured by your streaming software using the built-in layout editor:

- Multiple named layouts (switch between them live or with hotkeys)
- Landscape and Vertical headings split the list. Drag a row to reorder it within that group. The new order is saved.
- Duplicate a layout, widgets included, when you want the same setup under a new name
- Drag-and-drop widgets onto a 1920?1080 (or custom) stage canvas
- Resize widgets with handles, set precise positions
- Global hotkeys to switch layouts or toggle individual widget visibility
- Preview all widgets live from inside the editor

> **Important:** To see your Overlay Layout on stream, add a **Window Capture** in OBS or Streamlabs. The steps, and Landscape capture and Vertical capture, are on [Capture windows](https://isbsuite.com/features/overlay-layout/index.html#capture).

**Widget Types**

| Widget | Description |
|--------|-------------|
| **Wheel** | Marks where the spinning wheel renders in the capture |
| **Alert Box** | Region where stream event alerts appear |
| **Point Drop** | Shows point drop images/GIFs when a drop is active |
| **Static Image** | Any image or logo placed on your stage |
| **Browser Source** | Renders a live web page (URL) inside the capture, like an OBS/Streamlabs browser source |
| **Random Image Picker** | Displays one randomly chosen image from a Random Image Picker; re-rolled by the "Randomize Image Picker" automation action |
| **Timer Widget** | Delay-queue countdown or Live Clock (Subathon); see [Timer Widget](#timer-widget) |
| **Goals** | Live Community Goal progress bar; bind any goal and style the bar per placement |
| **Twitch Clip** | Region where a Play Clip action shows a public Twitch clip. Blank until something plays |
| **Image Flight** | Landing box an image flies into. Spawn, travel, and end images, optional sounds, and a flight area you see while the widget is selected |
| **Character Playfield** | *(coming soon)* |

### Character Studio
*(coming soon)*

### Viewer Points
Create a custom channel currency with a redeemable shop and point drops:

**Currency Settings**
- Internal name, display name, and balance chat command (e.g. `!points`)
- Customizable balance response, not-enough-points message, and redemption confirmation message

**Earn Rules**
- **Watching (live presence):** award on a schedule while viewers are in chat during a live stream. Requires **Stats > Watch Time** (same live chat presence poll)
- **Event rules:** chat, follow, sub, resub, gift (gifter and receiver), raid, bits (cheers and Power-Ups), and channel-point redemption. Gift bombs pay the gifter once per gifted sub. Bits, raid, and gift count support At least / Exactly (leave blank for every event). Resub months and YouTube member months can also be Every X: every 10 pays at 70 when they are at 67 months, once per event, not per month. A blank number still pays every event. Bits, Super Chat, and Super Sticker stay At least or Exactly. Tiltify donations are not an earn trigger
- **Watching**, **Subscription**, and **Resubscription** can add extra points for current T1 / T2 / T3 subscribers (Prime counts as T1). Set the base to 0 if only subscribers should earn

**Viewer Commands**
- **Balance command:** viewers type `!points` (or your custom command) to check their balance
- **Give command:** viewers give their own points to another chatter (`!givepoints`)
- **Gamble command:** viewers wager their points on a configurable win-chance roll (`!gamble 50`, `!gamble 50.2`, `!gamble 34.7%`, or `!gamble all`). Decimal amounts and percents round to a whole stake before the roll.
- Each command supports **aliases** ? alternate names that run the same command
- Optional **Match anywhere in message** (Advanced Settings) so the command can appear mid-chat (e.g. `/me !points`), not only at the start

**Admin Commands**
- Admin give command: broadcaster/mods award points to any viewer from chat
- Supports aliases like the other viewer-points commands
- Same optional **Match anywhere in message** toggle in Advanced Settings

**Shop Items (Redeemables)**
- Viewers spend points to trigger actions: load a wheel, play a sound, start a giveaway, send a chat message, increment a counter, or trigger any saved automation
- Per-item price and customizable purchase confirmation message
- **Advanced Settings:** permission, time cooldown, per-stream limits (optional chat replies), **command aliases**, and optional **Match anywhere in message**. Same unified editor as Balance / Give and other commands; longer aliases pass the remainder as `{input}`

**Point Drops**
- Timed events where a configurable image or GIF appears on the overlay
- Chatters type a command to claim; each claim awards **Points Per Claim** (default 1) and consumes one **claim slot** from the pool
- Claim command supports **aliases** and optional **Match anywhere in message** (Advanced Settings)
- Configurable spawn interval, spawn chance, display duration, claim slot range, and Points Per Claim
- Spawn/claim messages support `{amount}` for the configured award
- Optional already-claimed chat reply when a viewer tries to claim again on the same drop (one claim per viewer). Leave empty to stay silent
- Supports "only when live" mode to skip during starting-soon screens

### Powerful Automation System
Connect any stream event to any action. Automations live in the **Automations** tab.

**Share a setup.** Export on an automation, Chat Bot command, Chat Game, custom alert, or shop item lists the setups and media before you save the file. Import Package on any of those pages can update the copy this PC added from that same file, or add another copy. Balances, goal progress, queues, viewer lists, and Discord webhook URLs stay on this PC. A package that was edited after export is refused. Free packages stop at 2 GB and Pro at 25 GB.

**Trigger Types**

| Trigger | Details |
|---------|---------|
| Channel Point Redemption | Matches by reward title; auto-detects reward ID after first redemption |
| Walk-on Sound | Fires on a viewer's first chat message per stream (leave username blank for every chatter, or name a specific person); blank and named can both fire; supports "only when live" |
| First-Time Chatter | Fires once the first time a viewer chats (not each stream). Existing viewers already in your data are not treated as first-time after an update. Optional only when live. For starting currency, add a Viewer Points First-Time Chatter earn rule |
| Bits / Cheer | At-least or exact bit amount (chat cheers only) |
| Power-Up | Bits spent on Gigantify, Celebration, Message Effect, or custom Power-Ups; at-least or exact amount. Community goals and viewer-points Bits earn still count those bits |
| Subscription Gifter | At-least or exact gift count (gifter is `{user}`) |
| Subscription Gift Receiver | Once per recipient; recipient is `{user}`, gifter is `{gifter}` |
| New Subscription | Any tier, or filtered by Tier 1/2/3 |
| Resubscription | Any, or a tier and/or months. Months can be At least, Exactly, or Every X (67 waits until 70 for every 10). Blank months matches any resub |
| Follow | Any new follow |
| Raid | Any raid, or with minimum viewer count |
| Hype Train Start | Once when the train begins. Level Up does not fire on start |
| Hype Train End | Any level, or minimum level |
| Hype Train Level Up | Once per level increase, including levels Twitch skipped. At least, Exactly, or Every X (every 2 fires at 2, 4, 6, and later even levels). Blank matches any level-up. Hype Train End stays At least or Exactly |
| Goal Achieved | Any goal type, or filtered by type string |
| Ad Break | Any duration, or a specific ad length; optional chat warnings before the ad; optional welcome-back when ads end |
| Shoutout Received | Any shoutout from another broadcaster |
| Stream Went Live | Once per broadcast (not on reconnect or mid-stream app restart with the same stream id) |
| Custom Chat Command | Your own `!command` with permission level, optional cooldown, **aliases**, and optional **Match anywhere in message** |
| Counter Tier Reached | When a viewer (per-user counter) or the channel (global counter) crosses upward into the next configured tier on a selected counter; fires once per tier gained if several thresholds are crossed in one increment |
| Counter Value Changed | When a counter's value actually changes (once per change, not per unit); filter by increases / decreases / either way, and optionally by counter |
| Community Goal Reached | When a community goal hits its limit (optional filter by goal) |
| Live Timer Ended | When a countdown Live Clock hits zero, or a count-up Live Clock reaches its max (optional preset filter). Manual `!endtimer` abort does not fire this |
| Chat Message Match | Specific chatter (e.g. a bits-sound bot) whose message matches a pattern with `<amount>` (e.g. `used <amount> bits`); that number becomes `{amount}` |
| Timer / Interval | Repeating interval (Automations tab) |

**Count each unit:** quantity triggers (Bits, Power-Up, Gift Subs, Raid, Hype Train, Tiltify, Chat Message Match) can expand one event into multiple runs (e.g. a 20-gift bomb runs 20 times, or every 100 bits). Off by default; the editor shows a live match + run-count preview.

**Multi-trigger support:** one automation can respond to multiple different trigger types simultaneously.

**Actions per Automation**

| Action | Details |
|--------|---------|
| Load & Spin Wheel | Pick any saved preset; optionally auto-spin, or drop each winner until the next stream |
| Play Sound | Queue an audio file with 0 to 200% volume control |
| Send Chat Message | Custom text with variable substitution (Twitch chat) |
| Discord Webhook | Post to one or more named Discord webhooks (see [Discord Webhooks](#discord-webhooks-optional)) |
| Counter Action | Change by (signed amount) or Set to (including 0 to reset); amount from a number, another counter (+/−), or a random min–max range rolled each fire |
| Start Giveaway | Open a timed viewer-entry giveaway |
| Show Alert | Display an on-screen alert box event |
| Text-to-Speech | Speak an announcement with your Amazon Polly account or a Google Cloud service account |
| Timer | Countdown before actions fire; optionally show the countdown on a [Timer Widget](#timer-widget) (delay queue — not Subathon) |
| Live Timer | Drive a Live Clock on a Timer Widget. Countdown or count up. Starts at plus a per-trigger Add / Start / Ignore table. Applies immediately, even alongside a delay Timer |
| Randomized Action | Pick one of several action sets at random (different sounds, messages, wheels, etc.) |
| Run Chat Bot or Automation | Trigger another Automations rule or Chat Bot overview item (searchable; chains keep the original chatter's variables) |
| Push Community Goal | Add progress to one or more goals; optional **Use amount from trigger** (Bits cheer, Power-Up bits, or Chat Message Match `<amount>`) |
| Enable / Disable | Search Overview items by type or name (Chat Bot, Automations, Alerts, shop, currencies, point drops, Community Goals, Saved Lists) and enable or disable that list immediately |
| Create Clip | Create a Twitch clip of the current stream (must be live) |
| Play Clip | Play a public Twitch clip in a Twitch Clip overlay widget, or stop the one showing. A link replays that clip; `{input}` or `{clipUrl}` fills in at fire time |
| Play Image Flight | Start a saved Image Flight on every capture that is showing it. One sound plays. A trigger during the flight waits, up to five |
| Set Title / Category | Change the stream title and/or category. Title fields use the same variables as Send Message |
| Create Prediction | Start a Twitch Channel Points Prediction (title, 2-10 outcomes, 30-1800s). Queues on Stream Manager if one is already live. Hidden until you grant Predictions |
| Create Poll | Start a Twitch poll (title, 2-5 choices, 15-1800s). Channel Points extra votes stay off unless you turn them on. If a poll is already live, that fire skips it. Hidden until you grant Polls |
| Channel Points | Change cost, pause, or cooldown on ISB-managed rewards. Reset after (default 10 minutes) restores the first snapshot |
| OBS Studio | Switch scenes, show or hide sources, mute, set volume, start or stop stream or record (OBS 28+ WebSocket). Hidden until you Connect. ISB Suite does not start OBS |
| Streamlabs Desktop | Same scene / source / mute / stream operations on Streamlabs Remote Control (default port 59650). Volume is 0-100%. Hidden until you Connect. ISB Suite does not start Streamlabs |
| Send Keybind | Tap one key combination on this PC. The focused app, or the app that owns that hotkey, receives it. Some games ignore simulated keys |
| Spotify | Pause, resume, skip, shuffle, repeat, queue, play now, play a playlist, or Pause Then Resume At End on the connected Spotify app (hidden until you Connect) |

**Cooldown & Limits:** Every automation can combine a time cooldown (None / Global / Per-User) with per-stream limits (max fires globally and/or per user; `0` = unlimited). Optional **burst**: if used N times within a window you set (for example 5 times in 30 seconds), a longer cooldown starts. The normal per-use duration is independent and can be off. Limits reset when a new stream session starts (same boundary as walk-ons). Separate optional chat replies for “on cooldown” vs “hit limit.” Channel Point redemptions: Twitch still accepts the redeem and charges points. ISB Suite only skips running the automation when blocked (reject/refund is not supported yet).

**Command Aliases:** Chat command triggers accept alternate names that fire the same automation. Longer matching aliases win when several could match, and any leftover text after the alias becomes `{input}`.

**Bypass Sound Queue:** play a sound immediately (overlapping) instead of waiting in queue.

**Randomized Action:** Enable on any automation (or shop item / chat game) to define multiple action sets. Each trigger randomly runs one set: uniform random, or **no repeat until all** so every set plays once before any repeats. Optional **Limit Action Sets by a counter**: matching conditions combine their set numbers, then one set is picked; Otherwise covers misses (including count 0 if you do not cover it). Useful for varied hype sounds, rotating chat responses, unpredictable wheel loads, or a loyalty jackpot from a single command. Full steps: [Randomized Action](https://isbsuite.com/features/actions/randomized-action).

**Import / Edit / Export lines:** On Randomized Action, **Import** opens a file picker (`.txt` or `.csv`), then an **Import lines** dialog so you can still edit the text. Choose Append or Replace. Leave **Each line starts with an Action Set name** off to use the whole line as the message and the name. Turn it on for `name | message`, or import a CSV whose first column is the name and whose second column is the message. Optional **Copy other actions from the selected set** copies that set's extras (sound, TTS, wheel) onto every imported line, then overwrites Send Message. **Edit lines** is a searchable list of the sets you already have (double-click a line to jump to that set's Actions; **Edit as text** for a plain list, which does not rename the set). **Export** writes a `.txt` of Send Message templates, one per line, or a `.csv` of `Name,Message`. The file is copied in; ISB Suite does not watch it on disk. Full steps: [Randomized Action](https://isbsuite.com/features/actions/randomized-action#import).

**Timer:** Enable the Timer action to delay everything else on the rule until the countdown finishes. Link a Timer Widget preset to show the live countdown on your overlay while chat, alerts, and other deferred actions wait.

**Live Timer:** For a subathon-style extendable clock, enable **Live Timer** (not the delay Timer). **Create new** picks a Timer Widget preset, Starts at, and the per-trigger time table. Each Add starts at 1. **Adjust an existing timer** sets a multiplier on the Add rows of a Live Timer you already set up (2 doubles that row). Leave a row blank to keep it. Save, and the next Add uses the new number. Time already on the clock stays as it is. Start and the chat clock commands are not scaled. **Reset after** on Adjust an existing timer puts those rows back when the time ends. Uncheck it to keep the new number.

**Run Chat Bot or Automation:** Enable this action and pick any item from Automations or the Chat Bot overview (channel commands, timed messages, built-ins like `!join` / `!spinwheel` / Watch Time / Follow Age, chat-game start or join, Viewer Points balance/give/gamble/admin/shop/drop claim, or a community goal check). The picker is searchable. Targets that need typed chat arguments (for example give/gamble) use leftover text from the parent fire when available; otherwise they behave like typing the command alone. Arg-only built-ins (`!addgoal`, `!removegoal`, `!endtimer`, `!addcommand`, `!editcommand`, `!enablecommand`, `!disablecommand`) are not listed. Rule targets must be enabled; Alerts stay on the separate **Run Alert** action.

**Automation Chains:** When a Chat Bot command or Automation uses **Run Chat Bot or Automation** to trigger another rule (which can itself trigger another), every hop keeps the **original chatter's data** — `{user}`, `{userId}`, badge flags, bits, subs, and the rest. Chains can run up to **20** hops; genuine loops (A -> B -> A) are stopped automatically with a warning in the log. When a wheel entry win triggers an automation, `{winner}` resolves to the winning entry's name.

### Chat Bot
Automated chat messages driven by the same rule engine as Automations, managed in the **Chat Bot** tab:
- Respond to custom `!commands` with permission levels, cooldowns, and **aliases**
- Optional **Match anywhere in message** so the command can fire mid-chat (e.g. `/me !discord`), not only at the start; longest matching command still wins; `{input}` is the text after the matched command
- Optional **Don't trigger from the broadcaster or linked bot** so the command will not fire from your Twitch account or a linked bot account (prefix or mid-message). Same rule either way you send chat
- Post scheduled or event-driven messages with variable substitution
- Share the same trigger and action building blocks as Automations
- Mods can create or update a basic reply from chat with `!addcommand` / `!editcommand` (aliases `!addcom` / `!editcom`; default Moderators). Add fails if the name exists; edit changes response text only
- Mods can turn a Chat Bot custom command on or off with `!enablecommand` / `!disablecommand` (aliases `!enablecom` / `!disablecom`; default Moderators). One name only. Cannot change built-ins, Automations, Chat Games, Alerts, or these commands
- Overview enable/disable lights also cover Chat Game start/join, Viewer Points commands, and Community Goal check command cards (same as other Chat Bot rows)
- **Export Commands** on Overview saves a CSV of every command card on the page (channel commands, timed messages, built-ins, Chat Games, Viewer Points, Community Goals, Saved Lists, Live Timer). Aliases are listed in Description. Saved Lists export both Read and Add. The file is not an import.

### Counter System
Track numbers that persist across streams:
- **Global Counters:** single shared value (e.g., "Deaths This Stream", "Wheels Spun")
- **Per-User Counters:** separate value per Twitch viewer (e.g., "Times Won", "Giveaway Entries")
- On **Counter Stats**, each per-user counter card shows a **Total** in the header (sum of all users)
- Optional **thousands separators** (`1,234`) per Number counter (off by default). Toggle on Stats, Counter Options, or Create Counter. Chat, alerts, TTS, and Discord use the same setting. Watch Time and CSV stay raw integers
- Change from automations, entry actions, or viewer-points redemptions via **Counter Action**: **Change by** (signed number, ± another counter, or a rolled range) or **Set to** an absolute value (0 resets). Example: Change by −[tax pot] on a viewer's balance, then Set the pot to 0. Range amounts (e.g. −100 to 100) roll once each time the action fires. `{amount}` is the resolved amount from the first counter action.

**Counter Tiers:** Any counter can have a tier ladder (e.g. 0 = Bronze, 10 = Silver, 50 = Gold). The active tier updates automatically as values change and is shown on the Stats page. Use `{counterTier}` in chat or alert templates after an increment action, on a **Counter Tier Reached** automation trigger (the tier that was just gained), or `{counterTier:CounterName}` to read any counter's **current** tier for that user.

**Leaderboards in chat:** Use `{top5Counter:CounterName}` in any template to list the top 5 viewers on a per-user counter (e.g. `{top5Counter:Wins}` ? `1. Alice 100, 2. Bob 80, 3. Charlie 60, ?`). Global counters do not support this token.

### Community Goals
Track stream-wide milestones (bits, subs, follows, raids, chat bot lines, or manual pushes from automations). Managed in the **Community Goals** tab.

- Set a limit and one or more **accumulation modes** (checkboxes; combine freely): **Manual**, **Twitch Data** (several EventSub sources at once: Bits / Cheer, Power-Up, New / Resub / Gifted, follows, raids), **Chat Message**, **Viewer Points**, and/or live channel totals (Followers, Subscribers, or Sub Points: the bar is the live number, not this-session increments)
- **Chat Message** watches a specific chatter and a message pattern with `<amount>` (e.g. `used <amount> bits`). Useful for extension/Blerp bits that never fire as Twitch cheers (`CoolViewer used 25 bits to play ...` becomes +25). Prefer this *or* a Chat Message Match automation that pushes the same goal; do not use both, or progress doubles
- **Viewer Points:** bind a currency so viewers spend 1:1 into the goal (optional contribute command such as `!goal 50`; same name as Check is fine). **Refund VP** credits those points without unwinding Goal Reached
- When the limit is hit: **Carry Over**, **Zero Out**, or **Stop at limit** (bar stays full, Goal Reached fires once, further progress including VP contribute stops until Reset)
- Automations can also use **Chat Message Match** plus **Push Community Goal** with **Use amount from trigger**
- Optional **Check Command** per goal (e.g. `!bitsgoal`) so anyone in chat can ask for progress
- Customizable response template. Default `{goalProgress}` replies like `15/100`
- **Advanced Settings** on check commands (same as other chat commands): aliases, match anywhere, permission, cooldown, and per-stream limits
- Check commands also appear on the **Chat Bot** overview; Edit opens that goal's settings
- Trigger automations or Custom Alerts on **Community Goal Reached**
- Place a **Goals** widget on Overlay Layout to show the bar on stream

### Chat Games
Run mass-entry chat games where viewers join from chat, stake a counter value, and get independent or shared outcomes. Managed in the **Chat Games** tab; each game is its own rule with the same trigger and action building blocks as Automations.

**Built-in presets**

| Preset | What it does |
|--------|--------------|
| **Heist** | Timed window; viewers bet a variable amount; each entrant gets an independent roll; winners double their stake |
| **Lottery** | Fixed entry fee; one winner takes the whole pool when the window closes |
| **Duel** | Challenge another viewer (`!duel user amount`); they accept or decline; 50/50 transfers the stake from loser to winner |
| **Solo Gamble** | Instant per-user house bet (formerly labeled Duel). Each trigger rolls win/lose with separate Win and Lose action phases |
| **Percentile roll** | Dice / range outcomes. Roll a custom min–max (e.g. 1–100 or 1–105), run different actions per band; optional alternate tables per viewer login |
| **Blank sandbox** | Timed session with free join. Configure triggers and actions yourself |
| **Instant action** | No timed session. Fires through the automation engine on trigger |

**Game types** also include **Dice / Range Outcomes**: pick any start trigger (command, channel points, etc.), set the die range, then build outcome bands (e.g. 1–98 normal, 99–105 crit). Each band uses the full action editor (chat, sound, alert, counters, Run Automation, randomized action sets, …). Overlapping bands on the same roll all run in list order and share one `{roll}` (each band sees its own `{outcome}` name while it runs). Use the **Outcome profile** dropdown for the Default table or a copied table for a specific Twitch login. Start Chat Command Advanced Settings holds aliases, Match anywhere, optional Don't trigger from the broadcaster or linked bot, and permission; cooldown and stream limits sit on the shared Start Triggers Cooldown & Limits card. Join command is the command name field only.

**Import Actions:** In the shared Actions editor (Automations, Chat Bot, Chat Games phases/bands, and other hosts), use **Import from Automation / Chat Bot** above Randomized Action to replace the current actions with a copy from another Automation or Chat Bot command — flat actions stay flat; Randomized Action Sets copy as-is. Triggers and cooldown/limits stay on the host you’re editing. The source rule is unchanged. To peel off one outcome for reuse, open Randomized Action and use **Extract** on an Action Set (optionally remove it from the parent after). For Dice / Range Outcomes, import into a band and delete unwanted sets as needed.

**Configure (timed / gamble games):** join command (with optional **aliases** and **Match anywhere in message**), stake counter, win chance, payout mode (multiplier on stake or split pool), session duration, and chat messages for open/join/summary/cancel. **Countdown Warnings** let you edit the reminder message and choose any number of remaining-time offsets (seconds, minutes, or hours); offsets at or beyond the session length are skipped. Start commands also support Match anywhere in Advanced Settings. Chain sounds, alerts, wheels, or other automations to open, join, resolve, win, or lose phases.

**No Winners phase:** timed games (e.g. Heist) can run a dedicated action phase when people joined but nobody won. It runs **instead of** **When Session Ends** and the **Summary When Game Ends** chat message. Use `{losersList}` / `{totalLost}` in responses. **If No One Joins** is unchanged.

**Variables:** `{totalPool}`, `{totalPaidOut}`, `{winnersList}`, `{winnerCount}`, `{userStake}`, `{userPayout}`, `{timeLeft}`, `{minBet}` / `{maxBet}`, and for dice games `{roll}` / `{outcome}`. **Duel** also uses `{acceptCommand}`, `{declineCommand}`, `{timeout}`, `{opponent}` / `{target}`, `{winner}`, `{loser}`. See [Message Variables](#message-variables).

### Queue System
Four independent queues keep everything organized, each shown as its own column on the Home page:

**Wheel Queue**
- Pending wheel loads and spins
- Shows what's next from automations, commands, or viewer point redemptions
- Controls: **Pause**, **Skip**, **Clear**

**Sound Queue**
- Audio files waiting to play
- Controls: **Pause**, **Skip**, **Clear**
- Sounds linked to a wheel play at spin time instead of the general queue

**Giveaway Queue**
- Active and pending viewer giveaways
- The current giveaway runs at the top; the next join phase opens only after winner chat and TTS finish (~1 second gap), including when a giveaway expires with no entries
- Controls: **Pause**, **Skip**, **Clear**

**Alert Queue**
- On-screen alerts waiting to display in the Alert Box widget
- Plays queued stream-event alerts one at a time
- Controls: **Pause**, **Skip**, **Clear**

### Giveaway System
Run timed viewer-entry giveaways from automations or viewer point shop items:
- Chatters enter via a configurable command (default: `!giveaway`)
- Auto-spins the wheel after a configurable duration (seconds, minutes, or hours)
- Configurable open/already-joined/winner chat announcements
- **Countdown warnings** (Advanced settings): editable reminder message plus custom remaining-time offsets (sec/min/hr); offsets at or beyond the giveaway length are skipped
- Duplicate-entry protection with per-user cooldown on the "already joined" reply
- Optional counters. **(No counter)** pays nothing and saves nothing. **Winner reward** adds its amount only to the winner, including a Viewer Points counter. Under Advanced, **Join counter** and **Win counter** each add 1. A repeat join does not count again. A re-join after removal does. Who redeemed the giveaway is a Counter Action on the same rule. Numbers show on Stats, in CSV export, and in `{counter:Name}`
- Optional winner TTS announcement

### Text-to-Speech
Speak winner announcements and alert callouts aloud with your own account:
- Connect Amazon Polly (access key) or Google Cloud (project, billing, Cloud Text-to-Speech API, and a service-account JSON key) under Integrations
- Searchable voice list, split into Amazon Polly and Google Cloud. A Google row is labeled Google Cloud, such as Google Cloud · Standard C (US English)
- Configure voice and volume per automation, alert, or giveaway winner
- A saved voice from the other account stays selected, except a blank voice or Brian, which uses a Google Standard voice when only Google is connected. A disconnected account skips its own voice until you connect it
- Spoken text may contain `&`, `<`, and `>`

### Per-Entry Actions
Each wheel entry can have its own actions when it wins:
- Play a sound file with volume control
- Send a custom chat message (supports variables)
- Run a Counter Action (Change by / Set to; number, ± counter, or range)
- Trigger another automation (cascade into a second wheel!)
- Override the wheel's winner announcement
- Set a custom color for that entry's slice

---

## Integrations

Manage all connections from the **Integrations** page. **Twitch** is the integration most streamers need. OBS Studio, Streamlabs Desktop, Spotify, Tiltify, and Discord are optional.

### Twitch
- Sign in with your Twitch account using device-code OAuth (no manual token copy-paste)
- Grants chat read/write and EventSub access
- **Chat:** reads commands and sends bot messages
- **EventSub:** receives channel points, follows, subs, raids, bits, Power-Ups, hype train, goals, ad breaks, shoutouts

### OBS Studio *(optional)*
- OBS 28+ with the built-in WebSocket server (Tools, WebSocket Server Settings)
- Set host, port, password, and Auto Connect. Reconfigure applies new settings without keeping the old socket
- After Connect, Automations and Chat Bot get an OBS Studio action. Disconnect stays disconnected on the next launch; the empty action card stays hidden until you Connect again
- ISB Suite does not start OBS. Full steps: [OBS Studio](https://isbsuite.com/features/actions/obs)

### Streamlabs Desktop *(optional)*
- Streamlabs Remote Control websocket (default port 59650). On the same PC, host is `127.0.0.1`. Do not paste Streamlabs' IP Addresses list
- Set host, port, API token, and Auto Connect. This card is separate from OBS Studio
- After Connect, Automations and Chat Bot get a Streamlabs Desktop action (volume is 0-100%). ISB Suite does not start Streamlabs
- Full steps: [Streamlabs Desktop](https://isbsuite.com/features/actions/streamlabs)

### Spotify *(optional)*
- Guided setup: your own Spotify Developer app and Client ID (no secret), then **Connect with Spotify**. Requires Spotify Premium
- ISB Suite commands the Spotify app on your PC. It never plays Spotify audio itself
- Automations can pause, resume, skip, shuffle, repeat, queue a track, play now, play a playlist, or **Pause Then Resume At End** (pauses before Play Sound, then resumes when that rule's sound, TTS, alert overlay, or auto-spin wheel finishes)
- Queue / Play now accept a song name, an open.spotify.com/track link, or a `spotify:track:` URI. Play playlist accepts one playlist link and starts it from the first item. Album links, and playlist links on Queue or Play now, are not supported
- Built-in `!sr` / `!songrequest` and `!remove` / `!removesong` stay hidden until you Connect. Set command, permission, cooldown, confirm reply, and per-viewer queue caps (default 5) from Integrations, Spotify, Song Request
- Full steps: [Spotify](https://isbsuite.com/features/integrations)

### Tiltify *(optional)*
- Connect a Tiltify charity campaign via OAuth
- Polls for new donations and checks campaign totals and milestones
- Token auto-refresh, with a reconnect window if authentication expires mid-stream

### Discord Webhooks *(optional)*
- Under **Integrations ? Discord Webhooks**, add one or more **named** webhooks (paste each channel webhook URL from Discord: Server Settings ? Integrations ? Webhooks)
- **Save**, then **Test** a webhook to confirm delivery
- In any automation, add the **Discord Webhook** action: pick one or more webhooks, reuse the text from your **Send Chat Message** action, and/or write a Discord-only message
- One automation can post to **multiple webhooks at once**
- The same variables (`{user}`, `{count}`, `{counterTier}`, etc.) are resolved before sending; Discord messages are capped at 2,000 characters
- If you previously had a single Discord webhook, it is migrated as **"Default"** automatically; older "send to Discord" checkboxes on Send Chat Message are converted to the Discord Webhook action

### Text-to-Speech
- Amazon Polly or Google Cloud, under Integrations. Each company bills its own account
- Works for any automation, alert, or giveaway winner TTS action once that account is connected

### Want another integration?
ISB Suite is an ongoing project. If there's a platform or service you'd like integrated, [request it by opening an issue](https://github.com/Thadestroy/ISBSuiteReleases/issues). Feedback and ideas help shape what gets added next.

---

## Chat Commands

### Viewer Commands
| Command | Description |
|---------|-------------|
| `!join` | Join the current wheel (when a session is active) |
| `!points` | Check your viewer points balance (or your custom command name) |
| `!shop` / `!shop 2` | List shop buy commands and prices. `!shop 2` turns the page. The line does not name the currency. Twitch and YouTube pages differ |
| `!command` / `!command 2` | List the chat commands that viewer can use. `!command 2` turns the page. `!cmd` and `!commands` do the same thing. Role and specifically allowed viewers are included. Off, locked, and wrong-chat commands are left out. Aliases are left out. Twitch and YouTube pages differ |
| `!givepoints @user amount` | Give your own points to another viewer |
| `!gamble amount` | Wager points on a configurable win-chance roll (`amount`, `amount%`, or `all`; decimals allowed and round to a whole stake) |
| `!giveaway` | Enter an active giveaway |
| `!sr` / `!songrequest` | Queue a song on the connected Spotify app (hidden until you Connect). Default permission Everyone. Per-viewer cap default is 5 |
| `!remove` / `!removesong` | Undo that chatter's last `!sr` (last in, first out). Spotify cannot delete a queued song; ISB Suite skips it when it would play |
| *goal contribute* | On a Community Goal with Viewer Points mode, type the contribute command plus a whole number (e.g. `!goal 50`) |
| *any shop command* | Spend points on shop items you've configured |

### Mod & Broadcaster Commands
| Command | Description |
|---------|-------------|
| `!startwheelspin` | Start a new session with an empty wheel, enables `!join` |
| `!endwheelspin` | Stop accepting new entries (disables `!join`) |
| `!spinwheel` | Spin the wheel |
| `!resetwheelspin` | Clear the wheel and end the session |
| `!endtimer {name}` | End an active Live Clock (abort to Idle; does not fire Live Timer Ended) or skip a delay-queue Timer countdown without running deferred actions |
| `!pausetimer {name}` | Pause a Live Clock on a named Timer Widget preset |
| `!resumetimer {name}` | Resume a paused Live Clock |
| `!addtime {name} {duration}` | Add time to a Live Clock. One amount (`5m`, `30s`, `1h`) or pieces that add (`3m 12s`, `1h 3m 12s`) |
| `!removetime {name} {duration}` | Remove time from a Live Clock. Same duration as `!addtime`, including `3m 12s`. Count up stops at 0:00 and keeps running |
| `!settime {name} {duration}` | Set a running or paused Live Clock (`5m`, `3m 12s`, `0`). Pieces add together. Does not start an idle clock. 0 ends a countdown and leaves a count-up clock at 0:00 |
| `/raid login` | Official Twitch raid from Stream Manager Chat (must be live). Not posted as a chat line |
| `!so @user` / `!shoutout` | Shout out a channel (Nightbot style). Customize the template in Chat Bot. Built in; does not use a Free chat command slot |
| `!addcommand {name} {response}` / `!addcom` | Create a simple Chat Bot reply command (default Mods). Fails if the name already exists. Built in; does not use a Free chat command slot |
| `!editcommand {name} {response}` / `!editcom` | Update the response text of a Chat Bot custom command (default Mods). Cannot change built-ins or Automations |
| `!enablecommand {name}` / `!enablecom` | Turn a Chat Bot custom command on (default Mods). One name only. Cannot change built-ins, Automations, Chat Games, or Alerts |
| `!disablecommand {name}` / `!disablecom` | Turn a Chat Bot custom command off (default Mods). Same limits as `!enablecommand` |
| `!vpgive @user amount` | Give points to a viewer (admin give command) |
| `!customcommand` | Any custom command you've set up in Automations |

**Permission levels for custom commands:**
- **Everyone:** any viewer
- **Followers+:** followers, plus subs, VIPs, mods, and the broadcaster
- **Subscribers:** subs, VIPs, mods, broadcaster
- **VIPs:** VIPs, mods, broadcaster
- **Moderators:** mods and broadcaster only
- **Broadcaster:** broadcaster only

**Command aliases:** Automations, Chat Bot commands, Chat Games join commands, Viewer Points commands, shop items, point drop claim commands, and Community Goal check commands can all define alternate names. Viewers can type any alias; the longest matching alias wins when several could match.

**Match anywhere in message:** Chat Bot commands, Custom Alerts chat commands, Chat Games start/join commands, Viewer Points commands (balance, give, gamble, admin give, shop redeem, point-drop claim), and Community Goal check commands can optionally match as a whole word anywhere in a chat message, not only at the start. Useful for `/me !command` and mid-chat triggers. Space-boundary rules still apply (e.g. `!spin` will not match inside `!spinwheel`). Off by default.

**Don't trigger from the broadcaster or linked bot:** On Chat Bot, Custom Alerts, Automations Chat Command, Chat Games start, and Saved Lists, an optional per-command toggle skips the streamer and a linked bot account (prefix or mid-message). Same rule either way you send chat. Off by default.

**Permission, cooldown & limits:** Viewer Points commands (including shop redeem and point-drop claim), Chat Game join, Community Goal check and contribute commands, and related editors share one Advanced Settings block for permission, time cooldown (optional burst after N uses in a window), and per-stream limits (with optional chat replies). New limit fields default to unlimited; existing cooldowns keep working.

---

## Message Variables

Use these in chat messages, alert text, and TTS text. In the app, the Variables button groups **Available** tokens (Active for this trigger / This screen / Global by name) and keeps everything else under a collapsed **Other variables** list with search.

| Variable | Value |
|----------|-------|
| `{user}` | Display name of the user who triggered the event (Subscription Gift Receiver: the recipient) |
| `{randomViewer}` | Random current chatter's display name (including the linked bot). Same name for every use on one fire. Only fills while live; empty chat or offline substitutes nothing |
| `{gifter}` | Gifter display name (Subscription Gift Receiver only) |
| `{winner}` | The winning wheel entry's text (also works in automations triggered by a wheel entry win) |
| `{entry}` | Alias for `{winner}` (wheel); Saved Lists use `{entry}` for list entry text |
| `{wheel}` | Name of the current wheel preset |
| `{amount}` | Shared numeric value for chat/TTS and alerts: Counter Value Changed abs-delta, wired Counter Action amount, community-goal delta, bits, raid/shoutout viewers, resub months, gift count, hype level, or ad seconds (one matched trigger per fire). Prefer `{bits}` / `{subs}` when those apply. There is no separate `{months}` or `{viewers}` token |
| `{message}` | Alert overlay text typed by the viewer (same source as `{input}`) |
| `{input}` | User message or leftover text after a command / alias |
| `{bits}` | Bits spent (Bits / Cheer or Power-Up trigger) |
| `{subs}` | Sub or gift count |
| `{reward}` | Channel point reward title |
| `{count}` / `{value}` | Counter value after the current change (first Counter Action row, or trigger counter on tier/CVC fires) |
| `{oldValue}` | Counter value before a Counter Value Changed trigger |
| `{delta}` | Signed amount the counter changed by (Counter Value Changed) |
| `{counter:CounterName}` | Current value of a specific named counter (always offered in the picker) |
| `{counterTier}` | Tier label for the counter tied to the current action **or** the tier just gained on a Counter Tier Reached trigger |
| `{counterTier:CounterName}` | **Current** tier label for a specific named counter (live lookup; may differ from `{counterTier}` on tier triggers when multiple tiers are crossed at once) |
| `{top5Counter:CounterName}` | Top 5 users for a per-user counter, ranked: `1. Name value, 2. Name value, …` (empty when no data; per-user counters only) |
| `{counterTotal:CounterName}` | Aggregate total for a named counter (global value, or sum of every user on a per-user counter) |
| `{balance}` | Viewer's current points balance |
| `{currencyName}` | Display name of the points currency |
| `{price}` | Cost of the shop item being redeemed |
| `{itemName}` | Name of the shop item being redeemed |
| `{command}` | The giveaway / chat-game join command (also point-drop claim, shoutout usage, etc.) |
| `{duration}` | Timed session length, humanized (e.g. `5 minutes`); also Ad Break length for welcome-back |
| `{timeLeft}` | Countdown reminder remaining time for giveaways, chat games, and Ad Break pre-warnings |
| `{time}` | Cooldown reply time remaining, humanized (cooldown templates only — not stream-limit replies) |
| `{goalName}` | Community goal name |
| `{goalCurrent}` | Community goal current progress |
| `{goalLimit}` | Community goal target limit |
| `{goalProgress}` | Progress as `current/limit` (e.g. `15/100`), used by goal check commands |
| `{goalCycles}` / `{goalOverflow}` | Completion count / overflow after a Community Goal Reached fire |
| `{goalCurrent:Name}` / `{goalLimit:Name}` / `{goalCycles:Name}` | Named goal lookups (always offered like named counters) |

**Chat game variables** (resolve/summary messages): `{totalPool}`, `{totalPaidOut}`, `{totalLost}`, `{entryCount}`, `{winnerCount}`, `{winnersList}`, `{losersList}`, `{userStake}`, `{userPayout}`, `{minBet}`, `{maxBet}`. Dice / range outcomes also expose `{roll}` (shared across overlapping bands on one fire) and `{outcome}` (name of the band currently running). **Duel** templates also use `{acceptCommand}`, `{declineCommand}`, `{timeout}`, `{opponent}` / `{target}`, `{winner}`, `{loser}`.

**Community goal check example:** `"!bitsgoal"` → `"{goalName}: {goalProgress}"` → `Subathon Bits: 15/100`

**Example:** `"Congrats {user}! The wheel landed on {winner}! You've won {count} times total ({counterTier})."`

**Leaderboard example:** `"Top 5: {top5Counter:Wins}"`

---

## Wheel Editor

Create and customize wheels from the **Wheel Editor** tab.

### Wheel Settings
- **Wheel Name:** shown in Quick Launch
- **Allow `!join` from Chat:** let viewers add themselves via chat
- **Remove Winners After Spin:** auto-removes the winner slice so it can't win twice
- **Allow Duplicates:** permit the same name on the wheel more than once
- **Equal slice sizes (visual only):** draw every slice the same size; the % column (real odds) stays as set. Use **Reset Chances** when you want equal weights
- **Center circle:** draw a circle in the middle. Browse for an image or GIF, or pick one from the Media Library. The picture fits inside the circle. A GIF plays. Adjust sets zoom, position, and the circle color. With no color chosen, the circle is silver. Slice text stays outside the circle, and the circle spins with the wheel. This does not change who wins. Existing wheels stay unchanged until you turn it on
- **Announce Winner in Chat:** send the winner message to Twitch chat automatically
- **Custom Winner Message:** override the default `The winner is: {winner}!` template

### Managing Entries
- Add entries one at a time with **+ Add Entry**
- Bulk import from text with **Bulk Import** (one entry per line)
- **Reset Chances** sets unlocked entries to equal chance (this changes real odds). Use **Equal slice sizes (visual only)** when you want the wheel to look even without changing those percentages
- Edit text, color, and per-entry actions for each entry
- Duplicate entries to quickly create similar ones

### Color Customization
- Default palette: automatic rainbow distribution across all slices
- Custom palette: click the color squares in the editor to set hex values
- Per-entry color override: set a specific color for individual entries
- Twitch user colors: automatically applied when viewers `!join`

---

## Capture Setup (Window Capture)

ISB Suite draws the overlay in its own transparent windows. Nothing from a layout appears on stream until OBS or Streamlabs captures that window. The steps, Landscape capture, Vertical capture, and Show on monitor are on [Capture windows](https://isbsuite.com/features/overlay-layout/index.html#capture).

---

## Use Cases

| Scenario | How To |
|----------|--------|
| **Viewer Giveaway** | `!startwheelspin`, viewers `!join`, then `!spinwheel` |
| **Game Selection** | Create a preset with game names, Quick Launch, Spin |
| **Channel Points Auto-Spin** | Create automation: reward loads wheel and auto-spins |
| **Walk-on Sounds** | Create automation: first message plays a sound (blank username = every chatter once; or a specific viewer) |
| **Bits Celebration** | Create automation: 100+ bits plays a sound and shows an alert |
| **Custom Chat Command** | Create automation: `!gamepicker` (mods+) loads a wheel and auto-spins |
| **Cascading Wheels** | Entry action: trigger automation loads a second wheel when an entry wins |
| **Stream Deck** | Create automation with a broadcaster-only command, bind it to a Stream Deck button |
| **Points Shop Spin** | Create viewer points redeemable: viewers spend points to spin a wheel |
| **Point Drop Event** | Configure a point drop: image appears on overlay, first chatters to type claim points |
| **Live Alert on Follow** | Create alert rule: Follow shows a fade-in GIF and TTS "Thanks for the follow, {user}!" |
| **Heist Chat Game** | Chat Games preset: viewers `!heist 50` to stake points; resolve pays winners their stake times the multiplier. Optional: share lost stakes with the people who came back, equally or by stake size |
| **Duel Chat Game** | Chat Games preset: `!duel user amount`, opponent `!accept` / `!decline`; 50/50 stake transfer |
| **Solo Gamble** | Chat Games preset: per-viewer win/lose roll with separate Win and Lose action phases |
| **Random Hype Sound** | Automation with Randomized Action and 3 action sets, each playing a different sound |
| **Rotating chat lines** | Randomized Action: **Import** a .txt or CSV of hype lines (file picker, then Import lines dialog); **Edit lines** to attach a sound per line |
| **Live leaderboard in chat** | Custom command or timer automation: `Top 5: {top5Counter:Wins}` on a per-user counter |
| **Subathon Countdown** | Automation with the **Live Timer** action driving a Live Clock on a Timer Widget — not the delay-queue Timer. Optional Live Timer Ended trigger for natural zero |
| **Custom Alert on tier up** | Custom Alert: Counter Tier Reached shows a GIF and TTS when a viewer hits Gold |
| **Custom Alert on counter win** | Custom Alert: Counter Value Changed (Increase) on a Diamonds counter ? `{user} scored! Now at {count}` |
| **Discord milestone ping** | Automation: Counter Tier Reached ? Discord Webhook action posts `{user}` hit `{counterTier}` to your Discord |
| **Command aliases** | Add `!pts` as an alias of `!points`, or `!heistgo` as an alias of your Heist join command |
| **Goal progress check** | On a Community Goal, set Check Command to `!bitsgoal`. Viewers get `15/100` (customize with `{goalProgress}`, `{goalName}`, etc.) |
| **Extension / Blerp bits goal** | Community Goal accumulation **Chat Message**: watch your bits bot login and pattern `used <amount> bits` (or Chat Message Match + Push Community Goal with **Use amount from trigger**) |
| **Dice / Range Outcomes** | Chat Games → Percentile roll (or game type Dice / Range Outcomes): roll 1–100, overlapping bands all run; tokens `{roll}` / `{outcome}` |
| **Styled alert box** | On any alert, open **Appearance**: pick fonts/colors, a motion pack, save a style preset, then **Test Alert** in the preview. **In Capture Window** also plays that test on the Capture Window |

---

## Overlay Layout Editor (Detailed)

Access via the **Overlay Layout** tab in the main navigation.

> Remember: nothing from the Overlay Layout appears on your broadcast until you add a **Window Capture**. See [Capture windows](https://isbsuite.com/features/overlay-layout/index.html#capture).

### Layout Management
- Create multiple named layouts (e.g. "Main Scene", "Wheel Scene", "Just Chatting")
- Landscape and Vertical headings split the list. Drag a row to reorder it within that group. The other rows in the group shift to make room, and the new order is saved.
- Duplicate copies the selected layout and its widgets into a new layout named "Name copy" (its own ids, no layout hotkey, its own image files). Free still caps how many layouts you can add.
- Switch active layout from the list, or assign a global hotkey to each layout
- All widgets in the active layout are rendered on the capture stage

### Widget Controls
- Click to select a widget; resize handles appear on all 8 sides
- Copy and Paste (Ctrl+C / Ctrl+V) place a copy of the selected widget on the layout that is open, including a different overlay
- Drag to reposition
- Set visibility per widget, or assign a hotkey to toggle it on/off during stream
- Preview All mode shows live renders of all widgets simultaneously

### Layout Transitions
- Configure animated transition effects between layout switches

### Timer Widget
A Timer Widget preset can show either:

- **Delay Timer** — linked from the **Timer** action: countdown while deferred actions wait; multiple rules sharing a preset queue so only one delay runs at a time. Use **None (background only)** for a delay with no on-screen widget.
- **Live Clock (Subathon)** — driven by the **Live Timer** action: countdown or count up, with Overlay Layout Start / Set / Pause / Resume / End, optional max, and “accept adds while paused.” A countdown fires **Live Timer Ended** at zero. A count-up clock fires it when elapsed reaches Max, and otherwise runs until End. Manual End / `!endtimer` abort does not.

**Setup (delay):** Overlay Layout → add Timer Widget / preset → enable **Timer** on a rule and **Link Rule…** (or pick the preset on the Timer action).

**Setup (Subathon):** Enable **Live Timer** on an automation and pick the Timer Widget preset (on the rule or via Overlay Layout **Link Rule…**). Choose Countdown or Count up on that preset. Place that Timer Widget on a layout — the clock shows while it is Running or Paused. A running clock keeps its direction until End.

**Appearance:** with a Timer widget selected in Overlay Layout, click **Edit appearance**. Counting, paused, and ended text each have their own look (paused and ended can keep the counting look). Optional labels sit under the time. A custom ended look keeps the widget on screen when the Live Clock ends and nothing is queued. With that look off, it hides, and the ended label is unavailable. **Show The Time** can leave only the label, only the clock, or both. **Clear** or `!cleartimer` dismisses that look. The panel stays transparent with no outline until you turn those on. Text size still follows the widget height. Every placement of that preset shares the look.

**Chat (mods):** `!endtimer`, `!cleartimer`, `!pausetimer`, `!resumetimer`, `!addtime`, `!removetime`, and `!settime` take the Timer Widget name (Live Clock commands also take a duration where noted, one amount or pieces that add, such as `3m 12s`). Customize names/permission/Response under Chat Bot → Live Timer Commands (`!endtimer` stays under Built-in Commands). For delay Timers, `!endtimer` skips deferred actions (does not run them early); queued delay items for that preset stay queued.

---

## Character Studio

*Coming soon.*

---

## Viewer Points (Detailed)

Access via the **Viewer Points** tab.

### Creating a Currency
1. Give it an internal name and display name
2. Choose or create a per-user counter to back the balances
3. Set the balance command (e.g. `!points`) and response template
4. *(Optional)* Add **Earn Rules** to award points automatically (see below)
5. Add shop items viewers can spend points on

### Earn Rules
On each currency's editor, open **Earn Rules** and click **+ Add Earn Rule**. Points always go to the viewer who earned them, not to everyone in chat.

**Watching (live presence)** awards points on a timer while a viewer is in chat during a live stream:
1. Set **Rule Name** and choose trigger **Watching (live presence)**
2. **Award every:** interval (seconds, minutes, or hours)
3. **Points they earn:** how many points per interval
4. Optional extras for current **Tier 1**, **Tier 2**, and **Tier 3** subscribers live under **Advanced Settings** (added on top of the base). Prime counts as Tier 1. Set the base to 0 if only subscribers should earn. The same extras can be set on Subscription and Resubscription event rules.
5. Save the currency

**Prerequisite:** enable **Stats > Watch Time** and ensure Twitch is connected with the `moderator:read:chatters` scope (reconnect on **Integrations** if watch-time accrual is paused). Watching earn rules use the same once-per-minute live poll as watch time. If Watch Time is off, the app prompts you to enable it before adding or saving an **enabled** Watching rule. Other earn triggers do not need Watch Time.

**Event triggers** (same family Automations already see, when the event carries a Twitch user id):
- **Chat Message** - after N chat messages (commands like `!points` do not count)
- **Follow**, **Subscription**
- **Resubscription** - optional cumulative months with At least, Exactly, or Every X (67 waits until 70 for every 10). Blank pays every resub. Awarded once per resub, not per month. Tier extras pay only when the months match
- **Subscription Gifter** - once per gifted sub (a bomb of 5 awards 5 times). Optional gift count with At least or Exactly
- **Subscription Gift Receiver**
- **Raid** / **Bits** - optional count or amount with At least or Exactly. Bits earn includes Power-Up spends
- **Channel Point Redemption** - optional reward name; leave blank for every reward
- **Member Milestone** - optional months with At least, Exactly, or Every X (67 waits until 70 for every 10). Blank pays every milestone. Awarded once, not per month. Bits, Super Chat, and Super Sticker stay At least or Exactly

Tiltify donations are not an earn trigger: they do not identify a Twitch viewer.

### Point Drops (Detailed)
Configure drops under the **Point Drops** sub-tab:
- **Drop interval:** how often the drop can spawn
- **Spawn chance:** percentage probability at each interval check
- **Display duration:** how long the drop image stays visible
- **Claim command:** the chat command viewers type to claim
- **Claim slots:** min/max how many claims can succeed before the drop ends
- **Points Per Claim:** viewer points awarded per successful claim (default 1)
- **Drop image/GIF:** shown in the Point Drop widget on your overlay
- Optional claim sound with volume control
- Spawn/claim/expired chat templates can use `{amount}` for Points Per Claim
- **Spawn actions:** under Show Advanced. They run when the drop is chosen and before anyone can claim it. Play Image Flight waits until that flight's pictures finish, then the drop image, sound, claim command, and timer start. A flight that cannot play does not hold the drop. Stream Manager shows Spawning while those actions run.

---

## Tips & Tricks

### Hands-Free Streaming
- Set up chat commands for everything
- Let mods control the wheel via chat
- Use channel points for viewer-driven spins
- Use point shop redeemables for viewer-controlled sounds and wheels

### Cascading Wheels
1. Create multiple wheel presets (e.g. "Category Picker" and "Game Picker")
2. On an entry in "Category Picker", add the action "Trigger Automation"
3. The automation loads the "Game Picker" wheel
4. Result: winning "Survival Games" automatically loads a wheel full of survival games

### Walk-on Sounds
1. Create automation: **First Message Per Stream**. Leave the username blank to greet every chatter once, or enter a username for a special walk-on
2. A blank (everyone) walk-on and a named walk-on can both fire for the same person
3. Enable "Only When Live" to skip during setup/starting-soon
4. Attach a sound file with volume adjusted to taste

### Stream Deck Integration
1. Create a custom command automation (e.g. `!quickspin`) set to Broadcaster Only
2. In Stream Deck, use the "Twitch Chat" action and send `!quickspin`
3. One button loads and spins any preset instantly

### Tracking Statistics
- Use global counters for stream-wide stats (deaths, total spins)
- Use per-user counters to track viewer participation
- Enable **Counter Tiers** on the Stats page to label milestones (Bronze/Silver/Gold, rank names, etc.)
- Display live counter values in chat with `{count}` (after an increment or on a tier trigger) or `{counter:CounterName}` (any time)
- Show the tier a viewer **just reached** with `{counterTier}` on a **Counter Tier Reached** automation; use `{counterTier:CounterName}` for their **current** tier on that counter
- Announce a per-user counter leaderboard with `{top5Counter:CounterName}` (top 5 viewers by value)
- CSV import accepts **comma- or semicolon-separated** files (delimiter auto-detected; useful for Excel EU exports). The downloadable template stays comma-separated

### Tier milestone automations
1. Enable tiers on a counter on the **Stats** page (threshold + label ladder)
2. Create an automation with trigger **Counter Tier Reached** and select that counter
3. Use `{user}` and `{counterTier}` in chat or alert text ? `{counterTier}` is the label for **this** tier crossing (not the final tier if several were crossed at once)

### Multi-Trigger Automations
A single automation can respond to multiple triggers. For example, play the same hype sound on any of: a Tier 2 sub, a 100-bit cheer, or a 5-viewer raid. Add as many triggers as you need on one rule instead of maintaining separate rules.

### Chained Automations
1. Create automation A (e.g. a chat command) that runs sound/chat actions, then **Run Automation** targeting automation B
2. Automation B can itself run another automation ? every hop still has `{user}` and the rest of the original chatter's variables
3. Use this for multi-step flows (announce ? timer ? wheel) without re-entering the same user context
4. Loops are detected automatically; keep intentional chains under the 20-hop limit

### Discord from Automations
1. Add named webhooks under **Integrations ? Discord Webhooks** and Test each one
2. On an automation, enable the **Discord Webhook** action and select one or more webhooks
3. Reuse your Send Chat Message text, write a Discord-only message, or both

---

## Updates

ISB Suite automatically checks for updates on launch and will notify you when a new version is available. Updates are downloaded and installed with a single click.

---

## Support & Feedback

ISB Suite is an ongoing project and your input shapes where it goes next. Bug reports, feature requests, and ideas are all fully welcomed.

- **Report a bug or request a feature:** [Open an issue](https://github.com/Thadestroy/ISBSuiteReleases/issues)
- **Upgrade to Pro:** [Purchase a license key](https://payhip.com/b/dXKjz)

---

## FAQ

### Cursor disappears in a fullscreen game (especially Minecraft)?

**Symptom:** You're playing in **fullscreen** with OBS running. Your mouse cursor **vanishes on your physical monitor**, but it may still appear in the OBS preview or on stream. This often shows up when you have **Game Capture** for the game and a **Window Capture** (Windows 10 / WGC) source for **ISB Suite ? Capture** stacked on top.

**This is not an ISB Suite bug.** It is a known interaction between **Windows Graphics Capture (WGC)** and certain **fullscreen** games. WGC forces a software cursor; in **exclusive fullscreen**, the game takes over the display and Windows often **cannot draw that cursor on your monitor**. Windowed and borderless modes usually work fine because the desktop compositor (DWM) is still in charge.

**Minecraft Java Edition** is the most commonly reported example (OpenGL + exclusive fullscreen). Many streamers see the cursor return when switching Minecraft to the **Vulkan** renderer (Options ? Video), while keeping **Fullscreen** on. Recent Java versions also have a separate **Exclusive Fullscreen** toggle ? turning that **off** (and restarting the game) often helps even on OpenGL.

**Other games can hit the same issue** depending on their **rendering engine** and **fullscreen mode**, not just Minecraft. OpenGL games in true exclusive fullscreen are the most affected; DirectX and Vulkan titles vary. Games launched with **"Disable fullscreen optimizations"** checked in Windows compatibility settings are more likely to break.

**Things to try (keep ISB on WGC for alpha):**

1. **Minecraft:** switch to the **Vulkan** renderer, or turn **Exclusive Fullscreen** off if available.
2. **Any game:** ensure **"Disable fullscreen optimizations"** is **unchecked** on the game?s `.exe` (Properties ? Compatibility).

If the cursor works in windowed mode but not fullscreen, the cause is almost certainly the game?s fullscreen path plus WGC, not the Capture Window itself.

---

## Troubleshooting

### "Twitch Not Connected"
1. Go to the **Integrations** tab
2. Click **Connect Twitch** and follow the device-code login
3. Grant all requested permissions for chat and EventSub

### Chat Commands Not Working
- Verify the Twitch connection is active on the Integrations page
- Commands are case-insensitive but must match exactly (e.g. `!spinwheel` not `!spin wheel`)
- Check the user has the required permission level for custom commands

### Channel Points Not Triggering
- Verify the EventSub connection is shown as connected on the Integrations page
- The reward title in the automation must match your Twitch reward title exactly
- Redeem the reward once while connected; it will auto-populate the reward ID for reliable future matching

### Audio Not Playing
- Sounds you pick are copied into app data when you save — moving or deleting the original file should not break playback. If an older setup still points at a missing file, re-pick the sound once so it can be re-imported
- Check the volume isn't set to 0
- Supported formats: `.mp3`, `.wav`, `.mp4`, `.m4a`, `.wma`
- Check the Sound Queue isn't paused

### Overlay / Widgets Not Showing on Stream
- Add a **Window Capture** of the capture window. See [Capture windows](https://isbsuite.com/features/overlay-layout/index.html#capture)
- Confirm the correct widget is placed on the active layout in Overlay Layout
- Check the widget's visibility is enabled and it isn't cropped out of your capture

### Tiltify Not Triggering *(optional integration)*
- Verify the Tiltify integration shows as connected on the Integrations page
- If the session token expired, the app will show a reconnect window; re-authenticate
- Donation polling runs on a short interval, so there may be a brief delay

### Discord Webhook Not Sending *(optional integration)*
- Verify your named webhook(s) are saved under **Integrations ? Discord Webhooks**
- Use **Test** on Integrations to confirm the webhook works before relying on automations
- Check that the automation includes the **Discord Webhook** action and that the intended webhook(s) are selected
- Webhook URLs must start with `https://discord.com/api/webhooks/` (legacy `discordapp.com` URLs also work)

### Alerts Not Showing
- Make sure an **Alert Box** widget is placed on the active layout in Overlay Layout
- Verify the alert rule is enabled in the **Alerts** tab (built-in type sections or **Custom Alerts**)
- Check that the trigger threshold (e.g. minimum bits) is being met
- If several alerts match the same event, only the most specific one fires

### Point Drops Not Spawning
- Check that the Point Drop widget is placed on the active layout in Overlay Layout
- Verify the stream is detected as live (or disable "only when live" for testing)
- The spawn interval check runs on a timer, so wait for the configured interval to elapse