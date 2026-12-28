<h1 align="center">Mouse Synchronization: Control many windows with one mouse</h1>

<p align="center"><b>Control many windows at once with a single mouse - act in the leader window and the others do exactly the same.</b></p>

<p align="center">
  <b>English</b> ·
  <a href="README.vi.md">Tiếng Việt</a> ·
  <a href="README.bn.md">বাংলা</a> ·
  <a href="README.hi.md">हिन्दी</a> ·
  <a href="README.pt-BR.md">Português (BR)</a> ·
  <a href="README.ru.md">Русский</a> ·
  <a href="README.tr.md">Türkçe</a> ·
  <a href="README.ur.md">اردو</a> ·
  <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <a href="https://github.com/duckmartians/Mouse-Synchronization/releases/latest/download/Mouse-Synchronization-setup.exe"><img alt="Mouse Synchronization: Download Windows" src="https://img.shields.io/badge/Download-Windows-0078D6?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZD0iTTAgMGgxMS40djExLjRIMHpNMTIuNiAwSDI0djExLjRIMTIuNnpNMCAxMi42aDExLjRWMjRIMHpNMTIuNiAxMi42SDI0VjI0SDEyLjZ6Ii8%2BPC9zdmc%2B&logoColor=white"></a>
  <a href="https://duckspace.net/en/mouse-sync/"><img alt="Website" src="https://img.shields.io/badge/Website-duckspace.net-E8590C?style=for-the-badge"></a>
</p>

<p align="center"><a href="https://duckspace.net/en/mouse-sync/"><img alt="Mouse Synchronization - Control many windows with one mouse" src="docs/screenshots/en/cover.webp" width="860"></a></p>

Free Windows app: every click, scroll and drag in one leader window is repeated at the same moment in the other windows. Grid arrange and hotkeys.

**Full guide, screenshots and videos: [duckspace.net/en/mouse-sync](https://duckspace.net/en/mouse-sync/)**

---

## Get started

### Download

Download the latest build from **[Releases](https://github.com/duckmartians/Mouse-Synchronization/releases/latest)**:

| Your machine | Download | Notes |
|---|---|---|
| 🪟 **Windows** | [Mouse-Synchronization-setup.exe](https://github.com/duckmartians/Mouse-Synchronization/releases/latest/download/Mouse-Synchronization-setup.exe) | Installer for Windows 10/11 (64-bit), no admin rights needed. There is no macOS version. |

### Install

<details open>
<summary><b>🪟 On Windows</b></summary>

1. Open the downloaded **`Mouse-Synchronization-setup.exe`**.
2. If **"Windows protected your PC"** (SmartScreen) appears: click **More info** → **Run anyway**. *(The app is code-signed by publisher DUCKMARTIANS. A newly released version can still be flagged until it builds reputation with SmartScreen - it isn't a virus.)*
3. Follow the installer to the end (it installs just for you, no admin prompt). You can tick **Create a desktop shortcut**.
4. Open the app from the **Start Menu** or the **Desktop** shortcut. To remove it: **Settings → Apps → Installed apps → Mouse Synchronization → Uninstall**.

</details>

### First steps

1. **Add windows to the list** - Open the windows you want to control, then click ➕ in the **Open windows** panel to move them to the **Sync list** (at least 2 windows).
2. **Pick the leader** - Click the star ☆ next to the window you want to control from - it turns gold ★. Then click **Start** or press **Ctrl + 1**.
3. **Do it once** - Click, scroll or drag inside the leader window - every other window in the list does the same at the same moment. Stop with **Ctrl + 2**.

---

## Features

### One mouse, many windows

Left, right and middle clicks, scrolling and click-and-drag inside the leader window are sent at the same time to every window in the Sync list. Only one window can be the leader.

<img alt="Mouse Synchronization: One mouse, many windows" src="docs/screenshots/en/running.webp" width="760">

### Star the leader window

Click the star ☆ next to a window in the **Sync list** to make it the leader; the star turns gold ★. To switch, click the star on another row.

<img alt="Mouse Synchronization: Star the leader window" src="docs/screenshots/en/main.webp" width="760">

### Sync by window ratio

Turn it on when windows differ in size or position: actions are matched by relative position instead of exact coordinates. Leave it off when all windows are the same size and lined up.

<img alt="Mouse Synchronization: Sync by window ratio" src="docs/screenshots/en/ratio.webp" width="760">

### Find and add windows fast

The **Open windows** panel lists every window live, with a search box, an **Add all matching** button to add a whole batch at once, an option to show only the current virtual desktop, and a 👁 button to bring a window to the front.

<img alt="Mouse Synchronization: Find and add windows fast" src="docs/screenshots/en/search.webp" width="760">

### Arrange into a grid

Tick monitors under **Select monitor** and click **Arrange**: the app tidies your sync windows into an even grid on those screens. The main-screen star is just a label inside the app - it does not change your Windows settings.

<img alt="Mouse Synchronization: Arrange into a grid" src="docs/screenshots/en/arrange.webp" width="760">

### Open more windows

Select a window, set how many copies (1-20) and click **Open more**: the app finds the program behind that window and launches extra copies. Programs that allow only one copy will close the extras themselves.

<img alt="Mouse Synchronization: Open more windows" src="docs/screenshots/en/more.webp" width="760">

### Custom hotkeys

Start **Ctrl + 1**, Stop **Ctrl + 2**, Pause / Resume **Alt + 1**. Change them by typing keys into the shortcut boxes (locked while syncing); they are remembered next time you open the app.

<img alt="Mouse Synchronization: Custom hotkeys" src="docs/screenshots/en/hotkeys.webp" width="760">

### Floating status badge

While syncing, a small badge sits in the corner of the screen: green means running, amber means paused. Click it to pause or resume - handy when other windows cover the app.

<img alt="Mouse Synchronization: Floating status badge" src="docs/screenshots/en/badge.webp" width="760">

### Run several copies of the tool

Open Mouse Synchronization more than once; each copy gets its own number and its own Pause hotkey (Alt + its number). Windows in the list get `[1]`, `[2]`… added to their titles so you can tell them apart; original names come back when you remove them or close the app.

<img alt="Mouse Synchronization: Run several copies of the tool" src="docs/screenshots/en/copies.webp" width="760">

### Nine interface languages

Click the language button in the bottom corner and pick one. The interface switches right away, no restart needed, and your choice is remembered.

<img alt="Mouse Synchronization: Nine interface languages" src="docs/screenshots/en/languages.webp" width="760">

---

## Free

No account, no activation key, no ads. The app sends nothing anywhere: mouse actions are passed straight to windows on your own computer, and only your language and hotkeys are saved.

- Signed installer, installs in seconds, no admin rights needed
- Switch between 9 languages instantly, no restart
- No administrator rights needed for normal windows

---

## Requirements and details

| | |
|---|---|
| **Operating system** | Windows (no macOS version) |
| **Installation** | Run `Mouse-Synchronization-setup.exe`; it installs just for you, no admin rights needed |
| **Administrator rights** | Not required. Only if a window you want to control runs as administrator must you start the app with *Run as administrator* too. |
| **Saved data** | Language and hotkeys in `%APPDATA%\Mouse Synchronization\settings.ini` |
| **Languages** | English, Tiếng Việt, বাংলা, हिन्दी, Português (Brasil), Русский, Türkçe, اردو, 简体中文 |
| **Version** | [See the latest release on GitHub](https://github.com/duckmartians/Mouse-Synchronization/releases/latest) |

---

## Keyboard shortcuts

| Action | Default shortcut |
|---|---|
| Start | **Ctrl + 1** |
| Stop | **Ctrl + 2** |
| Pause / Resume | **Alt + 1** |

**Change a shortcut:** click a shortcut box, type the keys you want (for example `Ctrl` in the first box and `F5` in the second), then click away. The shortcut boxes are **locked while syncing** - stop first to change them. Your shortcuts are remembered the next time you open the app.

---

## Where your data lives

| What | Where |
|---|---|
| Language and keyboard shortcuts | `%APPDATA%\Mouse Synchronization\settings.ini` |

Nothing else is saved, and the app sends nothing anywhere - mouse actions are passed straight to windows on your own computer.

---

## Troubleshooting

**Start does nothing / shows a warning** - pick a main window (gold star ★) and add at least 2 windows to the sync list.

**A window I want isn't in the list** - click **Refresh**. If it's on another virtual desktop, untick **Only current Desktop**.

**The other windows don't react when I click** - you must act inside the leader window (gold star) while syncing is running (green badge). If a target window runs "as administrator", Windows blocks normal apps from controlling it - right-click Mouse Synchronization → **Run as administrator**.

**Windows aren't lined up the way I expect** - if they're different sizes, turn on **Sync by window ratio**. To tidy them into a grid, tick monitors under **Select monitor** and click **Arrange**.

**"Open more" opens a copy that closes right away** - that program allows only one copy of itself.

**Windows blocks it at "Windows protected your PC"** - click **More info → Run anyway**. The app is code-signed by DUCKMARTIANS (right-click the `.exe` → **Properties** → **Digital Signatures** to check). A new version can still be flagged for a while - it isn't a virus.

---

## FAQ

**Is it free?**<br>
Yes. Free, no account or activation key.

**Nothing happens when I press Start?**<br>
Pick a leader window (gold star ★) and add at least 2 windows to the Sync list.

**A window I want isn't in the list?**<br>
Click **Refresh**. If the window is on another virtual desktop, untick "Only current Desktop".

**The other windows don't react when I click?**<br>
You must act inside the leader window while syncing is running (green badge). If a target window runs as administrator, start the app with *Run as administrator*.

**What if my windows are different sizes?**<br>
Turn on "Sync by window ratio", or use **Arrange** to tidy them into an even grid.

**Does it sync the keyboard?**<br>
No. It only repeats mouse actions: clicks, scrolling and click-and-drag.

**Why do window titles show [1], [2]?**<br>
The app numbers them so you can tell them apart; the original titles come back when you remove a window from the list or close the app.

**Is there a macOS version?**<br>
No, the app runs on Windows only.

---

## Documentation

- [Detailed guide](docs/GUIDE.md): every page, option and tip

---

## More tools

- [Cookie Exporter](https://duckspace.net/en/cookie-exporter/)
- [G-Labs Video Downloader](https://duckspace.net/en/video-downloader/)
- [Word Counter &amp; Character Counter](https://duckspace.net/en/word-counter/)
- [See every app](https://duckspace.net/en/apps/)

---

<p align="center"><a href="https://duckspace.net/en/">duckspace.net</a> · <a href="https://www.youtube.com/@duckmartians">YouTube</a> · <a href="https://t.me/+eXFkN4vi1Tg3Zjg9">Telegram</a></p>

<sub>Mouse Synchronization is independent software. Windows is a trademark of Microsoft. Use it in line with the terms of the software or games you control.</sub>
