# ifrocket.launchpad

**A fast, portable, zero-bloat local web development server for Windows.**

Built by [ifrocket](https://ifrocket.com/launchpad), **ifrocket.launchpad** gives PHP & database developers a clean, modern alternative to Docker or heavy legacy stacks — with no Windows Registry clutter, no orphan background processes, and everything neatly isolated in portable directories.

---

## Why ifrocket.launchpad?

- **Portable & Clean by Design:** Runs directly from any folder. All server binaries, databases, logs, and configs stay inside `runtime/`, while your default web root lives cleanly beside it in `www/` (or anywhere on disk, such as `D:\sites`).
- **One-Click Recommended Stack:** Automatically downloads and configures the latest **Apache HTTP Server**, **PHP 8.5** (with multi-version PHP support & instant switching), **MariaDB** (plus optional **MySQL**), and **phpMyAdmin**.
- **Smart System Tray & Fluent Desktop UI:** Lightweight control panel with Light/Dark themes, live RAM/CPU metrics and server uptime, a `Ctrl+K` command palette, and in-app updates. Available in English, Turkish, Russian, German, French and Spanish.

### Projects

- **Local domains in one step:** Create a project with its own domain (like `blog.test`), folder, and an optional MySQL/MariaDB database. The Apache virtual host and the Windows `hosts` entry are set up for you.
- **Projects that move with you:** Each project folder carries its name, domain, PHP version and extensions, and database name in a small `.lpd` folder. Copy it to another computer, choose *Add from Folder*, and launchpad recognizes the project and shows what differs there. Database contents are moved separately as `.sql`; passwords are never stored in the folder.
- **Everything within reach:** Open the site, folder, terminal, VS Code or phpMyAdmin from the project card and its menu, and arrange projects by dragging, as a grid or a list.
- **Full site backup:** Package a project with its files, dependencies, server configs and database dumps into a single `.zip`.

### Databases

- **MySQL and MariaDB side by side:** Install several versions; every release series keeps its own data.
- **Move databases between versions and engines:** Switching can copy your databases to the new version, even from MySQL to MariaDB or back. The original stays where it was as a safety copy.

### Code & Deploy

- **FTP, FTPS & SFTP:** Upload and download projects in a two-pane file browser with drag and drop, progress and conflict handling. Move and copy files on the server, or connect to any server without a project. Passwords are encrypted with your Windows account.
- **Built-in code editor:** Edit local files, server files and `php.ini` with syntax highlighting, search and unsaved-change protection.

### Server Settings Without the Guesswork

- **Modules, PECL & visual `php.ini`:** Toggle Apache modules, install PHP extensions that match your PHP build (`redis`, `xdebug`, `imagick`, `apcu`, etc.), and tune `php.ini` with a form, development and production profiles, or the full file.
- **Safe by default:** Apache configurations are checked before they are applied, and a damaged project list is restored from its latest good copy.
- **Readable logs:** Highlighted errors and warnings, search, and export.

---

## Download & Quick Start

1. Download the latest **`launchpad.exe`** (or portable `.zip`) from the [Releases](https://github.com/ifrocket/launchpad/releases) page.
2. Place it in a dedicated folder (e.g., `C:\Tools\ifrocket.launchpad\`) and run `launchpad.exe`.
3. Click **Install with Recommended Settings** on the Dashboard (or install individual Apache, PHP, MariaDB/MySQL, and phpMyAdmin versions as needed).

### Updating Without Losing Your Sites
- **In-App Updates:** When a new release is published here, **ifrocket.launchpad** notifies you automatically (configurable in *Settings*) and lets you update & restart in one click.
- **Manual Updates:** Close running services via the tray menu (*Stop all services and quit*), replace the old `.exe` with the new `launchpad.exe`, and launch again — your `runtime/` binaries, databases, `www/`, and virtual hosts remain completely untouched.

---

## System Requirements

- **OS:** Windows 10 / Windows 11 (x64)
- **Runtime:** Microsoft Edge WebView2 & Visual C++ Redistributable x64 (1-click installable from inside the app if missing)

---

## Links & License

- **Website:** [https://ifrocket.com/launchpad](https://ifrocket.com/launchpad)
- **Releases & Changelog:** [https://github.com/ifrocket/launchpad/releases](https://github.com/ifrocket/launchpad/releases)
- **License:** [MIT License](LICENSE) — Licensed by **ifrocket** ([https://ifrocket.com](https://ifrocket.com))
