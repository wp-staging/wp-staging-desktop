## v1.9.0 (2026-12-31)

- **New:** A short in-app question asks happy users for a GitHub star and others for feedback (#260).
- **New:** Sites can now run in the sandbox, so a restored backup cannot send real email or reach the internet. New sites start in it (#264).
- **New:** The site row menu now offers Open wp-admin, which signs you in with the one-click auto-login link (#277).
- **Enh:** Results and errors now show next to the action or in the terminal, not in a popup over the middle of the window (#260).
- **Enh:** Desktop now updates older engines to v1.21.0 or newer at startup so you can use Sandbox (#283).
- **Fix:** On Mac the app logo no longer sits right against the window buttons (#249).
- **Fix:** Restoring an encrypted backup now shows a clear message on how to restore it (#259).
- **Fix:** The app no longer shows Docker as stopped or not installed when the Docker check is slow (#263).
- **Dev:** The app now tells the engine its version, so a later engine can keep the old behavior for older app releases (#269).
- **Dev:** Regenerating the screenshots on another Mac now marks only the ones that really changed (#258).

## v1.8.0 (2026-11-02)

- **New:** Create a plain PHP site without WordPress (#227).
- **New:** Export a running site as a static website that any web host can serve (#239).
- **Enh:** A backup restore can now replace other hosts, such as a CDN, or keep some URLs as they are (#238).
- **Enh:** Fast mode can now be turned off when adding a site on Windows (#224).
- **Enh:** A backup URL with an untrusted certificate can now be used to create or reset a site (#223).
- **Enh:** Updated the app core with the latest security fixes. The app now needs macOS 13 or newer (#213).
- **Enh:** Version 1.7.1 is the last version for macOS 11 and macOS 12. Macs on 11 or 12 no longer get update offers (#213).
- **Dev:** Update Electron to v44 (#213).

## v1.7.1 (2026-10-05)

- **Enh:** The app now reports which operating system version it runs on, so we know which macOS, Windows and Linux versions to keep supporting (#217).

## v1.7.0 (2026-09-29)

- **New:** Sites can now run on Apache instead of NGINX. Pick it when creating a site, or switch an existing site (#191).
- **New:** Sites can now run MySQL or another MariaDB version. Pick it when creating or resetting a site (#195).
- **Enh:** The HTTP, HTTPS, database and Mailpit ports and the Container IP can now be changed on the site page (#200).
- **Enh:** The Sites list and the site detail page now show whether each site runs on NGINX or Apache (#191).
- **Enh:** The app now needs wpstaging engine v1.16.0 or newer (#191).
- **Enh:** The app now warns before creating a site if another program is using port 80 or 443 (#114).
- **Enh:** The Diagnose tab now shows if ports 80 and 443 are free (#114).
- **Enh:** Support reports now show who owns each site folder and its permissions (#63).
- **Fix:** The app no longer freezes when the wpstaging engine prints a very long line (#196).
- **Fix:** A new site that runs on a different port now shows and opens the right address, port included (#114).
- **Dev:** Regenerating the screenshots now rewrites only the ones that really changed, so a pull request shows what it altered (#197).
- **Dev:** `make dist-win-unsigned` now works on Apple Silicon Macs (#202).

## v1.6.0 (2026-09-02)

- **New:** An Open Shell button opens a command line inside the site, where the WordPress files are (#130).
- **New:** When you create a site, you can now store its database in a Docker volume, which is faster on Docker Desktop (#128).
- **Enh:** Remote Sync now opens directly on the site, instead of landing on the WordPress dashboard first (#173).
- **Enh:** The app now needs wpstaging engine v1.15.0 or newer and updates an older engine at startup (#173).

## v1.5.0 (2026-08-25)

- **Enh:** The Sites and Containers pages now have a search box and show 20 rows per page (#71).
- **Enh:** Terminal output and saved logs now mask the WP Admin auto-login link (#147).
- **Enh:** Copy and reveal icons next to site details are now always visible, instead of only appearing on hover (#166).
- **Fix:** Pro features are now locked once a license expires, matching the message on the License page (#146).
- **Fix:** Entering an expired license key now shows the expired state right away, without restarting the app (#156).
- **Fix:** A license error is no longer hidden when the page cannot show the expired state itself (#157).
- **Fix:** The certificate check now finishes on installs with many sites, so the certificate state shows again (#149).
- **Fix:** Diagnose can now move a site to a free address when another container is using the one it has (#151).
- **Fix:** The License page now shows the plan name right after registering, and no longer repeats the word "License" in it (#162).

## v1.4.0 (2026-08-11)

- **New:** Add Site has a third option, Pull from production. It creates a local site with WP Staging Pro ready, and tells you where to find Remote Sync to copy your live site into it (#142).
- **New:** Every site now has a Pull from production action, on the site page and in the site row menu. With a Developer or Agency license it signs you in to that site's WP Admin, where WP Staging → Remote Sync copies your live site in (#142).
- **Enh:** The Pro page now explains what you get before it asks for a license key. It opens with the main benefit and a Get Developer button you can see without scrolling (#142).
- **Enh:** The site page now shows what production workflows do for you, instead of only offering to install a plugin. With a license it shows WP Staging Pro as active and opens WP Admin, where Remote Sync lives (#142).
- **Enh:** Pasting a backup URL without a license now explains the paid feature in a calm panel, instead of a red error that made it look like you typed something wrong. Until you paste one, the field simply says that local restores are free (#142).
- **Enh:** Without a license, the License menu item is now called Pro, so it is clear where to look before you buy (#142).
- **Fix:** The license key field showed an example key in a format we never use, which made a correct key look wrong. It now shows the real length and shape (#142).
- **Enh:** The terminal now describes the WP Staging CLI while it is still empty, so you can see what the command line adds (#142).
- **New:** A Sync Subsites button makes subsites added in wp-admin work in the browser (#141).
- **Enh:** Installing WP Staging Pro now shows which site is being set up and how far along the run is (#124).
- **Enh:** The WP Staging Pro install can now be hidden and keeps running in the background, with progress in the footer (#143).
- **Enh:** The app now needs wpstaging engine v1.14.0 or newer and updates an older engine at startup. This keeps the subsite addresses of a multisite network when you switch Adminer, Mailpit or Magic Link on or off (#134).
- **Fix:** The WP Staging Pro prompt now says that every site is set up again and restarts briefly (#124).
- **Fix:** A failed WP Staging Pro install now names the site and the reason, instead of a message that disappears (#143).
- **Fix:** Installing WP Staging Pro no longer starts over from the first site when the hosts file needs a password (#143).
- **Fix:** Add Site, New blank site can now add subdomains to a multisite network (#139).
- **Fix:** A damaged wpstaging engine now shows a clear error instead of leaving the app quietly ignoring every action (#133).
- **Fix:** On Linux, a damaged wpstaging engine now explains the problem instead of showing a confusing system message (#137).
- **Dev:** The type check now works. It checked no files before, so errors could slip into a release (#139).
- **Dev:** Run the automated tests on Linux, macOS, and Windows to catch problems that only appear on one system (#132).

## v1.3.0 (2026-08-03)

- **New:** WP Staging Desktop can now update itself. It checks for a new version and installs it with a Download and a Restart click (#104).
- **Enh:** Logs on the Diagnose & Logs tab are now safer. The site install log can no longer be deleted, and clearing the application log asks you to confirm first (#117).
- **Enh:** The footer now shows the Desktop and Engine versions at a glance, without hovering (#115).
- **Enh:** The site's install log is now saved. View it on the Diagnose & Logs tab, or attach it to a support ticket (#100).
- **Enh:** The Diagnose & Logs tab now also shows the application log, and a failed site creation or reset keeps its log for later (#100).
- **Enh:** Links inside notification messages are now clickable and open in your browser, so you no longer need to copy them by hand (#108).
- **Enh:** The wpstaging engine update now shows its progress inside the notifications panel, so the rest of the app stays usable (#104).
- **Enh:** A new Download again switch downloads the backup file again instead of reusing the copy already on your computer. It only shows up when there is an old copy to reuse, and an information icon explains what it does (#123).
- **Enh:** A restore that skipped subsites now shows a clear warning with the reasons, instead of reporting full success (#111).
- **Enh:** Sites the desktop app manages now identify themselves to the WP Staging plugin, so upgrade links point to the right place (#125).
- **Fix:** The backup file location is now hidden in the site form and progress window, so screenshots cannot reveal it (#119).
- **Fix:** Passwords and license keys are no longer shown in the command output or in saved logs (#119).
- **Fix:** The wpstaging engine update no longer offers an older version or replaces a newer engine with an older one (#122).

## v1.2.2 (2026-07-20)

- **Enh:** The Update button in notifications now downloads and installs the wpstaging engine directly (#94).
- **Fix:** The footer disk indicator now matches the used space your operating system reports. It was too low before (#84).
- **Fix:** The "Release notes" link in notifications now opens the wpstaging engine release notes (#95).
- **Fix:** The License page no longer shows a renewal notice until the license has actually expired (#85).
- **Fix:** The Site Name field no longer drops everything after the first dot when creating a site (#97).
- **Dev:** Build files from the release workflow are now kept for one day instead of two weeks, since the installers are already published as release downloads (#102).

## v1.2.1 (2026-07-12)

- **Enh:** Missing Docker images are now downloaded at startup, before the sites load (#90).
- **Fix:** After a restore, the "Site Ready" dialog no longer shows login details that may not work (#87).
- **Fix:** Confirmation dialogs now show the explanation above the question, making the action being confirmed clear (#88).

## v1.2.0 (2026-07-03)

- **New:** WP Staging Desktop is now available for Windows. Each release ships an installer and a portable app (#77).
- **New:** Hovering the footer Disk indicator shows WP Staging's disk use, split across Docker and each site, with a total (#2).
- **New:** Report a bug, suggest an improvement, or contact support from inside the app, via a Help button, link, or menu (#42).
- **New:** Bug reports can attach optional diagnostics and logs, previewed before sending. Secrets are never included (#42).
- **New:** Add an About window showing the app version, platform, Docker status, and license state (#42).
- **New:** Add an "Open Adminer" quick action on the site page. The tile dims when Adminer is disabled (#29).
- **New:** "Open wp-admin" now signs you in automatically. It falls back to the login page if auto-login is off (#29).
- **New:** Add a toggle to enable or disable Adminer on the site's Database tab (#29).
- **New:** Add a toggle to enable or disable Mailpit on the site's Network tab (#29).
- **New:** Add a toggle to enable or disable wp-admin auto-login on the site's Overview tab (#29).
- **New:** Automatically update the wpstaging engine when it's older than what this app supports (#29).
- **New:** Create subdomain multisites from the site form, with optional pre-filled subsite hostnames (#29).
- **New:** Add a "Reset Site" action that reinstalls WordPress, optionally restoring from a backup (#29).
- **New:** The site name you type is now saved as a friendly label shown throughout the app (#30).
- **New:** Rename a site from the Site Detail header with an inline edit affordance (#30).
- **Enh:** Notifications now show only announcements meant for the desktop app and its version. Dismissed ones stay hidden (#73).
- **Enh:** Free-tier users can now restore a site from a local backup file. Downloading one from the web still needs a paid license (#51).
- **Enh:** Free-tier access now renews automatically, so the free features keep working when the app stays open (#52).
- **Enh:** The License page now explains what a WP Staging Pro Agency or Developer license adds to Desktop, with a clearer activation form, plain-language Pro benefits, and a short Free vs Pro comparison.
- **Enh:** The Add Site window is simpler: start with a name, see the address fill in, pick PHP and WordPress from chips (#2).
- **Enh:** Green success pop-ups are gone -- the screen just updates, so the app is quieter. Only errors still appear (#48).
- **Enh:** Start, Stop, Restart, and bulk actions no longer dim the window with a dialog. A button spinner shows progress (#48).
- **Enh:** The Sites page Refresh button now re-checks every running site, showing "Checking status..." on each card (#48).
- **Enh:** When Adminer or Mailpit is off, hovering its tile tells you where to turn it back on (Database or Network tab) (#48).
- **Enh:** The header is calmer -- the badge now reads "Docker", and the top-nav title shrinks as the window narrows (#48).
- **Enh:** The License Key field is now only as wide as the key instead of stretching across the whole panel (#48).
- **Enh:** The play arrow on the Start button is larger so it's easier to see (#48).
- **Enh:** The "Site Ready" Admin link now signs you in automatically, just like "Open wp-admin" (#35).
- **Enh:** Launching the app a second time now brings the existing window forward instead of opening another copy (#20).
- **Enh:** Only ask for your administrator password once per session instead of for every action that needs it (#20).
- **Enh:** Add a "Get a license" link on the License page when no license is active or expired (#22).
- **Enh:** Add a Backup Directory setting on the License page to choose where backups are stored (#17).
- **Enh:** Show a friendlier empty state on the Sites and Containers lists instead of a red error line (#22).
- **Enh:** Notifications now appear centered and larger for better visibility (#22).
- **Enh:** Opening the notifications panel now clears the bell's unread badge for messages you've read. Important alerts and available updates keep it lit until you act on them.
- **Enh:** License terminal shows certificate verdict, trust stores, and per-site cert status (#22).
- **Enh:** Hide the top menu bar by default on Linux and Windows. Press Alt to reveal it (#22).
- **Enh:** Use NGINX in all visible labels and messages (#22).
- **Enh:** Canceling site creation now lets the wpstaging engine clean up the half-created site before exit (#18).
- **Enh:** Show a friendlier message when the download server is busy during the wpstaging engine install (#22).
- **Enh:** Refer to the wpstaging engine consistently on the onboarding screen and drop developer jargon (#22).
- **Enh:** Update the wpstaging engine in place instead of a second copy. Asks for your administrator password if needed (#22).
- **Enh:** Show a full-screen overlay while a site is being deleted or its services are being reconfigured (#29).
- **Enh:** Mailpit quick action now dims when Mailpit is disabled for the site (#29).
- **Enh:** Use the right file manager name on each system: Finder on macOS, Explorer on Windows, Folder elsewhere (#29).
- **Enh:** Tidy up label capitalization on the site detail tabs and the Danger Zone heading (#29).
- **Enh:** Polish the onboarding screen with clearer wording and a longer pause on the "Done" message (#29).
- **Enh:** Service toggles now show an error message when a change fails (#29).
- **Enh:** "Open wp-admin" no longer pops a stray browser tab if you leave the site before the URL is ready (#29).
- **Enh:** Standardize the sidebar and header button to "Create Site" so it matches the modal heading (#29).
- **Enh:** Always create local sites over HTTPS, and remove the redundant HTTPS toggle (#29).
- **Enh:** Restart and Reconfigure dialog text on the Containers page now reflects whether stopped sites are included too (#22).
- **Enh:** Pause the auto-refresh on the Containers page while a Restart or Reconfigure is in flight so it finishes faster (#22).
- **Enh:** Refresh button on the Containers page no longer spins during the initial page load (#22).
- **Enh:** Reset Complete dialog now has Open and Close buttons matching the Site Ready dialog (#22).
- **Enh:** Cancel button moves to the top of the Create Site and Reset Site dialogs while they're running (#22).
- **Enh:** Give Docker up to 15 minutes to start before giving up, so a slow first start no longer fails too early (#22).
- **Enh:** Restarting a site from the Sites list now shows a full-screen progress overlay, the same as Start and Stop (#22).
- **Enh:** Progress overlays no longer repeat the "please wait" line, so the message stays short and clear (#22).
- **Fix:** Settings certificate authority actions now show the real error in the terminal panel when they fail, instead of only the command line (#61).
- **Fix:** The Sites and Containers pages no longer stay stuck on a loading spinner after you close the app window and reopen it from the dock (#59).
- **Fix:** Captions and descriptions show at their intended smaller size, no longer forced to full size by a global style (#48).
- **Fix:** The actions menu on the bottom site no longer opens off-screen -- it flips upward when there isn't room below (#48).
- **Fix:** Raised the minimum window width so the Add Site button can no longer be cut off when the window is made small (#48).
- **Fix:** Cards across the app now share one style with a 1px border and no shadow, fixing a faint ring in dark mode (#48).
- **Fix:** Restoring a backup now writes to a known folder regardless of how the app was launched (#17).
- **Fix:** Clicking an external link brings your default browser to the foreground on Linux (#22).
- **Fix:** The "untrusted certificate" warning after creating a site now reflects the new site's own cert (#22).
- **Fix:** Canceling a license deactivation shows a brief toast instead of a red alert (#22).
- **Fix:** Reinstall the wpstaging engine if it is removed, instead of falsely reporting Docker as not installed (#22).
- **Fix:** Site service toggles no longer hang waiting for a hidden confirm prompt (#29).
- **Fix:** Reopening a site no longer flips a recently-enabled service back to disabled (#29).
- **Fix:** The Multisite label on the site list survives an app restart (#29).
- **Fix:** Create-site checklist no longer marks "Updating hosts file" as done before the hosts file is actually updated (#29).
- **Fix:** Bulk Start All / Stop All progress now shows the live counter instead of freezing on the first site (#22).
- **Fix:** Delete Site and Reset Site buttons no longer require the site to be running (#22).
- **Fix:** Site names with underscores or punctuation no longer break site creation (#22).
- **Fix:** Canceling an inline site rename now actually stops it, instead of letting the rename finish silently (#22).
- **Fix:** Per-site Start, Stop, Restart, and Delete buttons stay disabled while a Start All or Stop All is in progress (#22).
- **Fix:** Reset Site download panel no longer flickers when you reopen Reset soon after a previous download finished (#22).
- **Fix:** Multi-label site names like `foo.example.local` now show all parts -- "Foo Example" instead of just "Foo" (#22).
- **Fix:** Backup download bar no longer freezes at 0% when the backup is already cached locally (#22).
- **Fix:** Restoring a backup no longer floods the modal log with per-file extraction percentages (#22).
- **Fix:** The Docker requirements screen no longer flashes for a moment before the main window when you open the app (#22).
- **Fix:** Older sites that cannot use wp-admin auto-login now show a one-click Repair option instead of a broken sign-in (#38).
- **Fix:** Free-tier users who enter a remote backup URL now see a clear message that remote URLs need a valid license (#64).
- **Fix:** The Restore from backup field now rejects any value that is not a .wpstg file, instead of starting a failed restore (#66).
- **Fix:** The app now checks that a local backup file exists before it starts a restore, so wrong paths are caught early (#67).
- **Dev:** Terser minification on bundles, plus a bundled window icon for taskbar visibility (#22).
- **Dev:** Remove macOS loopback IP alias workaround now that CLI v1.8.0+ creates aliases natively (#23).
- **Dev:** Ensure Windows release builds always use fresh dependencies (#21).
- **Dev:** Ship LICENSE and NOTICE files inside the packaged app and copy them to the public release repo (#29).
- **Dev:** Mock API handles `reconfigure` and `magic-link` so toggles and Open wp-admin work in dev mode (#29).
- **Dev:** Extract the create-site progress UI into a shared component reused by the reset-site flow (#29).
- **Dev:** Bulk and engine actions abort cleanly when leaving the page mid-run (#22).
- **Dev:** Make the onboarding end-to-end test reliable on machines that already have the wpstaging engine installed (#41).
- **Dev:** Move the free-tier signing key into a compiled native addon so the app no longer ships it as readable text (#54).

## v1.1.0 (2026-04-24)

- **New:** WP Staging Desktop design with switchable topnav and sidebar layouts (#2).
- **New:** Brand-token CSS with gradient, grey scale, semantic surfaces, and typography (#2).
- **New:** Empty state page shown when no sites are registered (#2).
- **New:** Redesigned site list cards with status rail, multisite tag, and inline PHP/WP info (#2).
- **New:** Containers page table replacing the status page (Container/Image/Status/Ports columns) (#2).
- **New:** Site detail page with quick actions grid, overview/database/PHP/network tabs, and danger zone (#2).
- **New:** Create site modal with form, progress, and done steps, replacing the add site page (#2).
- **New:** Terminal drawer redesign with color-coded log lines and inline copy/clear buttons (#2).
- **New:** Toast notifications for start, stop, delete, and create actions (#2).
- **New:** Local certificate authority management with install and status IPC handlers (#2).
- **New:** First-run Docker requirements walkthrough with a single Start Docker button (#2).
- **New:** Clickable site and wp-admin URLs on the Site Ready screen (#2).
- **New:** Glass-style dock icon that reads well in light and dark docks (#2).
- **New:** Vitest unit suite and Playwright E2E suite (#2).
- **Enh:** Consume structured --json output from CLI v1.9.0+ via typed CliEvent payloads (#2).
- **Enh:** Terminal panel shows formatted human-readable text derived from message events (#2).
- **Enh:** macOS sudo prompts handled in the main process via osascript, not a modal dialog (#2).
- **Enh:** Reliable Docker detection when the app is launched from Finder or the Dock (#2).
- **Enh:** Paused Docker Desktop is shown as its own state with a dedicated Open Docker Desktop action (#2).
- **Enh:** Site list stays visible when Docker is stopped or paused (#2).
- **Enh:** Automatic health checks for running sites on launch and right after a site is created (#2).
- **Enh:** Create form validates the local domain up front (TLD support, hostname format) (#2).
- **Enh:** Domain autocomplete keeps CLI-accepted TLDs (.local/.test/.dev/.example) or falls back to .local (#2).
- **Enh:** Rapid Start/Stop clicks queue up FIFO instead of cancelling each other (#2).
- **Enh:** Site status flips the moment a start/stop finishes, not at the next poll cycle (#2).
- **Enh:** Background polling pauses while the app window is hidden (#2).
- **Enh:** Terminal panel rendered as a block-based execution log with per-command copy buttons (#2).
- **Enh:** Terminal buffer is capped so long sessions cannot grow memory unbounded (#2).
- **Enh:** Footer stats split containers RAM from desktop RAM and expose the app version (#2).
- **Enh:** Sensitive backup URLs are redacted from the on-screen log (#2).
- **Fix:** Containers stuck in the Created state after a start are recovered automatically (#2).
- **Fix:** A superseded CLI process no longer leaks an exit event that clobbered UI state (#2).
- **Fix:** Stale Start Docker prompts no longer appear in the packaged app (#2).
- **Fix:** Phantom rows on the Containers page in the packaged app are gone (#2).
- **Fix:** Hosts file is no longer rewritten on every start/stop/restart -- only on add/remove (#2).
- **Fix:** macOS DMG opens at 540x380 with icons positioned correctly and the right app name (#2).
- **Fix:** Light-mode styling polished for the Requirements hero (#2).
- **Fix:** Windows PATH handling in the runtime detector no longer corrupts drive-letter entries (#2).
- **Fix:** Site credentials (admin password, database passwords) are no longer cached in browser storage (#2).
- **Dev:** Notarization pre-flight fails fast on 401/403 instead of after the full signed build (#2).

## v1.0.0 (2026-02-15)

- **New:** SolidJS/TypeScript rewrite with electron-vite.
- **New:** Docker Desktop-inspired UI with dark sidebar, terminal panel, and status bar.
- **New:** Real-time terminal output with ANSI stripping and 50ms buffering.
- **New:** Interactive prompt detection with modal dialog.
- **New:** Dark and light mode with system preference as the default.
- **New:** Docker Engine and CLI status indicators with CLI version display in the sidebar.
- **New:** System monitoring (RAM, CPU, disk) in the status bar.
- **New:** Native file and directory picker dialogs.
- **New:** Auto-download of CLI binary via postinstall hook.
