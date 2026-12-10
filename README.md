🌍 Languages: [🇺🇸 English](README.md) | [🇩🇪 Deutsch](README.de.md)

<div align="center">

# 💠 GLX FTP-Seite

### Your WordPress site as a software download server.

*Folders, versions, signed buyer links and download statistics, with no external services.* ⚡

![Platform](https://img.shields.io/badge/Platform-OS_Independent-0078D6) ![License](https://img.shields.io/badge/License-Trial-success) ![Languages](https://img.shields.io/badge/Languages-DE_|_EN-blue) ![made by](https://img.shields.io/badge/made_by-Dreamdancer100-ff69b4)

</div>

---

## ⬇️ Download

👉 Latest version: [Releases](../../releases/latest)  
👉 Shop and licences: [glx-tools.de](https://glx-tools.de/product/glx-ftp-seite/)

---

## 📖 About GLX FTP-Seite

### Your WordPress site as a software download server

GLX FTP-Seite turns a WordPress site into a download server for software. Visitors see folders, names, sizes and dates at a glance, just like the root directory of an FTP server, and download the right version of your programs. Your media library stays untouched.

### Manage files like in Explorer

A folder tree with file list and context menu: copy link, copy licence path, rename, move, copy and delete. Move, copy and merge whole folders and decide in a Windows-like conflict dialog whether to overwrite, keep both or cancel. Very large setups are uploaded in chunks and resume after an interruption.

### Locked folders and sold downloads

Locked folders block direct links. Buyers get personal, signed links that expire, created automatically together with GLX License as soon as payment has arrived. You decide who may enter a folder: admins, logged-in users or selected roles and users.

### Versions, statistics and automatic uploads

Version numbers are read from version.json or Was-ist-neu.txt, also for DMG, PKG and APK files, so your programs can offer updates themselves. Every file has a download counter, and an upload interface with key lets GLX Auto-Upload deliver new versions automatically. No external services.

---

## 📸 Overview & Screenshots

### 1️⃣ File manager in the WordPress admin with folder tree and upload

<p align="center"><img src="screenshots/01-files.jpg" alt="File manager in the WordPress admin with folder tree and upload" width="850"></p>

### 2️⃣ Folder colours per level and for folders with the same name

<p align="center"><img src="screenshots/02-folder-colours.jpg" alt="Folder colours per level and for folders with the same name" width="850"></p>

### 3️⃣ Built-in help with first steps

<p align="center"><img src="screenshots/03-help.jpg" alt="Built-in help with first steps" width="850"></p>

---

## ✨ Features

- 🚀 **Download server in WordPress:** Folder tree and file list with context menu: copy link, licence path, rename, move, copy, delete.
- 🧩 **Folder operations:** Move, copy and merge whole folders with a Windows-like conflict dialog.
- ⚙️ **Large uploads:** Uploads in chunks, so even very large setups arrive safely.
- 🔒 **Automatic versions:** Reads version numbers from version.json or Was-ist-neu.txt, also for DMG, PKG and APK.
- 📂 **Locked folders:** Direct links are blocked; buyers get signed links that expire.
- ⚡ **Download counter:** Counts the downloads of every file.
- 🎨 **Statistics:** Main and update downloads in GLX Visitors, admins are not counted.
- 🌍 **GLX Auto-Upload interface:** New versions arrive automatically with an upload key, no FTP account needed.
- 🛠️ **Shop and updates:** Connected to GLX License for shop downloads and automatic plugin updates.
- 📊 **No external services:** Everything runs on your own WordPress site; resizable tree and remembered scroll position.

---

<!-- glx-inhalt:start -->
## 🔍 What's inside

Based on GLX FTP-Seite **1.9.7** (08 Dec 2026).

### 🗂️ The areas in the WordPress admin

| Tab | Purpose |
|---|---|
| 📁 Files | folder tree on the left, file list on the right, upload, lock, shares |
| ⚙️ Settings | address and heading of the directory page, columns, sorting, look, allowed extensions, upload key |
| 🎨 Folder colours | colours per level, per folder name and per folder |
| 🔑 Licence | token, updates, "what's new" |
| ❓ Help | guide to all functions |

The files are stored as real folders under `wp-content/uploads/glx-ftp/` – addresses stay valid permanently, the media library stays untouched.

### 📄 Managing files

- **Columns in the list:** name · version · size · modified · downloads · address
- **Right-click menu:** download · copy to · move to · rename · copy path · delete
- **Several files at once:** tick per file, Shift-click for ranges, Del to delete; several files are downloaded as one ZIP
- **Folders with contents** can be moved, copied, merged and deleted
- **Conflict dialog like in Windows:** overwrite · keep both (`name-kopie`) · cancel
- **Upload into several folders:** tick e.g. `main`, `update` and `versionen` – upload once, the server distributes the rest
- **Folder tree:** expand and collapse, move folders by dragging, resizable divider, expanded folders are remembered

### 🎨 Folder colours

- own base colour for every level (main folders, subfolders, below …)
- folders with the same name look the same everywhere, e.g. every `update` folder
- every folder individually with its own colour for itself and everything below
- one click hands out **twelve easily distinguishable colours** to the main folders
- optionally coloured folder names too – applies in the folder tree, the folder list and the media window

### 🌐 The directory on your site

| Way | How it works |
|---|---|
| Own directory page | own address (default `/dateien`), styled like the root directory of an FTP server |
| Link in the editor | select text → GLX-FTP-Seite → choose folder → new tab, same page or overlay |
| Shortcode | `[glx_ftp ordner="Firefox-Addons" hoehe="520"]` |
| Media window | own tab with folder tree; one click copies a file into the media library, the original stays |

**Adjustable:** visible columns (version, size, modification date, download counter, SHA-256 checksum) · sorting · search field · logged-in users only · light or dark separately for directory page, editor window and admin.

<details>
<summary>Extensions allowed by default (22)</summary>

`zip` `exe` `xpi` `msi` `pdf` `txt` `md` `png` `jpg` `jpeg` `gif` `svg` `webp` `json` `xml` `csv` `tar` `gz` `7z` `deb` `dmg` `iso`

You change the list under Settings.

</details>

### 🔒 Locked folders and shares

- **Lock folders** – with everything inside, including subfolders; red lock = locked itself, grey dashed lock = locked through a parent folder
- **Who may enter:** administrators only · all logged-in users · selected roles and users only
- **Programs with an access key** can reach locked files
- **Sold files:** personal, signed links with an expiry date via GLX-Lizenz – only after payment, the file has no public address
- **Share a folder with a password:** upload and/or view and download, validity, maximum file size, "close after first upload" (15 minutes after the first file), revocable at any time; after 8 wrong passwords a 15-minute pause
- **Own notice page in GLX design** for locked, expired or missing downloads
- **Lock check** in the settings: tests whether the lock really holds on your server

### 🔄 Versions and updates for your programs

- **Version per file** by hand or automatically from the first line `Version: 1.2.3` of `Was-ist-neu.txt`
- **Program files with a version:** `exe` `msi` `zip` `7z` `dmg` `pkg` `apk`
- **SHA-256 checksum** is calculated when the version is saved
- **Sync with GLX-Lizenz** in both directions; a lower number than the existing one is never taken over
- **"What's new"** from the text file appears in your program's update notice – only if the version matches
- **Download counter** for every file

### 🛡️ Security of the upload interface

- own upload key, separate from the read key for locked folders
- every path stays inside the `glx-ftp` folder, the cloud storage is off limits
- executable server files (`.php`, `.phtml`, `.htaccess`, `.user.ini` …) are rejected
- wrong key: one second pause, so guessing gets nowhere
- lock files stay in place when contents are replaced – a locked folder stays locked

### 🔑 Plugin licence and updates

7-day trial, then activation with the token from your purchase confirmation. New versions appear under "Plugins" like with any WordPress plugin; they are installed only with a valid licence and a matching checksum.

### 🔗 Working together with GLX Installer Builder and GLX Auto-Upload

1. **[GLX Installer Builder](https://github.com/Dreamdancer100/GLX-Installer-Builder)** builds the setup into the folder `<Program> <Date> Ausgabe <Version>`.
2. **[GLX Auto-Upload](https://github.com/Dreamdancer100/GLX-Auto-Upload)** uploads it together with `version.json`, Was-ist-neu/Whats-new and the PAD file through the `glx-ftp/v1/au/…` interface – with the upload key only, no FTP account needed. Intermediate files (`.glxup-…`) are not recorded.
3. **GLX FTP-Seite** records checksum and version and syncs them with GLX-Lizenz – the setup from the Installer Builder then offers the update to your customers.

The GLX Installer Builder's add-ons are also stored in the GLX FTP-Seite download area.
<!-- glx-inhalt:end -->

---

## 🧩 Requirements

- WordPress
- PHP 8 or newer

---

## 🧪 Trial & License

Available at [glx-tools.de](https://glx-tools.de).

---

## 🔗 More about this product

👉 [glx-tools.de](https://glx-tools.de/product/glx-ftp-seite/)  
For support: **info@glx-tools.de**

---

<!-- glx-family:start -->
## 🧭 The GLX program family

GLX FTP Seite belongs to these GLX program groups:

**Developer tools** · [show group](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-developer&type=repositories)
- [GLX Installer Builder](https://github.com/Dreamdancer100/GLX-Installer-Builder) – build Windows setups in 12 languages
- [GLX Auto-Upload](https://github.com/Dreamdancer100/GLX-Auto-Upload) – uploads new versions to your server, GitHub and SourceForge
- [GLX Node-RED Converter](https://github.com/Dreamdancer100/NodeRed-Converter) – converts ioBroker Node-RED nodes to WebSocket nodes

🔎 [All GLX programs on GitHub](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-tools&type=repositories)
<!-- glx-family:end -->

---

## 📄 License

Copyright © 2026 GLX Tools – Gordon Lehmann. All rights reserved.  
This is proprietary commercial software. No open-source license is granted. This repository contains release downloads and documentation only; the source code is not published.

---

<div align="center">Made with ❤️ by **Dreamdancer100**</div>
