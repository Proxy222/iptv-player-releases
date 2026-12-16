<p align="center"><img src="logo.png" alt="IPTV Player logo" width="112"></p>

<h1 align="center">IPTV Player</h1>

<p align="center">
A free IPTV player for Windows with a TV-guide layout inspired by TiviMate.<br>
Live TV with a full programme guide, movies and series, and clear explanations when a stream won't play.
</p>

<p align="center">
<a href="https://github.com/Proxy222/iptv-player-releases/releases/latest/download/IptvPlayerApp-win-Setup.exe"><b>Download the latest version for Windows</b></a>
&nbsp;·&nbsp;
<a href="https://github.com/Proxy222/iptv-player-releases/releases">Release notes</a>
&nbsp;·&nbsp;
Windows 10 / 11 (64-bit)
</p>

> [!IMPORTANT]
> **IPTV Player does not provide any channels, streams, playlists or subscriptions.** It is only a player. To watch anything you must add your own playlist from an IPTV provider you subscribe to, or from a free and legal source. See the [Disclaimer](#disclaimer) below.

![TV guide with live preview](screenshots/tv-guide.jpg)

## Contents

- [What is IPTV Player?](#what-is-iptv-player)
- [Features](#features)
- [System requirements](#system-requirements)
- [Installation](#installation)
- [Adding your playlist](#adding-your-playlist)
- [Updates](#updates)
- [Uninstalling](#uninstalling)
- [Your data and privacy](#your-data-and-privacy)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Troubleshooting](#troubleshooting)
- [Disclaimer](#disclaimer)

---

## What is IPTV Player?

IPTV Player is a desktop application for watching **your own IPTV service** on a Windows PC. You add the playlist your provider gave you, and the app presents it the way a set-top box would: a channel guide showing what's on now and next, a live preview, full-screen viewing with an on-screen display, and separate libraries for movies and series.

It supports the common IPTV formats, **Xtream Codes**, **M3U / M3U8** and **HDHomeRun**, so it works with most providers as well as self-hosted tools such as Dispatcharr and Threadfin.

It is built for reliability: live TV uses only **one connection at a time**, so it suits single-connection subscriptions, and **Multistream** opens more only where your playlist allows it. It reconnects dropped streams by itself, and when something does go wrong it tells you **why** in plain language instead of showing a black screen.

---

## Features

### Live TV
- **TV-guide layout**: programme details on the left, a live preview on the right, and the channel guide (EPG) below with a time ruler and a "now" line.
- **Channel groups** taken from your playlist, plus **Favourites** and **All channels**. Drag a group to reorder it, or right-click it to move or hide it.
- **One search box** finds channels, programmes in the TV guide (what's on now first, then later) and groups as you type.
- **Favourites** in one click: every channel has a star in the guide and in search results.
- **TV guide (EPG)** loaded automatically from your playlist or provider, cached on your PC, and able to handle very large guides. Scroll earlier or later in time.
- **Resizable preview**: drag the edge of the preview to make it bigger or smaller.
- **Mini-player**: live TV keeps playing in a small window while you browse movies, series or settings. Drag it anywhere, resize it from any edge or corner, and click it to return to the TV page. Prefer no picture? Choose **audio only**, **lower the volume** or **mute** instead in Settings.
- **Theater mode** (**T**): live TV fills the app's window without the guide and menus, keeping the window's size and place. **F** goes full screen from there.
- **Full-screen mode** with an on-screen display: channel logo, current programme with a progress bar, what's on next, a clock and a volume bar.
- **Fast channel changing**: channel up/down with the arrow keys, a channel list in full screen (**Enter**), or type a channel number to jump straight to it.
- Opens on the **last channel you watched** (optional).

![Full-screen live TV](screenshots/fullscreen-live.jpg)

### Multistream (several channels at once)
- The **Multi** tab plays live channels side by side in **tiles**: pick a playlist, find a channel, click it to watch it in the selected tile or press **+** to add a new tile.
- **Each tile can use any of your playlists.** Set how many streams each playlist may use at once (most IPTV lines allow 1), so two accounts give you two tiles. When a line is full, the app tells you instead of failing.
- **One big main tile** with the others beside it (drag the gap to resize; a tile's pin button makes it the main one), or an **equal grid**.
- **Sound follows the tile you click**; every tile has its own volume and mute, or turn that off to hear several at once.
- On other pages the main tile becomes the **mini-player** and the sound keeps playing.
- **Fullscreen tiles:** **F** or the **Fullscreen** button shows only the tiles over the whole screen. **Double-click a tile** (or its ⤢ button) to watch just that one fullscreen; the others keep playing quietly in the background. **Esc** steps back: one tile → all tiles → normal.
- Opening **Multi** while you watch live TV moves that channel into the first tile. Pressing **TV** while tiles play goes back to the normal TV page with the tile you're listening to; the other tiles close. Starting a channel or a movie while tiles play asks first.

![Multistream: a main tile and three others](screenshots/multistream.jpg)

![Multistream: grid](screenshots/multistream-grid.jpg)

![Multistream: tiles only, fullscreen](screenshots/multistream-fullscreen.jpg)

### Movies & Series
- Poster library with **categories, search and sorting** (recently added, A–Z, top rated).
- **Details pages** with backdrop, rating, year, genre, plot, director and cast.
- **Series** with season tabs and an episode list.
- **Resume where you left off**, a **Continue watching** list, and **automatic playback of the next episode**.
- Player controls: seek bar, skip back 10 s / forward 30 s, **audio track and subtitle selection**, and volume.

![Movie player](screenshots/player-vod.jpg)

![Series details](screenshots/show-details.jpg)

### Playlists
- Save **as many playlists as you like** and switch between them.
- Supports **Xtream Codes** (server, username, password), **M3U / M3U8** links, local **M3U files**, and **HDHomeRun** tuners and emulators.
- **Test connection** before saving. For Xtream Codes accounts it shows the account status, expiry date and connections in use, and warns you before a subscription expires.
- Optional custom **TV guide URL** and **User-Agent** per playlist.

### Reliable playback
- **One connection at a time.** The player never opens a second stream in the background, even when you flick quickly through channels, so you aren't locked out of your own single-connection subscription.
- **Automatic reconnection.** If your internet or the provider drops a live stream, the app shows "Reconnecting…" and picks the channel back up by itself.
- **Frozen-stream detection.** A picture that stops updating is noticed and recovered, rather than left frozen.

### Clear error messages
When a stream can't be played, the app works out the cause and suggests what to do:

![Stream error example](screenshots/stream-error.jpg)

| Category | Examples |
|---|---|
| **Network** | No internet, server not found, connection refused, timed out, secure connection failed |
| **Account** | Wrong login, access denied or subscription expired, too many connections |
| **Stream** | Channel or video not found, stream stopped, no video received |
| **Server** | Provider server error, a web page returned instead of video, too many requests |
| **Player** | Format or codec not supported |

Every error includes a code, a **Retry** button, **Next channel** for live TV, and **Technical details**. Your login details are hidden in the technical details, so they are safe to share when asking for help.

### Settings
Buffer size, stream timeout, automatic reconnection, hardware decoding, start with the last channel, what live TV does on other pages (mini-player, audio only, lower volume or mute), automatic next episode, **customisable keyboard controls**, and tools to reload or clear the TV guide. Each playlist also has its own **streams at once** limit for Multistream.

---

## System requirements

| | |
|---|---|
| **Operating system** | Windows 10 or Windows 11, 64-bit |
| **Additional software** | None. Everything the app needs is included |
| **Administrator rights** | Not required |
| **Internet** | Required to reach your IPTV provider |
| **Playlist** | Your own Xtream Codes login, M3U / M3U8 link or file, or an HDHomeRun device |

---

## Installation

1. **Download the installer:** [IptvPlayerApp-win-Setup.exe](https://github.com/Proxy222/iptv-player-releases/releases/latest/download/IptvPlayerApp-win-Setup.exe)
   (or open the [latest release](https://github.com/Proxy222/iptv-player-releases/releases/latest) and download it from the **Assets** list).
2. **Run the installer.** IPTV Player installs in a few seconds, creates Start menu and desktop shortcuts, and opens automatically. It installs for your Windows user only, so no administrator password is needed.
3. **If Windows shows "Windows protected your PC"**, click **More info**, then **Run anyway**. This message appears because the app is not code-signed with a paid certificate; it does not mean anything is wrong with the file.
4. The app opens on the **Playlists** page so you can add your playlist (see below).

---

## Adding your playlist

On the **Playlists** page, click **Add playlist** and choose the type your provider gave you:

| Type | What to enter |
|---|---|
| **Xtream Codes** | The server address (for example `http://example.com:8080`), your username and password. You can also paste the full link your provider sent you (`…/get.php?username=…&password=…`) into the server box. |
| **M3U URL** | Your playlist link. |
| **M3U file** | Browse to a `.m3u` or `.m3u8` file on your PC. |
| **HDHomeRun** | The device address (for example `http://192.168.1.50`) entered as an M3U URL. Also works with emulators such as Dispatcharr and Threadfin. |

Then click **Test connection**, then **Save & load**. Go to the **TV** page, pick a group and click a channel to start watching.

**Just want to try the app?** Add this free, legal M3U link from the [iptv-org](https://github.com/iptv-org/iptv) project:
`https://iptv-org.github.io/iptv/index.m3u`

---

## Updates

IPTV Player keeps itself up to date:

- When a new version is available, an **Update available** notice appears in the top-right corner when the app starts, and a dot appears on **Settings**.
- Click **Update**. Only the changed files are downloaded, and the app restarts on the new version within a few seconds.
- You can check for updates at any time in **Settings → Updates**, where the release notes are shown too.
- Your playlists, favourites, watch progress and settings are always kept.

---

## Uninstalling

1. Open **Windows Settings → Apps → Installed apps** (on Windows 10: **Settings → Apps → Apps & features**).
2. Find **IPTV Player**, click **⋯** (or select it) and choose **Uninstall**.

This removes the app and its shortcuts. Your playlists and settings are deliberately **kept** in case you reinstall. To remove them as well, delete these two folders after uninstalling:

| Folder | Contains |
|---|---|
| `%AppData%\IptvPlayer` | Playlists, favourites, watch progress and settings |
| `%LocalAppData%\IptvPlayer` | TV guide and image cache, logs |

(Paste the folder name into the File Explorer address bar to open it.)

---

## Your data and privacy

- **Everything stays on your PC.** Playlists, favourites, watch progress and settings are stored only in your Windows user profile (`%AppData%\IptvPlayer`).
- **Passwords are encrypted** for your Windows account, so they can only be read by you on that PC.
- **Automatic backups** of your settings (once a day and at every update). If the app ever starts without your playlists while a backup has them, it offers to put them back.
- The app connects only to **your own provider** (and to this repository to check for updates). It has no accounts, no tracking and no advertising.
- Logs never contain your login details or playlist links.

---

## Keyboard shortcuts

These are the defaults. Any of them can be changed in **Settings → Player controls**.

| Key | Action |
|---|---|
| **F** / **F11** · double-click the video | Full screen on / off |
| **T** | Theater mode on / off (live TV) |
| **Esc** / **Backspace** | Back: leave full screen, close the channel list or a details page |
| **Space** / media Play-Pause | Play / pause |
| **M** / Mute key | Mute (in Multistream: the selected tile) |
| **+** / **−** · mouse wheel | Volume up / down (in Multistream: the selected tile) |
| **↑ / ↓** or **Page Up / Page Down** | Previous / next channel (full screen, or the selected Multistream tile) |
| **Delete** | Close the selected Multistream tile |
| **F** / **F11** · **Esc** (Multistream) | Tiles only, full screen · one step back |
| Double-click a tile (Multistream) | That tile alone, full screen (again, or Esc, to go back) |
| **Enter** | Channel list (live TV) / play–pause (movies) |
| **← / →** | Back 10 s / forward 30 s (movies and episodes) |
| **S** | Add or remove the playing channel from Favourites |
| **I** | Show the information bar |
| **0–9** | Jump to a channel number |

---

## Troubleshooting

<details>
<summary><b>"Windows protected your PC" when installing</b></summary>

Click **More info**, then **Run anyway**. The app is not signed with a paid code-signing certificate, which is why Windows shows this warning.
</details>

<details>
<summary><b>A channel won't play</b></summary>

Read the error card: it says what went wrong and what to try. Click **Next channel** to check whether only that channel is affected. If every channel fails, check your internet connection and your subscription with your provider.
</details>

<details>
<summary><b>"Too many connections"</b></summary>

Your subscription is already in use on another device or app. Stop playback there, wait about 30 seconds, then click **Retry**.
</details>

<details>
<summary><b>The TV guide is empty for some channels</b></summary>

The guide comes from your provider, and not every provider has listings for every channel. Try reloading the guide from **Settings**, or add a custom TV guide URL to the playlist if your provider gives you one.
</details>

<details>
<summary><b>Asking for help</b></summary>

Open **Technical details** on the error card and click **Copy**. Your login details are hidden, so the text is safe to share.
</details>

---

## Disclaimer

**IPTV Player is a media player only.** It does not provide, host, sell, link to or distribute any channels, streams, playlists, subscriptions or other content, and none are included with the app.

- All content you watch comes from **playlists that you add yourself**. You are solely responsible for the sources you use and for making sure you have the legal right to access and watch that content in your country.
- The developer has no connection with any IPTV provider and does not endorse any provider or service.
- The developer is not responsible for any content accessed through the app, or for how the app is used.
- The software is provided **"as is"**, without warranty of any kind.

---

<sub>This repository contains only the installer and update packages for IPTV Player. Release notes for every version are on the <a href="https://github.com/Proxy222/iptv-player-releases/releases">Releases</a> page.</sub>
