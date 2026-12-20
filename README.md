# ifrocket.launchpad

**A fast, portable local web server for Windows — Apache, PHP, MySQL, MariaDB, phpMyAdmin and Redis in one light tray app.**

No Docker, no installer, no Windows services and no DLLs copied into system folders. Everything launchpad needs lives in one folder, and every server it starts stops when you quit.

📖 **Documentation:** [ifrocket.com/launchpad/docs](https://ifrocket.com/launchpad/docs/) · 🌐 **Website:** [ifrocket.com/launchpad](https://ifrocket.com/launchpad) · ⬇️ **Download:** [Releases](https://github.com/ifrocket/launchpad/releases)

---

## Quick start

1. Download the latest portable `.zip` (or `ifrocket-launchpad.exe`) from [Releases](https://github.com/ifrocket/launchpad/releases).
2. Unzip it into its own folder, for example `C:\Tools\ifrocket.launchpad\`, and run the `.exe`.
3. On the **Dashboard**, click **Install with Recommended Settings**. launchpad downloads the latest Apache, PHP, MariaDB and phpMyAdmin and starts them.

Windows SmartScreen may warn you the first time because the app is not code-signed yet: choose **More info → Run anyway**. Full guide: [Installation](https://ifrocket.com/launchpad/docs/en/getting-started/installation/).

**Requirements:** Windows 10 or 11 (x64), Microsoft Edge WebView2 and the Visual C++ Redistributable x64 — launchpad offers to install the latter with one click if it is missing.

---

## Features

### Projects — [docs](https://ifrocket.com/launchpad/docs/en/guides/projects/)

- **A local site in one form:** name a project and launchpad creates its folder, a `project.test` domain, the Apache site, the Windows `hosts` entry and, if you like, a database.
- **Code repository:** link a GitHub, GitLab or Bitbucket repository; it is suggested from the folder's git settings and opens from the project card.
- **Projects that move with you:** each project folder carries its details in a small `.lpd` folder. Copy it to another computer, choose **Add from Folder**, and launchpad recognises the project and shows what differs there.
- **HTTPS with one tick:** a project can also open at `https://project.test`, with certificates made on your computer and trusted by your browsers after one Windows prompt — no administrator rights, no warnings. HTTP addresses can forward to HTTPS. [HTTPS guide](https://ifrocket.com/launchpad/docs/en/guides/https/)
- **Everything within reach:** open the site, folder, terminal, VS Code or phpMyAdmin from the project card; arrange projects as a grid or a list; back a project up into one `.zip` with its files and database.

### PHP — [docs](https://ifrocket.com/launchpad/docs/en/guides/php/)

- Official Windows builds of several PHP versions side by side, switched with one click.
- A visual `php.ini` editor with **Development** and **Production-like** presets, or the whole file in the built-in editor.
- Built-in extensions as on/off switches; `redis`, `xdebug`, `imagick`, `apcu`, `igbinary` and `mongodb` downloaded for your exact PHP build.
- PHP can call HTTPS sites out of the box: launchpad keeps an up-to-date certificate authority list for `curl` and OpenSSL.

### Databases — [docs](https://ifrocket.com/launchpad/docs/en/guides/databases/)

- **MySQL and MariaDB side by side**, several versions of each; every release series keeps its own data.
- **Move databases between versions and engines** — even MySQL ↔ MariaDB. Moving is a copy: the original stays where it was.
- phpMyAdmin set up for every database server you have.

### Redis

- A portable Redis server, installed with one click from the **Extra Services** page. It listens on this computer only, keeps its data in launchpad's folder and starts and stops with your other servers.

### FTP and code editor — [docs](https://ifrocket.com/launchpad/docs/en/guides/ftp/)

- A two-pane FTP, FTPS and SFTP file manager: upload, download, move and copy on the server, with or without a project.
- Uploads replace live files only when complete; passwords are encrypted with your Windows account.
- A built-in code editor for local files, server files and `php.ini`, with syntax highlighting, find and replace, and unsaved-change protection.

### Tray and app — [docs](https://ifrocket.com/launchpad/docs/en/guides/tray/)

- Start, stop and open everything from the tray menu; closing the window keeps your servers running.
- Light and dark themes, six languages (English, Türkçe, Deutsch, Français, Español, Русский), a `Ctrl+K` command palette, live CPU/RAM usage and server uptime.
- **System Health** checks project domains and the `hosts` file, the Apache configuration, ports, leftover processes and HTTPS certificates, and fixes what it can with one click.
- Apache settings are tested before they are applied, and a damaged project list is restored from its latest good copy.

---

## Updating

launchpad tells you when a new release is out and updates itself in one click (you can turn this off in **Settings**).

To update by hand, choose **Quit** from the tray menu, replace the old `.exe` with the new one and start it again. Your `runtime/` folder — servers, databases and settings — and your project folders are left untouched.

---

## Links and license

- **Documentation:** [ifrocket.com/launchpad/docs](https://ifrocket.com/launchpad/docs/)
- **Website:** [ifrocket.com/launchpad](https://ifrocket.com/launchpad)
- **Releases and changelog:** [github.com/ifrocket/launchpad/releases](https://github.com/ifrocket/launchpad/releases)
- **License:** Freeware — free to use and share, not for sale. See [LICENSE](LICENSE). By **ifrocket** ([ifrocket.com](https://ifrocket.com))
