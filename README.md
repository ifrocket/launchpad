# ifrocket.launchpad

**A fast, portable, zero-bloat local web development server for Windows.**

Built by [ifrocket](https://ifrocket.com/launchpad), **ifrocket.launchpad** gives PHP & database developers a clean, modern alternative to Docker or heavy legacy stacks — with no Windows Registry clutter, no orphan background processes, and everything neatly isolated in portable directories.

---

## Why ifrocket.launchpad?

- **Portable & Clean by Design:** Runs directly from any folder. All server binaries, databases, logs, and configs stay inside `runtime/`, while your default web root lives cleanly beside it in `www/` (or anywhere on disk, such as `D:\sites`).
- **One-Click Recommended Stack:** Automatically downloads and configures the latest **Apache HTTP Server**, **PHP 8.5** (with multi-version PHP support & instant switching), **MariaDB** (plus optional **MySQL**), and **phpMyAdmin**.
- **Projects with Local Domains:** Create a project in one step: a local domain (like `blog.test`), its folder, an optional MySQL/MariaDB database, automatic Apache vhost generation and marker-safe Windows `hosts` updates. Project cards open the site, folder, terminal, VS Code or phpMyAdmin with one click.
- **Modules, PECL & Visual `php.ini`:** Toggle Apache modules (validated with `httpd -t` before reload), install ABI-matched PHP extensions (`redis`, `xdebug`, `imagick`, `apcu`, etc.), and tune `php.ini` using presets or raw editing.
- **FTP, FTPS & SFTP with a Code Editor:** Upload and download projects in a two-pane file browser, and edit local or server files in a built-in editor with syntax highlighting and search.
- **Full Site Backup Export:** Package any virtual host together with its files, dependencies, server configs, and SQL database dumps into a single portable `.zip`.
- **Smart System Tray & Fluent Desktop UI:** Lightweight control panel with Light/Dark themes, English, Turkish, Russian, German, French and Spanish localization, live RAM/CPU metrics, `Ctrl+K` command palette, log export, and built-in update notifications.

---

## Download & Quick Start

1. Download the latest **`ifrocket-launchpad.exe`** (or portable `.zip`) from the [Releases](https://github.com/ifrocket/launchpad/releases) page.
2. Place it in a dedicated folder (e.g., `C:\Tools\ifrocket.launchpad\`) and run `ifrocket-launchpad.exe`.
3. Click **Install with Recommended Settings** on the Dashboard (or install individual Apache, PHP, MariaDB/MySQL, and phpMyAdmin versions as needed).

### Updating Without Losing Your Sites
- **In-App Updates:** When a new release is published here, **ifrocket.launchpad** notifies you automatically (configurable in *Settings*) and lets you update & restart in one click.
- **Manual Updates:** Close running services via the tray menu (*Stop all services and quit*), replace `ifrocket-launchpad.exe` with the new version, and launch again — your `runtime/` binaries, databases, `www/`, and virtual hosts remain completely untouched.

---

## System Requirements

- **OS:** Windows 10 / Windows 11 (x64)
- **Runtime:** Microsoft Edge WebView2 & Visual C++ Redistributable x64 (1-click installable from inside the app if missing)

---

## Links & License

- **Website:** [https://ifrocket.com/launchpad](https://ifrocket.com/launchpad)
- **Releases & Changelog:** [https://github.com/ifrocket/launchpad/releases](https://github.com/ifrocket/launchpad/releases)
- **License:** [MIT License](LICENSE) — Licensed by **ifrocket** ([https://ifrocket.com](https://ifrocket.com))
