<div align="center">

# 🎬 Multi Live Chat Overlay

**Combine TikTok LIVE, YouTube Live, and Twitch chat in one transparent overlay.**

![Version](https://img.shields.io/badge/version-3.2.3-fe2c55?style=for-the-badge)
![Platform](https://img.shields.io/badge/platform-Windows-0078D4?style=for-the-badge&logo=windows)
![Electron](https://img.shields.io/badge/Electron-44-47848F?style=for-the-badge&logo=electron)

Created by **Rizki Fadhillah**

English fork: **[zxhiend/Tiktok-Live-Chat-Overlay-English](https://github.com/zxhiend/Tiktok-Live-Chat-Overlay-English)**

</div>

---

> **This is an English fork.** This repository is a fork of [`rizkif-com/Tiktok-Live-Chat-Overlay`](https://github.com/rizkif-com/Tiktok-Live-Chat-Overlay) that adds English language support. The overlay interface, notifications, error messages, and this README have been translated from Indonesian to English. The original app and all credit belong to **Rizki Fadhillah**.

## About the app

Multi Live Chat Overlay helps streamers read several chats at once without switching windows. The overlay can be placed on top of a game, OBS, a browser, or other apps, and its size can be adjusted.

The app can connect multiple TikTok, YouTube, and Twitch sources at the same time. Every message carries a platform badge so they are easy to tell apart.

## ✨ Features

- 🌐 English interface, notifications, error messages, and documentation (added by this fork)
- 💬 Combines several LIVE chats in real time
- 🎵 Supports TikTok LIVE
- ▶️ Supports YouTube Live without an API key
- 🟣 Supports Twitch Chat without logging in
- 🔀 Supports many streams at once
- 🏷️ Platform badge on every message
- 📊 Viewer stats separated for each stream/platform
- 📱 Android companion over local Wi-Fi with an access token
- 🐧 Portable Linux x64 package (`tar.gz`)
- 🎮 Xbox Game Bar Widget prototype for an overlay that can be pinned above games
- 😄 Shows emoji and image emotes from YouTube/TikTok
- 🖼️ Shows YouTube Super Stickers
- 👁️ Shows the current active viewer count
- 🏆 Shows top viewers from the TikTok snapshot
- ❤️ Shows total likes
- 🎁 Gift notifications and combo count
- 🔗 Notification when the LIVE is shared
- ➕ Notification when someone follows the host
- 👋 Ticker for newly joined users without flooding the chat list
- 📌 Always-on-top mode above other apps
- 🪟 Transparent overlay with adjustable opacity
- 🖱️ Click-through mode for use over games
- 📐 Small, medium, and large window sizes, plus manual resize
- 🔤 Adjustable text size
- 🪶 Lite mode without Chromium, with idle RAM usage under 100 MB

## 📸 Preview

![TikTok Live Overlay](docs/Screenshot.png)

## 🚀 Easiest way

1. Open the `dist` folder.
2. Run **Multi Live Chat Overlay 3.2.3.exe**.
3. Choose TikTok, YouTube, or Twitch.
4. Enter the username, channel, video ID, channel ID, or URL for that platform.
5. Click **Add**. Repeat this step to show several chats at once.

The EXE is portable, so no installation is needed.

## 🎮 Overlay controls

| Control | Function |
|---|---|
| Drag the title bar | Moves the overlay |
| Drag a window edge | Resizes manually |
| Small / Medium / Large presets | Resize quickly |
| Always on top | Keeps the overlay above other apps |
| Click-through | Lets clicks pass through to the app behind it |
| `Ctrl` + `Shift` + `X` | Turns click-through on or off from any app |
| `Ctrl` + `Shift` + `O` | Brings back and reinforces the always-on-top overlay |

> **Important:** If the overlay cannot be clicked because click-through mode is active, press **Ctrl + Shift + X** to bring it back.

## 🛠️ Running from source code

### Requirements

- Windows 10 or Windows 11
- [Node.js](https://nodejs.org/) version 20 or newer
- npm

### Installation

```powershell
git clone https://github.com/zxhiend/Tiktok-Live-Chat-Overlay-English.git
cd Tiktok-Live-Chat-Overlay-English
npm install
npm start
```

On Windows you can also run `Jalankan.cmd`. That script installs the dependencies automatically when the `node_modules` folder is not available yet.

### Lite mode (RAM below 100 MB)

Full desktop mode uses Electron/Chromium, so several of its built-in processes still need around 300 MB of RAM. For computers with limited RAM, run the connector without an Electron window:

```powershell
npm run start:lite -- --tiktok username --youtube "https://youtube.com/live/VIDEO_ID" --twitch channel
```

All parameters are optional and can be combined for several platforms. Once it is running, the terminal prints a companion link that can be opened in an Android browser or used by the Xbox Game Bar Widget. Idle testing on Windows used about **76 MB RSS**; real usage grows with the number of connections, chats, and images.

Example with a single source:

```powershell
npm run start:lite -- --twitch rizkif
```

On Windows the same arguments can also be passed through `Jalankan Lite.cmd`. Press `Ctrl+C` to stop the service.

## 📦 Building the portable EXE

```powershell
npm install
npm run pack
```

The build output is available at:

```text
dist/Multi Live Chat Overlay 3.2.3.exe
```

### Linux x64

```powershell
npm run pack:linux
```

Extract `dist/multi-live-chat-overlay-3.1.1.tar.gz`, then run the `multi-live-chat-overlay` executable.

### Android companion

A ready-to-install APK is available at `dist/Multi Live Chat Android 1.0.0.apk`, and the Android source lives in the `android-app` folder.

1. Install the APK on an Android 7.0 or newer phone.
2. Run the desktop app or Lite mode on the PC and connect the LIVE sources.
3. Open **Overlay settings**, then copy the **Android companion** link.
4. Make sure the phone and the PC are on the same Wi-Fi network.
5. Open the Android app, paste the link, then tap **Connect**.

Tap the ⚙ button in the top-right corner of the Android app to change the PC link. The link is stored on the device and opened automatically the next time the app starts.

The Android companion receives chat, stats, emoji, and stickers from the desktop service. The desktop app must stay running, because the Node.js-based TikTok/YouTube/Twitch connector libraries cannot run directly inside an Android APK.

### Xbox Game Bar Widget

The widget source is in the `gamebar-widget` folder. Build and deploy it through Visual Studio with the **Universal Windows Platform development** workload, then press `Win + G`, choose **Multi Live Chat**, paste the companion link, and pin the widget.

The Game Bar widget is the recommended solution for appearing above fullscreen games. True exclusive fullscreen support still depends on overlay permissions from the game and the anti-cheat in use.

## 📁 Project structure

```text
tiktok-live-overlay/
├── src/
│   ├── main.js         # Electron window and TikTok LIVE connection
│   ├── preload.cjs     # Secure IPC bridge
│   ├── renderer.js     # Overlay user-interface logic
│   ├── index.html      # View structure
│   ├── styles.css      # Main styling
│   └── controls.css    # Settings and size controls
├── android-app/        # Native Android app source
├── Jalankan.cmd        # Runs the desktop app on Windows
├── Jalankan Lite.cmd   # Runs the low-RAM service
├── package.json
└── README.md
```

## ❓ Troubleshooting

### Comments do not appear

- Make sure the username is correct.
- Make sure the account is LIVE.
- The LIVE must be publicly accessible.
- Wait a few seconds after the status changes to connected.
- Disconnect and reconnect if the network dropped.

### Viewer count still shows `—`

The viewer count is updated when TikTok sends the `ROOM_USER` stats event. The first snapshot can take a few seconds after the connection succeeds.

### The overlay cannot be clicked

Click-through mode is active. Press `Ctrl + Shift + X` to turn it off.

### Windows shows a security warning

Local builds may not have a public code-signing certificate. Review the source code and build it yourself if you want to be sure what the app contains.

## ⚠️ Notes and disclaimer

This project uses [`tiktok-live-connector`](https://www.npmjs.com/package/tiktok-live-connector), an unofficial library that reads public TikTok LIVE webcast events.

This project:

- is not affiliated with, sponsored by, or endorsed by TikTok or ByteDance;
- does not ask for a TikTok password;
- is only intended to read LIVE activity that is publicly accessible;
- may stop working if TikTok changes its endpoints, event format, or access policy.

Use the app responsibly and follow the terms of service of the platforms involved.

## 🤝 Contributing

Contributions are very welcome. You can:

1. Fork this repository.
2. Create a new feature branch.
3. Commit your changes.
4. Open a Pull Request with a clear description.

For bug reports, include the app version, Windows version, the error message, and steps to reproduce the issue.

## 🍴 Fork notes

This fork keeps the upstream behavior and code unchanged apart from language support:

- UI labels, tooltips, placeholders, and status messages are in English (`src/index.html`, `src/renderer.js`).
- Error messages, connection notices, and console output are in English (`src/main.js`, `src/lite-server.js`).
- Numbers use the `en-US` locale, so compact counts render as `12.3K` rather than Indonesian formatting.
- The HTML document language is set to `en`.
- This README is fully translated, and `package.json` has an English description.
- Script names such as `Jalankan.cmd` keep their original names, and internal platform keys (`tiktok`, `youtube`, `twitch`) are unchanged.

Upstream repository: [`rizkif-com/Tiktok-Live-Chat-Overlay`](https://github.com/rizkif-com/Tiktok-Live-Chat-Overlay)

## 👤 Author

**Rizki Fadhillah**

If this project helps you, please give the repository a ⭐.

---

<div align="center">

Made with ❤️ for TikTok LIVE creators

</div>