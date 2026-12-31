<p align="center"><img src="logo.png" alt="Proxy TV logo" width="112"></p>

<h1 align="center">Proxy TV</h1>

<p align="center">
<b>Your IPTV, on your PC, with a proper TV guide.</b><br>
Live TV, movies and series from your own playlist, in one fast, easy-to-use app. Free, with no ads and no tracking.
</p>

<p align="center"><a href="https://github.com/Proxy222/iptv-player-releases/releases/latest/download/IptvPlayerApp-win-Setup.exe"><img src="download.svg" alt="Download for Windows" height="52"></a></p>

<p align="center">Windows 10 / 11 (64-bit) &nbsp;·&nbsp; Free &nbsp;·&nbsp; Always the latest version</p>

<p align="center">
<a href="#installation">How to install</a> &nbsp;·&nbsp;
<a href="https://github.com/Proxy222/iptv-player-releases/releases">What's new</a> &nbsp;·&nbsp;
<a href="#troubleshooting">Help</a> &nbsp;·&nbsp;
<a href="https://github.com/Proxy222/iptv-player-android-releases">Android TV version (early test)</a>
</p>

![Home, with what you were watching](screenshots/home.jpg)

> [!NOTE]
> **Proxy TV used to be called IPTV Player.** It is the same app: updating keeps your playlists, favourites and settings.

> [!TIP]
> **New in 1.5.0:** a Sports page with live scores, a calendar and the channel for each game, and pausing live TV for up to 30 minutes. The [release notes](https://github.com/Proxy222/iptv-player-releases/releases/latest) have the whole list.

> [!IMPORTANT]
> **The app comes without any channels.** It is only a player: you add your own playlist from an IPTV provider you subscribe to, or from a free and legal source. See the [Disclaimer](#disclaimer).

## At a glance

| | |
|---|---|
| 🏠 **Home** | Carry on with what you were watching, and open your favourite channels, movies and shows with one click. |
| 📺 **Live TV with a full guide** | See what's on now and next, search every channel and programme, and keep your favourites one click away. |
| 🏒 **Sports** | Live scores, results and a calendar for the teams you follow, and which of your channels has each game. |
| ⏸️ **Pause live TV** | Pause a channel for up to 30 minutes and go on where you were. |
| 🔲 **Multistream** | Watch several channels at once, side by side, even from different playlists. |
| 🎬 **Movies and series** | Posters, details, the cast with a page for every actor, resume where you left off, and automatic next episode. |
| 🔁 **Keeps playing** | Channels, movies and episodes reconnect by themselves after a dropout, and live TV waits out a lost network. |
| ⚡ **Light and quick** | A quick guide, low memory use, and no long freezes on PCs without a graphics card. |
| 💬 **Plain-language errors** | When something won't play, the app says why and what to try. |
| 🎨 **Nine colour themes** | Dark, black, light, neon, sporty and gradients, plus any highlight colour you like. |
| 🔒 **Private** | Everything stays on your PC and passwords are encrypted. |
| ⬆️ **Updates itself** | One click when a new version is out. Your playlists and favourites are kept. |

**Works with** Xtream Codes logins, M3U / M3U8 links and files, Stalker portals (new), and HDHomeRun tuners, as well as self-hosted tools such as Dispatcharr and Threadfin.

**On this page:** [Install](#installation) · [Add your playlist](#adding-your-playlist) · [Everything it can do](#everything-it-can-do) · [Keyboard shortcuts](#keyboard-shortcuts) · [Updates](#updates) · [Privacy](#your-data-and-privacy) · [Troubleshooting](#troubleshooting) · [What's planned](#whats-planned)

---

## Installation

1. **Download the installer:** [IptvPlayerApp-win-Setup.exe](https://github.com/Proxy222/iptv-player-releases/releases/latest/download/IptvPlayerApp-win-Setup.exe)
   (or open the [latest release](https://github.com/Proxy222/iptv-player-releases/releases/latest) and download it from the **Assets** list).
2. **Run the installer.** Proxy TV installs in a few seconds, creates Start menu and desktop shortcuts, and opens automatically. It installs for your Windows user only, so no administrator password is needed.
3. **If Windows shows "Windows protected your PC"**, click **More info**, then **Run anyway**. This message appears because the app is not code-signed with a paid certificate; it does not mean anything is wrong with the file.
4. The app opens on the **Playlists** page so you can add your playlist (see below).

**You need:** Windows 10 or 11 (64-bit), an internet connection and your own playlist. Nothing else has to be installed.

---

## Adding your playlist

On the **Playlists** page, click **Add playlist** and choose the type your provider gave you:

| Type | What to enter |
|---|---|
| **Xtream Codes** | The server address (for example `http://example.com:8080`), your username and password. You can also paste the full link your provider sent you (`…/get.php?username=…&password=…`) into the server box. |
| **M3U URL** | Your playlist link. |
| **M3U file** | Browse to a `.m3u` or `.m3u8` file on your PC. |
| **HDHomeRun** | The device address (for example `http://192.168.1.50`) entered as an M3U URL. Also works with emulators such as Dispatcharr and Threadfin. |
| **Stalker portal** (new) | The portal address (often ending in `/c/`) and the MAC address that your provider registered for you. We could only try this on a made-up portal, so please say how it goes with yours. |

Then click **Test connection**, then **Save & load**. Go to the **Live TV** page, pick a group and click a channel to start watching.

**Just want to try the app?** Add this free, legal M3U link from the [iptv-org](https://github.com/iptv-org/iptv) project:
`https://iptv-org.github.io/iptv/index.m3u`

---

## Everything it can do

### 🏠 Home

- **Continue watching** shows movies and episodes you left halfway. After an episode, its show stays there with the next one ready.
- **Your channels**, **favourite movies and shows**, and **what is new**.
- The app opens here, or on Live TV if you choose that in Settings.

### 📺 Live TV

![Live TV: the channel list over the picture](screenshots/live.jpg)

![The guide, with the live picture beside it](screenshots/guide.jpg)

![Full-screen live TV](screenshots/fullscreen-live.jpg)

![Live TV paused, 12 minutes behind, with the button to go live](screenshots/paused.jpg)

- **The picture fills the window**, with the channel list, the groups and the programme over it. Type to find a channel.
- **TV guide** on a page of its own, with a time ruler and a "now" line, programme details, and a live preview you can resize. It loads by itself from your playlist or provider, copes with very large guides, and refreshes every few hours while the app is open.
- **Search** channels, programmes (what's on now first) and groups from one box.
- **Favourites**: a star beside every channel.
- **Channel groups** you can reorder by dragging, or hide.
- **Full screen** with channel name, current programme, what's on next, clock and volume.
- **Fast channel changing**: arrow keys, a channel list over the picture (**Enter**), or type the channel number.
- **Theater mode** (**T**): the picture fills the app's window without going full screen.
- **Pause live TV** for up to 30 minutes and go on where you were, or click **Go live**. The pause is saved on your disk (about 2 GB for 30 minutes of HD) and removed afterwards. Channels that come as HLS (`.m3u8`) can only be paused briefly.
- **Mini-player**: live TV keeps playing in a small window while you browse. Move and resize it, or choose audio only, lower volume or mute instead.
- Starts the **last channel you watched** (optional).

### 🏒 Sports

![Sports: the games with their scores, and the channel they are on](screenshots/sports.jpg)

![The page of a game: the score, and which of your channels has it](screenshots/sports-game.jpg)

- **The games of the leagues and teams you follow**, with live scores, results and what is coming up: hockey, football, basketball, baseball, soccer, racing, fighting, tennis, golf and more.
- **Where to watch**: each game says which of your channels has it, the best picture first. One click opens it.
- **A calendar** shows who your teams play each day of the month.
- **Hide scores**, for games you still want to watch.
- Scores come from ESPN's public scoreboards. They are not an official service, so they can change or stop.

### 🔲 Multistream

![Multistream: a main tile and three others](screenshots/multistream.jpg)

- Play channels side by side in **tiles**, each from **any of your playlists**.
- **One big tile with the others beside it** (drag the gap to resize), or an **equal grid**.
- **Sound follows the tile you click.** Every tile has its own volume and mute, or hear several at once.
- **Full screen** for all tiles (**F**) or just one (double-click it). **Esc** goes back a step.
- **Respects your subscription**: set how many streams each playlist allows. When a playlist is full, the app tells you instead of failing.
- On other pages the main tile becomes the mini-player. Pressing **Live TV** goes back to one channel, the one you're listening to.

<table>
<tr>
<td width="50%"><img src="screenshots/multistream-grid.jpg" alt="Multistream as a grid"><br><sub>Equal grid</sub></td>
<td width="50%"><img src="screenshots/multistream-fullscreen.jpg" alt="Multistream full screen"><br><sub>Only the tiles, full screen</sub></td>
</tr>
</table>

### 🎬 Movies and series

![Movies](screenshots/movies.jpg)

![A movie with its cast](screenshots/cast.jpg)

![The page of an actor, with made-up people](screenshots/actor.jpg)

![Movie player](screenshots/player-vod.jpg)

- Poster library with **categories, search and sorting** (recently added, A–Z, top rated).
- **Details pages** with rating, year, genre, plot, director and cast, when your provider supplies them, and **more like this**.
- **Cast photos and actor pages**: click someone to read about them, and to see what else your playlist has with them. This needs a free key of your own from The Movie Database; **Settings → Movies & shows** says where to get it.
- **Series** by season, with **automatic next episode**.
- **Resume where you left off** and a **Continue watching** list. A show offers the next episode when you finished one.
- **Audio track and subtitle selection**, a seek bar, and skip back 10 s / forward 30 s.

### 📋 Playlists

- **Many kinds:** Xtream Codes, M3U links and files (also packed ones, with several guides, or with a user agent or referrer for each channel), HDHomeRun and Stalker portals.
- Save **as many playlists as you like** and switch between them.
- **Test the connection** before saving. For Xtream Codes accounts you also see the status, expiry date and connections in use, with a warning before the subscription runs out.
- Optional **TV guide link** and **User-Agent** for each playlist.

### 🔁 Reliable playback

- **One connection at a time** for live TV and movies, even when you flick quickly through channels, so single-connection subscriptions work. Multistream opens more only where your playlist allows it.
- **Automatic reconnection** when a channel drops, and **frozen pictures** are noticed and recovered.
- **Movies and episodes too**: after a dropout they carry on from where you were.
- **Network gone?** If your PC loses its network, the channel waits and carries on by itself when it's back.

### 💬 Clear error messages

![Stream error example](screenshots/stream-error.jpg)

<details>
<summary><b>What the app can tell you</b></summary>

| Category | Examples |
|---|---|
| **Network** | No internet, server not found, connection refused, timed out, secure connection failed |
| **Account** | Wrong login, access denied or subscription expired, too many connections |
| **Stream** | Channel or video not found, stream stopped, no video received |
| **Server** | Provider server error, a web page returned instead of video, too many requests |
| **Player** | Format or codec not supported |

Every error has a code, a **Retry** button, **Next channel** for live TV, and **Technical details**. Your login is hidden in the details, so they are safe to share when asking for help.
</details>

### 🎨 Themes

![The nine themes](screenshots/themes.jpg)

- **Nine themes:** Midnight (the look it always had), True black, Grape, Neon, Stadium, Daylight, and three with gradients: Nebula, Sunset and Aurora.
- **Highlight colour:** keep the theme's own, or choose any colour.
- Changes at once, in **Settings → Appearance**.

### ⚙️ Settings

Change any keyboard shortcut, buffer size, connection timeout, automatic reconnection, hardware decoding, what live TV does on other pages, automatic next episode, and reload or clear the TV guide. Your settings are **backed up automatically**.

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

## Updates

Proxy TV keeps itself up to date:

- When a new version is available, an **Update available** notice appears in the top-right corner when the app starts, and a dot appears on **Settings**.
- Click **Update**. Only the changed files are downloaded, and the app restarts on the new version within a few seconds.
- You can check for updates at any time in **Settings → Updates**, where the release notes are shown too.
- Your playlists, favourites, watch progress and settings are always kept.
- Updating from IPTV Player renames the shortcuts too. If you pinned the app to the taskbar, that pin can keep the old name; unpin it and pin it again.

---

## Your data and privacy

- **Everything stays on your PC.** Playlists, favourites, watch progress and settings are stored only in your Windows user profile (`%AppData%\IptvPlayer`).
- **Passwords, playlist links and keys are encrypted** for your Windows account, so they can only be read by you on that PC.
- **Automatic backups** of your settings (once a day and at every update). If the app ever starts without your playlists while a backup has them, it offers to put them back.
- The app connects only to **your own provider** (and to this repository to check for updates). With your own TMDB key, it also asks The Movie Database about the movie or show you open. The Sports page asks ESPN for scores, and only tells it which leagues, teams and days to show. It has no accounts, no tracking and no advertising.
- Logs never contain your login details or playlist links.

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

<details>
<summary><b>How do I uninstall it?</b></summary>

1. Open **Windows Settings → Apps → Installed apps** (on Windows 10: **Settings → Apps → Apps & features**).
2. Find **Proxy TV** (called IPTV Player before version 1.3), click **⋯** (or select it) and choose **Uninstall**.

This removes the app and its shortcuts. Your playlists and settings are deliberately **kept** in case you reinstall. To remove them as well, delete these two folders after uninstalling:

| Folder | Contains |
|---|---|
| `%AppData%\IptvPlayer` | Playlists, favourites, watch progress and settings |
| `%LocalAppData%\IptvPlayer` | TV guide and image cache, logs |

(Paste the folder name into the File Explorer address bar to open it.)
</details>

---

## What's planned

These are **not in the app yet**:

- Profiles, so that everyone at home has their own favourites
- A pop-out picture-in-picture window that stays on top
- A phone version. The **[Android TV version](https://github.com/Proxy222/iptv-player-android-releases)** is available as an early test, with a TV guide, Multistream, search, movies and shows.

---

## Credits

Cast photos and actor pages come from [The Movie Database](https://www.themoviedb.org). This product uses the TMDB API but is not endorsed or certified by TMDB.

---

## Disclaimer

**Proxy TV is a media player only.** It does not provide, host, sell, link to or distribute any channels, streams, playlists, subscriptions or other content, and none are included with the app.

- All content you watch comes from **playlists that you add yourself**. You are solely responsible for the sources you use and for making sure you have the legal right to access and watch that content in your country.
- The developer has no connection with any IPTV provider and does not endorse any provider or service.
- The developer is not responsible for any content accessed through the app, or for how the app is used.
- The software is provided **"as is"**, without warranty of any kind.

---

<sub>This repository contains only the installer and update packages for Proxy TV. Release notes for every version are on the <a href="https://github.com/Proxy222/iptv-player-releases/releases">Releases</a> page.</sub>

<sub>The pictures use made-up channels, people and teams. Film images: Big Buck Bunny, Sintel and Tears of Steel, © Blender Foundation, <a href="https://studio.blender.org/films/">studio.blender.org</a>, CC BY 3.0.</sub>
