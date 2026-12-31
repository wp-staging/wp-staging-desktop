<div align="center">

<img src="assets/logo.png" alt="WP Staging Desktop logo" width="120" />

# WP Staging Desktop

### Run WordPress, PHP frameworks and static sites locally

Create a WordPress site or restore a downloaded backup **for free**. With **Developer or Agency**, you can also use your preferred PHP framework or turn a WordPress site into static HTML.

Open your project in Claude Code, Codex or Cursor. Give your AI coding agent the local URL and check its changes in your browser.

[![Download Free](https://img.shields.io/badge/Download-Free-2ea44f?style=for-the-badge)](https://github.com/wp-staging/wp-staging-desktop/releases/latest)
&nbsp;
[![Platforms](https://img.shields.io/badge/macOS%20·%20Linux%20·%20Windows-blue?style=for-the-badge)](https://github.com/wp-staging/wp-staging-desktop/releases/latest)
&nbsp;
[![License](https://img.shields.io/badge/License-Source--Available-lightgrey?style=for-the-badge)](LICENSE.md)

**[Download](https://github.com/wp-staging/wp-staging-desktop/releases/latest)** · **[Landing page](https://wp-staging.com/desktop)** · **[Documentation](docs/)** · **[Support](https://wp-staging.com/support/)**

</div>

---

<div align="center">

<a href="https://wp-staging.com/desktop/create-site-demo.mp4"><img src="https://wp-staging.com/desktop/og-wp-staging-desktop.png" alt="Watch: clone a live WordPress site to your machine in about a minute" width="760" /></a>

<sub>▶ <strong>Watch the demo</strong> — a live site cloned to a local copy in about a minute.</sub>

</div>

## Run a PHP project without WordPress

With a **Developer or Agency** license, choose **Add Site → Plain PHP site**. Desktop sets up PHP, a web server, HTTPS and an empty database. Bring your own PHP code or use a framework such as Laravel, Symfony, CodeIgniter or CakePHP.

Install your project’s dependencies and configure the web server to serve the framework’s public directory. For Laravel and Symfony, that’s `public/`. Use local credentials for your database and any external services.

## Turn a WordPress site into a static website

Edit your pages in WordPress. With **Developer or Agency**, open the running site in Desktop and choose **Overview → Export static website**. Upload the exported HTML, CSS, JavaScript and media files to a static host. You can keep editing the local WordPress site and export it again when you make changes.

WordPress search, comments, forms and login need a server and won’t work in the static copy.

## Test a change with your AI coding agent

Suppose a search for a product that doesn’t exist returns your entire catalog. Open the local project in your coding tool and give it a task like this.

> Write a test that expects zero results for a product name that doesn’t exist. Run it, fix the search and run it again.

Open the local site in your browser. Try a made-up name, then search for a product you know is there.

## ⭐ Clone a production site to your machine, for free

From live site to local copy in four steps. Free, no account needed:

| | |
|---|---|
| **1. Create a backup** | On the live site, make a portable `.wpstg` file with the free [WP Staging plugin](https://wordpress.org/plugins/wp-staging/) from wordpress.org. |
| **2. Add a site** | In WP Staging Desktop, choose **Restore from backup**. |
| **3. Pick the `.wpstg` file** | Select the backup from your disk. (Pro can import straight from a backup URL.) |
| **4. Your site is ready** | Open it in the browser, or jump into `wp-admin` with **one-click auto-login**. |

The restored site runs locally with its files, database, plugins, themes and uploads.

### Test a backup in Sandbox

**Sandbox** is on by default for new WordPress sites and when you reset a site with a backup. It blocks outbound connections except to hosts you explicitly allow. Mailpit catches outgoing email. If Mailpit is off, the site discards it.

A standalone `wpstaging restore` leaves the site’s Sandbox settings unchanged. Enable Sandbox and check allowed hosts before you restore.

Use the **Sandbox** switch on **Overview** when you need to download updates. **Pull from production** starts online. Sandbox is unavailable for plain PHP sites and sites with an external database.

<div align="center">

<img src="assets/screenshot-restore.png" alt="Restore from backup: pick a .wpstg file and WP Staging Desktop builds a local site" width="820" />

<sub>Add a site from a <code>.wpstg</code> backup.</sub>

</div>

## Why you'll want it

- 🚀 **Real sites in ~60 seconds.** Spin up a live-site copy or a clean install without configuring Docker by hand.
- 🧪 **Test risky changes safely.** Try plugin updates, PHP upgrades, or WooCommerce changes on a local copy, never on the revenue-generating store.
- 🔀 **Switch PHP versions per site.** Check compatibility across PHP 7.4–8.4 with a click.
- 🐳 **Docker you actually own.** Standard containers with readable docker-compose files that are yours to edit and reuse.
- 📴 **Works offline.** After install, your local work keeps going without any remote service.
- 🗂️ **Everything in one place.** Production copies, restored backups, compatibility tests, and clean installs, side by side.
- 🤖 **Automate setup with WP Staging CLI.** With Developer or Agency, run `wpstaging add app.local --skip-wordpress` to create a PHP site from the terminal.

<div align="center">

<img src="assets/screenshot-sites.png" alt="WP Staging Desktop Sites list showing several local WordPress sites side by side" width="820" />

<sub>All your local sites, side by side.</sub>

</div>

## Free vs Pro

Create and restore local WordPress sites, switch PHP versions and sign in to `wp-admin` for free. Developer and Agency also include plain PHP sites and WP Staging CLI.

<div align="center">

<img src="assets/screenshot-site-detail.png" alt="Site detail view with wp-admin auto-login, PHP and WordPress version, and reset controls" width="820" />

<sub>Manage each local site: one-click <code>wp-admin</code> auto-login, PHP/WordPress versions, and reset. Free-tier sites start without Pro.</sub>

</div>

| Feature | Desktop (Free) | Developer or Agency |
|---|:---:|:---:|
| Create local WordPress sites | ✅ | ✅ |
| Switch PHP versions per site | ✅ | ✅ |
| Docker-based local environments | ✅ | ✅ |
| Restore local `.wpstg` backups | ✅ | ✅ |
| Isolate a WordPress site with Sandbox | ✅ | ✅ |
| Export a site as static HTML | — | ✅ |
| Create PHP sites without WordPress | — | ✅ |
| Automate site creation with WP Staging CLI | — | ✅ |
| Import a backup from a URL | — | ✅ |
| Connect to a live site and pull its data | — | ✅ |
| Deploy local changes to production | — | Push coming soon |
| Cloud backup workflows | — | ✅ |
| Support | Community | Priority |

**[Compare Free vs Pro →](https://wp-staging.com/desktop)** · **[Get WP Staging Pro →](https://wp-staging.com)**

## Why local, not host staging?

Staging tools inside a hosting account are convenient, but they stay remote and host-bound. WP Staging Desktop gives you a workflow you own:

| Host staging | WP Staging Desktop |
|---|---|
| Lives inside the hosting account | Runs on your machine |
| Usually remote only | Fully local environment |
| Host-dependent | Host-independent |
| Limited local debugging | Full debugging with your own tools |
| Hard to move between hosts | Portable `.wpstg` backup workflows |

## Installation

Download the installer for your platform from the **[Releases page](https://github.com/wp-staging/wp-staging-desktop/releases/latest)**.

### macOS
1. Download `wpstaging-desktop-{version}-mac-universal.dmg`.
2. Open the DMG and drag **WP Staging Desktop** into Applications.
3. Launch it from Applications. The app is signed with a Developer ID and notarized by Apple, so Gatekeeper opens it without warnings.

Runs natively on both Intel and Apple Silicon.

### Linux
1. Download `wpstaging-desktop-{version}-linux-x64.AppImage`.
2. Make it executable: `chmod +x wpstaging-desktop-*.AppImage`.
3. Run it: `./wpstaging-desktop-*.AppImage`.

Portable, no installation step needed.

### Windows
1. Download `wpstaging-desktop-{version}-win-x64-setup.exe` (installer) or `wpstaging-desktop-{version}-win-x64-portable.exe` (no installation needed).
2. Run the file and follow the steps.

If Microsoft SmartScreen shows a warning, click **More info**, then **Run anyway**. This is normal for a new app until it builds up a reputation with Microsoft.

### First launch
The first time you open the app, it downloads the wpstaging engine, the local component that powers site creation and management, and saves it to your user folder. You'll see a one-time progress screen. No administrator password is needed, and the engine reinstalls automatically if the file ever goes missing.

## Built on proven technology

WP Staging Desktop uses the same backup and restore engine as the [WP Staging plugin](https://wordpress.org/plugins/wp-staging/), refined for years on production WordPress sites.

<div align="center">

| 2,000+ | PHP 7.4–8.4 | ~12 hrs | 100,000s |
|:---:|:---:|:---:|:---:|
| automated tests | version coverage | release validation | WordPress installs |

</div>

## The WP Staging ecosystem

| | |
|---|---|
| **[WP Staging plugin](https://wordpress.org/plugins/wp-staging/)** | Free on wordpress.org. Creates the portable `.wpstg` backups on your live site, the starting point of the clone workflow. |
| **WP Staging Desktop** | Manage local WordPress sites and PHP projects in one app. |
| **[WP Staging Pro](https://wp-staging.com)** | Connects local development to production: pull live data, remote backups, cloud workflows. Bundled Pro plugin included. |
| **[WP Staging CLI](https://github.com/wp-staging/wp-staging-cli-release)** | The engine under Desktop, also usable standalone for scripted site creation in CI and AI agent workflows. |

## Requirements & documentation

- **[System Requirements](docs/SYSTEM-REQUIREMENTS.md)**: supported operating systems, Docker, hardware, and common problems.
- **[FAQ](docs/FAQ.md)**: frequently asked questions for end users.

## Support

Need help? Visit **[wp-staging.com/support](https://wp-staging.com/support/)**.

## License

Use of the official application is governed by the [End User License Agreement](EULA.md). The WP Staging Desktop GUI source code is source-available under the WP STAGING Desktop GUI Source-Available License (see [`LICENSE.md`](LICENSE.md) and [`NOTICE.md`](NOTICE.md)). The WP Staging Desktop Core (WP Staging Engine), license validation logic, entitlement system, activation service, update service, Pro feature execution logic, official distributed binaries, and cloud services are proprietary components. Third-party components remain governed by their own licenses. A valid [WP Staging Agency or Developer license](https://wp-staging.com) unlocks Pro features. See your license agreement at [wp-staging.com](https://wp-staging.com) for terms.

<div align="center">

**Start your next local project.**

[![Download Free](https://img.shields.io/badge/Download-Free-2ea44f?style=for-the-badge)](https://github.com/wp-staging/wp-staging-desktop/releases/latest)

Available for macOS, Windows, and Linux. Free version included.

</div>
