<div align="center">

<img src="img/icon.png" width="96" alt="ifrocket.launchpad">

# ifrocket.launchpad

**A sweet, portable local web server for Windows. Apache, PHP, MySQL, MariaDB, phpMyAdmin and Redis in one light tray app, ready in a click.**

[![Download](https://img.shields.io/github/v/release/ifrocket/launchpad?include_prereleases&label=download&color=ee207b&style=flat-square)](https://github.com/ifrocket/launchpad/releases/latest)
![Windows 10 / 11](https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0e0a5a?style=flat-square)
![Portable](https://img.shields.io/badge/portable-one%20folder-7c3aed?style=flat-square)
![No Docker](https://img.shields.io/badge/Docker-not%20needed-1d4ed8?style=flat-square)
![Freeware](https://img.shields.io/badge/license-freeware-146c43?style=flat-square)

⬇️ [**Download**](https://github.com/ifrocket/launchpad/releases/latest) · 📖 [Documentation](https://ifrocket.com/launchpad/docs/) · 📝 [Release notes](https://github.com/ifrocket/launchpad/releases) · 🌐 [ifrocket.com/launchpad](https://ifrocket.com/launchpad)

<img src="img/dashboard.webp" alt="The launchpad dashboard with Apache, MariaDB, Redis and PHP running, projects, uptime and resource gauges">

</div>

---

## ✨ Why launchpad?

Because a local server should feel like an app, not a project. launchpad needs **no Docker, no installer, no Windows services** and copies **no DLLs into system folders**. Everything it uses, servers, databases and settings, lives in one folder, and every server it starts stops when you quit.

- 🚀 **One click to a running stack.** Apache, PHP, MariaDB and phpMyAdmin, downloaded from their official sources and started for you.
- 🎀 **Looks sweet.** A soft white and pink interface with a matching dark theme, a tray menu and a `Ctrl+K` command palette.
- 🧳 **Portable.** Copy the folder to another computer and keep going. Your projects can travel too.
- 🛡️ **Careful by design.** Apache settings are tested before they are applied, and administrator rights are asked only for the `hosts` file.
- 💸 **Free.** Freeware, no ads, no account.

---

## 🚀 Quick start

1. Download the portable `.zip` (or `launchpad.exe`) from [Releases](https://github.com/ifrocket/launchpad/releases/latest).
2. Unzip it into its own folder, for example `C:\Tools\ifrocket.launchpad\`, and run the `.exe`.
3. On the **Dashboard**, click **Install with Recommended Settings**. launchpad downloads the latest Apache, PHP, MariaDB and phpMyAdmin and starts them.

> 🛡️ Windows SmartScreen may warn you the first time because the app is not code-signed yet: choose **More info → Run anyway**.

**Requirements:** Windows 10 or 11 (x64), Microsoft Edge WebView2 (built into Windows 11) and the Visual C++ Redistributable x64. launchpad offers to install the latter with one click if it is missing.

📖 Step by step: [Introduction](https://ifrocket.com/launchpad/docs/en/getting-started/introduction/) · [Installation](https://ifrocket.com/launchpad/docs/en/getting-started/installation/) · [Dashboard](https://ifrocket.com/launchpad/docs/en/guides/dashboard/)

---

## 🍬 Features

### 🌍 Projects &nbsp;·&nbsp; [docs](https://ifrocket.com/launchpad/docs/en/guides/projects/)

<img src="img/projects.webp" alt="Project cards with domains, folders, databases and code repositories">

- **A local site in one form:** name a project and launchpad creates its folder, a `project.test` domain, the Apache site, the Windows `hosts` entry and, if you like, a database.
- A **summary card** shows the address, folder and database as you type, with buttons to open each of them.
- **Code repository:** link a GitHub, GitLab or Bitbucket repository, suggested from the folder's git settings.
- **Projects that move with you:** each project folder carries its details in a small `.lpd` folder. Copy it to another computer, choose **Add from Folder**, and launchpad recognises it.
- Open the site, folder, terminal, VS Code or phpMyAdmin from the project card. Arrange projects as a grid or a list.

### 🔒 HTTPS with one tick &nbsp;·&nbsp; [docs](https://ifrocket.com/launchpad/docs/en/guides/https/)

<img src="img/https-project.webp" alt="Project form with Use HTTPS and Send HTTP visitors to HTTPS turned on">

- A project can also open at `https://project.test`, with certificates made on your computer.
- Your browsers trust them after one Windows prompt. No administrator rights, no warnings.
- HTTP addresses can forward to HTTPS.

### 🐘 PHP &nbsp;·&nbsp; [docs](https://ifrocket.com/launchpad/docs/en/guides/php/)

<img src="img/php.webp" alt="PHP versions page with installed and available versions">

- Official Windows builds of several PHP versions side by side, switched with one click.
- A visual `php.ini` editor with **Development** and **Production-like** presets, or the whole file in the built-in editor.
- Built-in extensions as on/off switches. `redis`, `xdebug`, `imagick`, `apcu`, `igbinary` and `mongodb` are downloaded for your exact PHP build.
- PHP can call HTTPS sites out of the box: launchpad keeps an up-to-date certificate list for `curl` and OpenSSL.

### 🗄️ Databases &nbsp;·&nbsp; [docs](https://ifrocket.com/launchpad/docs/en/guides/databases/)

<img src="img/databases.webp" alt="Databases page with MySQL and MariaDB versions">

- **MySQL and MariaDB side by side**, several versions of each. Every release series keeps its own data.
- **Move databases between versions and engines**, even MySQL ↔ MariaDB. Moving is a copy, the original stays where it was.
- phpMyAdmin set up for every database server you have.

### 🧩 Extra services &nbsp;·&nbsp; [docs](https://ifrocket.com/launchpad/docs/en/guides/services/)

- A portable **Redis** server, installed with one click. It listens on this computer only, keeps its data in launchpad's folder and starts and stops with your other servers.

### 📡 FTP and code editor &nbsp;·&nbsp; [docs](https://ifrocket.com/launchpad/docs/en/guides/ftp/)

<img src="img/ftp.webp" alt="Two-pane FTP file manager">

- A two-pane FTP, FTPS and SFTP file manager: upload, download, move and copy on the server, with or without a project.
- Uploads replace live files only when complete. Passwords are encrypted with your Windows account.
- A built-in code editor for local files, server files and `php.ini`, with syntax highlighting, find and replace, and unsaved-change protection.

### 💗 System Health &nbsp;·&nbsp; [docs](https://ifrocket.com/launchpad/docs/en/guides/health/)

<img src="img/health.webp" alt="System Health page with checks for domains, Apache, ports and certificates">

- Checks project domains and the `hosts` file, the Apache configuration, ports, leftover programs and HTTPS certificates.
- Fixes what it can with one click. A short summary sits on the dashboard, with the last check time a hover away.

### 📦 Backups &nbsp;·&nbsp; [docs](https://ifrocket.com/launchpad/docs/en/guides/backup/)

- Back a project up into one `.zip` with its files and its database, or back up all of localhost at once.

### 🎛️ Tray, palette and the little things

<img src="img/palette.webp" alt="The Ctrl+K command palette searching for php">

- Start, stop and open everything from the [tray menu](https://ifrocket.com/launchpad/docs/en/guides/tray/). Closing the window keeps your servers running.
- `Ctrl+K` **command palette** for every page, action and project.
- Live CPU and RAM usage, server uptime, and [logs](https://ifrocket.com/launchpad/docs/en/guides/logs/) for Apache, PHP and the databases.
- [Apache](https://ifrocket.com/launchpad/docs/en/guides/apache/) modules and ports from a page, never a hand-edited config.
- Light and dark themes, two colour palettes, and six languages: English, Türkçe, Deutsch, Français, Español, Русский. See [Settings](https://ifrocket.com/launchpad/docs/en/guides/settings/).

---

## 🔄 Updating &nbsp;·&nbsp; [docs](https://ifrocket.com/launchpad/docs/en/getting-started/updating/)

launchpad tells you when a new release is out and updates itself in one click. You can turn this off in **Settings → Updates**.

To update by hand, choose **Quit** from the tray menu, replace the old `.exe` with the new one and start it again. Your `runtime/` folder (servers, databases and settings) and your project folders are left untouched.

## 🧹 What lives outside the folder

Only what you allow: your project lines in the Windows `hosts` file (kept between launchpad's own markers), desktop and Start menu shortcuts, and, if you use HTTPS, launchpad's local certificate in your user's trusted certificates. No services, no registry settings for the servers, nothing in system folders.

## 🔒 Privacy

On its first start launchpad sends **one** anonymous note: app version, a random install ID, Windows version, architecture and interface language. No names, no files, no project data, and the IP address is not stored. Turn it off any time in **Settings → Privacy**. Details are in [LICENSE](LICENSE), section 8.

---

## 💌 Links and license

- **Documentation:** [ifrocket.com/launchpad/docs](https://ifrocket.com/launchpad/docs/)
- **Website:** [ifrocket.com/launchpad](https://ifrocket.com/launchpad)
- **Releases and changelog:** [github.com/ifrocket/launchpad/releases](https://github.com/ifrocket/launchpad/releases)
- **Sibling app:** [ifrocket.editor](https://github.com/ifrocket/editor), a tiny, very fast text and code editor for Windows that grew out of launchpad's built-in editor
- **License:** Freeware, free to use and share, not for sale. See [LICENSE](LICENSE).

<div align="center">

Made with 💖 by **ifrocket** · [ifrocket.com](https://ifrocket.com)

</div>
