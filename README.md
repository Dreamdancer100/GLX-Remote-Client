🌍 Languages: [🇺🇸 English](README.md) | [🇩🇪 Deutsch](README.de.md)

<div align="center">

# 💠 GLX Remote Client

### Get help on your PC, without long explanations.

*Install GLX Remote Client once, and a trusted person with GLX Remote Windows can help you on your screen whenever you need it.* ⚡

![Platform](https://img.shields.io/badge/Platform-Windows-0078D6) ![License](https://img.shields.io/badge/License-Free-success) ![Languages](https://img.shields.io/badge/Languages-DE_|_EN-blue) ![made by](https://img.shields.io/badge/made_by-Dreamdancer100-ff69b4)

</div>

---

## ⬇️ Download

👉 Latest version: [Releases](../../releases/latest)  
👉 Shop and licences: [glx-tools.de](https://glx-tools.de/product/glx-remote-client/)

---

## 📖 About GLX Remote Client

### Get help without long explanations

Stuck on your PC? With GLX Remote Client a person you trust who uses GLX Remote can help you right on your screen. You tell them your GLX ID and password, click Allow, and they see and control your PC until the problem is solved.

### Always ready, never in the way

GLX Remote Client is installed once and then waits quietly in the notification area next to the clock. Your GLX ID and password stay the same until you create a new password yourself, so your helper can help even faster next time.

If you like, GLX Remote Client starts with Windows. For your own computers you can set a fixed password for unattended access, then no confirmation is needed.

### You keep track

During the session an info window shows who is connected: name, PC, GLX ID and how long the session has been running. There you can chat, talk to your helper via your microphone, send a file or a screenshot and end the connection with one click.

Files your helper sends you land in Downloads\GLX Remote. You can change the folder in the settings.

### Secure

Nobody gets onto your PC without your password. You confirm every connection, unless you have set up a fixed password for unattended access yourself. After five wrong passwords GLX Remote blocks further attempts for a few minutes.

### Kept simple

GLX Remote Client runs in GLX design, in German and English, with a few clear settings. The program finds new versions by itself and installs them with one click if you like.

### Connection in the network and over the internet

In the same network, for example at home or in the office, help works directly from PC to PC.

Over the internet, when your helper is somewhere else, the connection runs through the GLX server.

---

## 📸 Overview & Screenshots

### 1️⃣ Main window

<p align="center"><img src="screenshots/01.png" alt="Main window" width="850"></p>

### 2️⃣ View 2

<p align="center"><img src="screenshots/02.png" alt="View 2" width="850"></p>

### 3️⃣ View 3

<p align="center"><img src="screenshots/03.png" alt="View 3" width="850"></p>

### 4️⃣ View 4

<p align="center"><img src="screenshots/04.png" alt="View 4" width="850"></p>

---

## ✨ Features

- 🚀 **Help without long explanations:** Tell your helper your GLX ID and password, click Allow, and they see and control your PC until the problem is solved.
- 🧩 **Always ready, never in the way:** Runs quietly in the notification area and can start with Windows.
- ⚙️ **Stable GLX ID and password:** Your ID and password stay the same until you create a new password, so the next help session is even faster.
- 🔒 **Info window during sessions:** Shows name, PC, GLX ID and duration of the helper, so you always know who is connected.
- 📂 **Chat and voice:** Write messages or talk to your helper over your microphone, no phone needed.
- ⚡ **Send files and screenshots:** Send a file or screenshot to your helper; received files land in Downloads\GLX Remote (changeable).
- 🎨 **Unattended access for own PCs:** Set a fixed password and connect to your own computers without someone clicking Allow.
- 🌍 **Secure by default:** No access without your password, every connection is confirmed, and five wrong passwords lock further attempts.
- 🛠️ **Local network and internet:** Direct connection in the same network, encrypted connection through the GLX server over the internet.
- 📊 **Free forever:** No licence, no ads. GLX design, German and English, updates with one click.

---

<!-- glx-inhalt:start -->
## 🔍 What's inside

### 🔗 Who controls, who receives

Control always comes from **GLX Remote Windows**. All other programs in the group are receivers: they show a GLX ID and a password, ask before every connection and can then be viewed and operated.

```mermaid
flowchart LR
    W["🖥️ GLX Remote Windows<br/>(helper)"]
    W -- controls --> W2["🖥️ GLX Remote Windows<br/>on another PC"]
    W -- controls --> C["💻 GLX Remote Client<br/>(installed)"]
    W -- controls --> Q["⚡ GLX Remote Quick<br/>(no installation)"]
    W -- controls --> A["📱 GLX Remote Android<br/>(phone, tablet)"]
    W -- controls --> T["📺 GLX Remote TV<br/>(Android TV, Google TV, Fire TV)"]
    G(["🌐 GLX server<br/>GLX Remote relay"]) -. relays over the internet .- W
```

| Program | Device | Role |
|---|---|---|
| **GLX Remote Windows** | Windows 10 and 11 | **Controls** other devices and can also receive help |
| **GLX Remote Client** | Windows | **Receives**, installed once, waits in the notification area |
| **GLX Remote Quick** | Windows, a single EXE | **Receives**, no installation, new password for every session |
| **GLX Remote Android** | Android phones and tablets from Android 6 | **Receives**, picture and chat, control via accessibility service |
| **GLX Remote Android TV** (app "GLX Remote TV") | Android TV, Google TV, Fire TV from Android 6 | **Receives**, with a remote control in the helper's session window |
| GLX server (GLX Remote relay) | Server | Brokers connections over the internet and only passes on the end-to-end encrypted data |

- On the same network devices connect **directly**, over the internet through the **GLX server**.
- GLX Remote Windows and GLX Remote Client can also be linked to a **GLX Cloud**. Cloud administrators then control the PC right in the web browser (for example in GLX Browser, Chrome, Edge or Firefox).
- The installed version and Quick share the same GLX ID on a PC. When the installed version starts, it closes a running Quick. When Quick starts while the installed version is running, it brings that window to the front and closes itself.

### 🖥️ Main window

| Area | What you find there |
|---|---|
| **Get help** | Your GLX ID and your password, each with a copy button, "New password" and the switch "Allow remote access to this PC" |
| **Settings** | Side menu with 5 pages (see below) |
| **Info** | Version and overview |
| **Status bar** | Ready for connections, connected to the GLX server or home network only, own GLX ID and PC name |

- **Connection request** with the helper's name and address, Allow or Decline, declined automatically after 60 seconds.
- During the session a band in the main window shows "… is connected and controls this PC", with buttons for the info window and Disconnect.
- The Client waits in the **notification area** next to the clock and starts with Windows if you like.

### 🪪 Info window during the help session

While someone is connected, a separate window in the middle of the screen shows:

| Field | Content |
|---|---|
| Helper | Name the helper set in GLX Remote Windows |
| Windows account, PC name, GLX ID, address | who is connecting and from where |
| Since, duration | start time and running clock |
| Access | "Allowed by you" or "Unattended (fixed password)" |

Buttons at the top: **Chat** (with a counter for unread messages), **microphone on/off** (with level meter, glows when the helper is talking), **Send file**, **Send screenshot** (snip with arrows, boxes, highlighter, pen and text) and **Disconnect**. The X only sends the window to the taskbar, the session keeps running.

### 🛡️ For your own computers

- **Unattended access:** fixed password with at least 8 characters. Your helper then connects without an Allow click, only the info window appears.
- **Service for admin prompts:** so the helper can also operate security prompts (Yes/No with shield), the lock screen and elevated programs. Windows asks for admin rights once during setup.
- **Start with Windows:** hidden in the notification area or with the window.
- **GLX Cloud:** linked with address and pairing code, the PC appears in the cloud menu and administrators can control it in the web browser (for example in GLX Browser, Chrome, Edge or Firefox).

### 🔐 Connection and security

- **GLX ID** with 9 digits (e.g. 123 456 789), stays the same on the device.
- **Password** with 6 characters from letters and digits without look-alikes (no 0/O, 1/l/i).
- Every connection needs GLX ID and password, then **confirmation** on the device (the request expires after 60 seconds).
- After **5 wrong passwords** further attempts are blocked for **5 minutes**.
- **End-to-end encryption:** ECDH P-256 key exchange, a separate AES-GCM key for each direction. The password proof (HMAC-SHA256) is bound to the key exchange, so nobody can get in between, not even the GLX server.
- The connection to the GLX server additionally uses TLS.
- **Home network:** search for the GLX ID by broadcast (UDP port 47811), direct connection over TCP port 47810. Alternatively enter the IP address.

### ⚙️ Settings

| Page | Content |
|---|---|
| General | 12 designs, language German or English, back up and restore settings as ZIP |
| Files | Folder for received files (default: Downloads\GLX Remote), folder for screenshots |
| Unattended access | Fixed password, start with Windows, show window at start, service for admin prompts |
| GLX Cloud | Link or unlink |
| Updates | Check for updates, check automatically: off, 10 min, 30 min, 1 h, 6 h or daily; the setup is verified before it starts |

**12 designs:** GLX Neon, Dark, Light, Black, Ocean, Forest, Sunset, Ruby, Sand, Lavender, Silbermuschel, High contrast

### ⚖️ The three Windows programs compared

| | GLX Remote Windows | GLX Remote Client | GLX Remote Quick |
|---|:---:|:---:|:---:|
| Control other devices | ✅ | – | – |
| Receive help (share this PC) | ✅ | ✅ | ✅ |
| Installation | Setup | Setup | none, one EXE |
| Password | stays until you click "New password" | stays until you click "New password" | new on every start and after every session |
| Access without confirmation (fixed password) | ✅ | ✅ | – |
| Start with Windows, wait in the notification area | ✅ | ✅ | – |
| Service for admin prompts and lock screen | ✅ | ✅ | – |
| Link with the GLX Cloud | ✅ | ✅ | – |
| Choose the folder for received files | ✅ | ✅ | – (Downloads\GLX Remote) |
| Info window with chat, microphone, send file and screenshot | ✅ | ✅ | ✅ |
| My devices, session window, snip tool | ✅ | – | – |
| Back up and restore settings (ZIP) | ✅ | ✅ | ✅ |
| Updates | download, verify and start setup | download, verify and start setup | opens the download page |
| Licence | 14-day trial, then GLX token | free | free |
<!-- glx-inhalt:end -->

---

## 🧩 Requirements

- Windows 10 or Windows 11 (64-bit)
- Microsoft Edge WebView2 (included in current Windows versions)

---

## 🧪 Trial & License

Free of charge. The helper needs GLX Remote Windows.

---

## 🔐 Privacy

Nobody can connect without your password, and every connection must be confirmed unless you set up unattended access yourself.

---

## 🔗 More about this product

👉 [glx-tools.de](https://glx-tools.de/product/glx-remote-client/)  
For support: **info@glx-tools.de**

---

<!-- glx-family:start -->
## 🧭 The GLX program family

GLX Remote Client belongs to these GLX program groups:

**GLX Remote** · [show group](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-remote&type=repositories)
- [GLX Remote Windows](https://github.com/Dreamdancer100/GLX-Remote-Windows) – remote support for Windows PCs, Android phones and Android TV
- [GLX Remote Quick](https://github.com/Dreamdancer100/GLX-Remote-Quick) – portable remote help for Windows, no installation
- [GLX macOS Remote Basis](https://github.com/Dreamdancer100/GLX-Remote-macOS) – remote support from your Mac
- [GLX Remote macOS Client](https://github.com/Dreamdancer100/GLX-Remote-macOS-Client) – free Mac app to receive remote help
- [GLX Remote Android](https://github.com/Dreamdancer100/GLX-Remote-Android) – free remote help for Android phones and tablets
- [GLX Remote Android TV](https://github.com/Dreamdancer100/GLX-Remote-Android-TV) – free remote help for Android TV and Google TV

🔎 [All GLX programs on GitHub](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-tools&type=repositories)
<!-- glx-family:end -->

---

## 📄 License

Copyright © 2026 GLX Tools – Gordon Lehmann. All rights reserved.  
This is proprietary commercial software. No open-source license is granted. This repository contains release downloads and documentation only; the source code is not published.

---

<div align="center">Made with ❤️ by **Dreamdancer100**</div>
