# Awesome keepass with stars

<p align="center">
  <img src="docs/assets/logo.svg" alt="Awesome KeePass Projects logo" width="200"/>
</p>

<h1 align="center">Awesome KeePass Projects</h1>

<p align="center">
  <a href="https://awesome.re"><img src="https://awesome.re/badge.svg" alt="Awesome"/></a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-CC0%201.0-lightgrey" alt="License: CC0 1.0"/>
  </a>
  <a href="https://github.com/lgg/awesome-keepass/commits/main">
    <img src="https://img.shields.io/github/last-commit/lgg/awesome-keepass" alt="Last Commit"/>
  </a>
  <a href="contributing.md">
    <img src="https://img.shields.io/badge/PRs-welcome-brightgreen" alt="PRs Welcome"/>
  </a>
</p>

> A curated list of KeePass clients, plugins, libraries, tools, security research, and documentation.

KeePass is a password manager ecosystem built around encrypted local database files. This list curates clients, libraries, plugins, tools, security research, and documentation for KeePass-compatible projects.

Projects are listed for discovery, not as security endorsements. Review source code, maintenance, and permissions before using real credentials. Import and export utilities may produce unencrypted files; handle them with care. Historical projects are listed in [deprecated.md](./deprecated.md).

## Contents

* [Clients](#clients)
  * [Cross-platform Clients](#cross-platform-clients)
  * [Windows Clients](#windows-clients)
  * [macOS Clients](#macos-clients)
  * [Web Clients](#web-clients)
  * [iOS Clients](#ios-clients)
  * [Android Clients](#android-clients)
  * [Browser Extensions](#browser-extensions)
  * [Other Clients](#other-clients)
* [API Libraries](#api-libraries)
* [Plugins](#plugins)
  * [Backup and Synchronization](#backup-and-synchronization)
  * [Database Unlocking and Encryption](#database-unlocking-and-encryption)
  * [OTP and Passkeys](#otp-and-passkeys)
  * [Password Generation and Health](#password-generation-and-health)
  * [Auto-Type and Search](#auto-type-and-search)
  * [Browser and Application Integration](#browser-and-application-integration)
  * [Import and Export Plugins](#import-and-export-plugins)
  * [Themes and Icons](#themes-and-icons)
  * [KeeWeb Plugins](#keeweb-plugins)
  * [Entry Management and Interface](#entry-management-and-interface)
* [Tools](#tools)
  * [Database Comparison and Merge](#database-comparison-and-merge)
  * [Backup and File Synchronization](#backup-and-file-synchronization)
  * [Migration and Conversion](#migration-and-conversion)
  * [Launchers and Desktop Integration](#launchers-and-desktop-integration)
  * [Credential Integration and Automation](#credential-integration-and-automation)
  * [Scripting and Developer Tools](#scripting-and-developer-tools)
  * [Packaging and Deployment](#packaging-and-deployment)
  * [Other Utilities](#other-utilities)
* [Security](#security)
* [Docs and Articles](#docs-and-articles)
  * [Docs and Articles RU](#docs-and-articles-ru)

## Clients

### Cross-platform Clients

* [KeePassXC](https://github.com/keepassxreboot/keepassxc) ⭐ 30,322 | 🐛 1,037 | 🌐 C++ | 📅 2026-12-02 - Cross-platform community fork of KeePass. ([website](https://keepassxc.org/))
* [KeeWeb](https://github.com/keeweb/keeweb) ⭐ 13,048 | 🐛 441 | 🌐 HTML | 📅 2026-05-08 - Desktop and web password manager compatible with KeePass. ([website](https://keeweb.info/))
* [AuthPass](https://github.com/authpass/authpass) ⭐ 2,816 | 🐛 177 | 🌐 Dart | 📅 2026-11-29 - Password manager based on Flutter for all platforms with KeePass 2.x compatibility.
* [KeePassium](https://github.com/keepassium/KeePassium) ⭐ 1,776 | 🐛 110 | 🌐 Swift | 📅 2026-05-23 - Open-source commercial password manager for iOS and macOS with a free tier. ([website](https://keepassium.com/), [App Store](https://apps.apple.com/app/keepassium-keepass-passwords/id1435127111))
* [Strongbox](https://github.com/strongbox-password-safe/Strongbox) ⭐ 1,480 | 🐛 235 | 🌐 Objective-C | 📅 2026-07-17 - Source-available commercial password manager for iOS and macOS with a free tier. ([website](https://strongboxsafe.com/), [App Store](https://apps.apple.com/app/strongbox-password-manager/id897283731))
* [OneKeePass](https://github.com/OneKeePass/desktop) ⭐ 535 | 🐛 7 | 🌐 Clojure | 📅 2026-12-01 - KeePass-compatible password manager for macOS, Linux, and Windows.
* [KeePass](https://keepass.info/download.html) - Original KeePass client for Windows, also runs on Mono. ([SourceForge](https://sourceforge.net/projects/keepass/), [unofficial source mirror](https://github.com/dlech/KeePass2.x) ⭐ 325 | 🐛 1 | 🌐 C# | 📅 2026-11-29)
* [KeeStone](https://github.com/lyj404/keestone) ⭐ 21 | 🐛 2 | 🌐 Dart | 📅 2026-12-01 - Cross-platform Flutter password manager for Windows, Linux, macOS and Android supporting KDBX 3.x and 4.x, WebDAV sync, TOTP, and biometric unlock; macOS builds have limited device testing.
* [KeePass Electron](https://github.com/IlyaPomaskin/KeePass-electron) ⭐ 8 | 🐛 0 | 🌐 JavaScript | 📅 2015-09-01 - Desktop HTML5 client for KeePass 2 databases.
* [Vigil](https://github.com/Earu/Vigil) ⭐ 8 | 🐛 1 | 🌐 TypeScript | 📅 2026-12-01 - KDBX password manager with browser integration and biometric unlocking options.
* [wxKeePass](https://github.com/ssrlive/wxKeePass) ⭐ 7 | 🐛 0 | 🌐 Rust | 📅 2026-08-31 - Rust and wxWidgets KeePass database manager.
* [KeyNest](https://github.com/MoshiNop/KeyNest) ⭐ 7 | 🐛 0 | 🌐 Dart | 📅 2026-11-23 - Flutter password manager with native KDBX 3.1 and 4.x support.
* [PassXYZ.Vault2](https://github.com/passxyz/Vault2) ⭐ 3 | 🐛 0 | 🌐 C# | 📅 2025-11-20 - KeePass-compatible client built with .NET MAUI.
* [RustPass](https://github.com/laurentvv/RustPass) ⭐ 1 | 🐛 0 | 🌐 Rust | 📅 2026-11-02 - Rust desktop and command-line password manager supporting KDBX 3.1 and 4.1.
* [Vaulty](https://github.com/jolovicdev/vaulty) ⭐ 1 | 🐛 0 | 🌐 Go | 📅 2026-11-25 - Offline Windows and Linux client for KDBX 3.1 and 4.
* [Keyrust](https://github.com/downlevel/keyrust) ⭐ 0 | 🐛 1 | 🌐 Rust | 📅 2026-12-01 - Early-stage Rust and Tauri desktop client for KDBX; keep backups when evaluating it.
* [KDBX Vault](https://github.com/BigToEstDev/kdbx-vault) ⭐ 0 | 🐛 2 | 🌐 Kotlin | 📅 2026-11-27 - Early-stage Android and desktop client using the kdbx-core engine.
* [KeeRust](https://github.com/luotyzl/KeeRust) ⭐ 0 | 🐛 0 | 🌐 TypeScript | 📅 2026-11-05 - Tauri and Rust rewrite of the KeeWeb desktop application.

### Windows Clients

* [ModernKeePass](https://github.com/wismna/ModernKeePass) ⭐ 46 | 🐛 5 | 🌐 C# | 📅 2021-10-25 - KDBX password manager for the Windows Store.
* [KeePass4D](https://github.com/evpobr/KeePass4D) ⭐ 25 | 🐛 0 | 🌐 Pascal | 📅 2019-08-14 - Delphi password manager with KDBX support.
* [VaultPeer](https://github.com/mHamzaIqbal1998/VaultPeer-Desktop) ⭐ 3 | 🐛 0 | 🌐 TypeScript | 📅 2026-10-27 - Windows KDBX client with peer-to-peer synchronization. ([Android](https://github.com/mHamzaIqbal1998/VaultPeer-Mobile) ⭐ 1 | 🐛 0 | 🌐 TypeScript | 📅 2026-07-02, [sync node](https://github.com/mHamzaIqbal1998/VaultPeer-ServerNode) ⭐ 1 | 🐛 0 | 🌐 JavaScript | 📅 2026-06-26, [project site](https://github.com/mHamzaIqbal1998/VaultPeer) ⭐ 2 | 🐛 0 | 🌐 HTML | 📅 2026-06-26)
* [YaoShiWo](https://github.com/liwg1/yaoshiwo) ⭐ 2 | 🐛 0 | 🌐 JavaScript | 📅 2026-10-20 - Local Windows client that reads and writes KeePass databases.
* [Mikoshi](https://github.com/ElmTran/mikoshi) ⭐ 1 | 🐛 0 | 🌐 Rust | 📅 2026-11-25 - Keyboard-first Windows client that opens and saves KDBX files.
* [Vaultline](https://github.com/evega85/vaultline) ⭐ 1 | 🐛 4 | 🌐 Python | 📅 2026-12-02 - Minimal Windows client for KDBX 4 with search and Auto-Type.
* [ZKeypass](https://github.com/zapps-ltd/ZKeypass) ⭐ 0 | 🐛 0 | 🌐 Python | 📅 2026-11-18 - Portable KDBX client for Windows with an emphasis on screen-reader accessibility.
* [keepassity](https://github.com/simplenty/keepassity) ⭐ 0 | 🐛 1 | 🌐 C# | 📅 2026-12-01 - WinUI 3 and Rust client with WebDAV synchronization.

### macOS Clients

See also KeePassium and Strongbox in [Cross-platform Clients](#cross-platform-clients).

* [MacPass](https://github.com/MacPass/MacPass) ⭐ 6,905 | 🐛 299 | 🌐 Objective-C | 📅 2026-10-29 - Native macOS KeePass client. ([website](https://macpass.app/))
* [KeeForge](https://github.com/KeeForge/KeeForge) ⭐ 186 | 🐛 51 | 🌐 Swift | 📅 2026-12-02 - Native iPhone, iPad and Mac client (public beta; KDBX 3.1 read-only, KDBX 4 read/write).
* [Latchkee](https://github.com/ram-govi/latchkee) ⭐ 0 | 🐛 0 | 🌐 Swift | 📅 2026-11-29 - Sandboxed macOS viewer for KDBX 4 with Touch ID unlocking.
* [Kept](https://github.com/rbxrootx/kept) ⭐ 0 | 🐛 0 | 🌐 Swift | 📅 2026-10-26 - Read-only native macOS viewer with TOTP and live reload.
* [Hush (daviidltp)](https://github.com/daviidltp/hush) ⭐ 0 | 🐛 0 | 🌐 Swift | 📅 2026-11-30 - Beta native SwiftUI KDBX client; upstream notes no external security audit.
* [HUSH (AntonioScirica)](https://github.com/AntonioScirica/HUSH) ⭐ 0 | 🐛 0 | 🌐 Swift | 📅 2026-10-13 - Independent macOS and iPhone client using a Swift KDBX 4 core.
* [KyPass Companion](https://kyuran.be/software/kypass4mac/) - Legacy closed-source macOS KeePass client; see KyPass 4 for the newer iOS and Apple silicon macOS app. ([Mac App Store](https://apps.apple.com/us/app/kypass/id555293879?mt=12))

### Web Clients

* [Kee Vault](https://github.com/kee-org/keevault) ⭐ 71 | 🐛 2 | 🌐 JavaScript | 📅 2025-02-06 - Web browser password manager that encrypts databases with the KeePass storage format before synchronization. ([Kee Vault 2](https://github.com/kee-org/keevault2) ⭐ 34 | 🐛 11 | 🌐 Dart | 📅 2026-12-01)
* [KeeWebX](https://github.com/gynet/keewebx) ⭐ 53 | 🐛 67 | 🌐 TypeScript | 📅 2026-12-01 - Browser-based KDBX 4 client with offline support.
* [Bypass Web](https://github.com/yaroshevych/bypass/tree/main/web) ⭐ 24 | 🐛 0 | 🌐 Go | 📅 2026-11-28 - Offline browser-based KeePass client distributed as a standalone HTML file, with KDBX 3.x and 4.x support.
* [KeePassNC](https://github.com/StudioCuda/KeePassNC) ⭐ 20 | 🐛 0 | 🌐 JavaScript | 📅 2026-12-01 - Nextcloud integration for editing KDBX databases in the browser.
* [KeePass Web](https://github.com/keepass-web/source-application) ⭐ 3 | 🐛 13 | 🌐 TypeScript | 📅 2026-11-30 - Local browser-based KDBX client with its own cryptographic implementation.
* [Keenext](https://github.com/keenext/keenext) ⭐ 2 | 🐛 1 | 🌐 TypeScript | 📅 2026-11-29 - Early-stage Nextcloud extension for opening and editing KDBX databases in the browser.
* [Tresor](https://github.com/techflow-it/tresor) ⭐ 0 | 🐛 0 | 🌐 JavaScript | 📅 2026-10-05 - Single-file browser client implementing KDBX 3.1 and 4; independent cryptographic implementation not audited.

### iOS Clients

See also KeePassium and Strongbox in [Cross-platform Clients](#cross-platform-clients), and KeeForge in [macOS Clients](#macos-clients).

* [SwiftFastPass](https://github.com/HuChengzhen/SwiftFastPass) ⭐ 362 | 🐛 0 | 🌐 Swift | 📅 2026-04-18 - Native iOS password manager using KeePassKit for KDBX support.
* [OneKeePass](https://github.com/OneKeePass/mobile) ⭐ 252 | 🐛 5 | 🌐 Clojure | 📅 2026-11-20 - KeePass-compatible mobile password manager for iOS and Android.
* [SaveKey](https://github.com/Solo-in-Code/SaveKey-for-Iphone) ⭐ 0 | 🐛 0 | 🌐 Swift | 📅 2026-11-28 - Native iPhone client for opening and editing existing KDBX files.
* [PassPouch](https://github.com/alzimerahmed/PassPouch) ⭐ 0 | 🐛 0 | 🌐 Swift | 📅 2026-10-20 - KeePassium fork with KDBX support and watchOS companion.
* [KyPass 4](https://kyuran.be/software/kypass/) - Closed-source password manager for iPhone, iPad and Apple silicon Macs. ([App Store](https://apps.apple.com/us/app/kypass-keepass-in-sync/id1258708743))
* [KeePass Touch](https://apps.apple.com/app/keepass-touch/id966759076) - KeePass-compatible password manager for iPhone and iPad; current official public source repository not verified.

### Android Clients

See also OneKeePass in [iOS Clients](#ios-clients) and KeeStone in [Cross-platform Clients](#cross-platform-clients), both of which support Android.

* [KeePassDX](https://github.com/Kunzisoft/KeePassDX) ⭐ 7,801 | 🐛 574 | 🌐 Kotlin | 📅 2026-11-30 - KeePass password manager for Android. ([Google Play](https://play.google.com/store/apps/details?id=com.kunzisoft.keepass.free))
* [Keepass2Android](https://github.com/PhilippC/keepass2android) ⭐ 6,442 | 🐛 1,045 | 🌐 C# | 📅 2026-12-01 - Password manager app for Android. ([Google Play](https://play.google.com/store/apps/details?id=keepass2android.keepass2android))
* [KeePassDroid](https://github.com/bpellin/keepassdroid) ⭐ 1,435 | 🐛 327 | 🌐 Java | 📅 2026-11-22 - KeePass implementation for Android. ([Google Play](https://play.google.com/store/apps/details?id=com.android.keepass))
* [KeePassVault](https://github.com/aivanovski/keepassvault) ⭐ 125 | 🐛 16 | 🌐 Kotlin | 📅 2026-11-18 - KeePass password manager for Android. ([F-Droid](https://f-droid.org/packages/com.ivanovsky.passnotes/))
* [Vault](https://github.com/arsvechkarev/Vault) ⭐ 52 | 🐛 10 | 🌐 Kotlin | 📅 2024-03-03 - Android password manager based on the KDBX format.
* [TinyKeePass](https://github.com/sorz/TinyKeePass) ⭐ 50 | 🐛 14 | 🌐 Java | 📅 2021-10-18 - Simple read-only KeePass Android app written in Java and Kotlin.
* [KeepassA](https://github.com/AriaLyy/KeepassA) ⭐ 23 | 🐛 40 | 🌐 Kotlin | 📅 2026-10-20 - Android client based on the KeePass database format.
* [Snaplock](https://github.com/erenmalkoc/snaplock-v2) ⭐ 21 | 🐛 5 | 🌐 Kotlin | 📅 2026-11-29 - Android KDBX client with support for nested groups, attachments, key files and TOTP.
* [KashPass](https://github.com/OneKashLabs/KashPass) ⭐ 2 | 🐛 1 | 🌐 Kotlin | 📅 2026-11-15 - Offline Android KeePass client supporting KDBX 4/4.1, biometric unlock, entry editing and Android Storage Access Framework. No INTERNET permission.
* [Vaultix](https://github.com/Chaniug/Vaultix) ⭐ 2 | 🐛 7 | 🌐 Kotlin | 📅 2026-12-01 - Android client supporting local KDBX 4 and Bitwarden-compatible remote vaults.
* [aikotoba](https://github.com/wanderwildwood/aikotoba) ⭐ 1 | 🐛 0 | 🌐 Kotlin | 📅 2026-11-26 - Password and OTP manager for Kompakt using KDBX 3 and 4.
* [KeeBerry](https://github.com/keeberry/keeberry) ⭐ 0 | 🐛 0 | 🌐 Kotlin | 📅 2026-12-01 - Lightweight Android KDBX client.
* [JKeePass](https://play.google.com/store/apps/details?id=org.j_keepass) - Android KeePass client listed on Google Play and the official downloads page; public source repository not verified.

### Browser Extensions

* [KeePassXC-Browser](https://github.com/keepassxreboot/keepassxc-browser) ⭐ 2,416 | 🐛 231 | 🌐 JavaScript | 📅 2026-12-01 - Browser extension for using KeePassXC with Chrome and Firefox.
* [Tusk](https://github.com/subdavis/Tusk) ⭐ 524 | 🐛 76 | 🌐 JavaScript | 📅 2026-11-10 - KeePass-compatible browser extension for direct KDBX access.
* [Kee](https://github.com/kee-org/browser-addon) ⭐ 474 | 🐛 25 | 🌐 TypeScript | 📅 2025-07-23 - Browser add-on for linking Firefox and Chrome to Kee Vault or KeePass.
* [KeePass/MacPass Helper](https://github.com/belaviyo/keepass-macpass-helper) ⭐ 118 | 🐛 26 | 🌐 JavaScript | 📅 2026-10-10 - Browser integration for KeePass, MacPass, and KeePassXC, also known as KeePassHelper.
* [URL in Title Bar](https://github.com/erichgoldman/add-url-to-window-title) ⭐ 88 | 🐛 10 | 🌐 JavaScript | 📅 2024-08-27 - Browser extension adding the current URL to window titles for Auto-Type matching.
* [qute-keepassxc](https://github.com/ususdei/qute-keepassxc) ⭐ 73 | 🐛 12 | 🌐 Python | 📅 2025-09-21 - Qutebrowser userscript for filling credentials and TOTP codes via the KeePassXC browser protocol.
* [KeePassFerry](https://github.com/KeePassFerry/KeePassFerry) ⭐ 10 | 🐛 2 | 🌐 C# | 📅 2026-12-02 - KeePass 2 browser extension and Windows plugin using Native Messaging.
* [QuickKee](https://github.com/LotemAm/quickkee) ⭐ 2 | 🐛 1 | 🌐 TypeScript | 📅 2026-11-25 - Chrome MV3 extension for local and cloud-hosted KDBX databases. ([Chrome Web Store](https://chromewebstore.google.com/detail/quickkee/jngjnmfmodbiogpcadigjcflkbkhfnfb))
* [KeeForm](https://github.com/keeform/keeform) ⭐ 1 | 🐛 0 | 🌐 JavaScript | 📅 2026-04-25 - Browser form-filling integration via KeePass URL overrides. ([website](https://keeform.github.io/pages/))
* [Cycle Input Focus Plus](https://addons.mozilla.org/en-US/firefox/addon/cycle-input-focus-plus/) - Firefox shortcuts for moving between form fields during Auto-Type.

### Other Clients

* [passhole](https://github.com/Evidlo/passhole) ⭐ 232 | 🐛 12 | 🌐 Python | 📅 2026-09-18 - Command-line password manager inspired by pass.
* [keepmenu](https://github.com/firecat53/keepmenu) ⭐ 226 | 🐛 21 | 🌐 Python | 📅 2026-10-13 - Dmenu, Rofi, and Wofi-style frontend for auto-type and managing KeePass databases.
* [Pastilda](https://www.crowdsupply.com/third-pin/pastilda) - Open-source hardware password manager that works with KeePass 2.x databases and emulates a USB keyboard. ([legacy source](https://github.com/thirdpin/pastilda) ⭐ 103 | 🐛 8 | 🌐 C++ | 📅 2017-06-26, [Bitbucket archive lookup](https://web.archive.org/web/*/https://bitbucket.org/thirdpin_team/pastilda))
* [keydex](https://github.com/shikaan/keydex) ⭐ 100 | 🐛 3 | 🌐 Go | 📅 2026-10-03 - Terminal client for KeePass databases.
* [pw](https://github.com/sschmid/pw-terminal-password-manager) ⭐ 69 | 🐛 0 | 🌐 Shell | 📅 2026-09-14 - Fzf-based terminal password manager with KeePassXC integration.
* [KeePassHO](https://github.com/aimilin6688/KeePassHO) ⭐ 58 | 🐛 1 | 🌐 TypeScript | 📅 2026-10-28 - KeePass client for HarmonyOS.
* [keepass-mode](https://github.com/ifosch/keepass-mode) ⭐ 45 | 🐛 10 | 🌐 Emacs Lisp | 📅 2024-08-18 - Emacs mode for opening KeePass databases.
* [kpxhs](https://github.com/akazukin5151/kpxhs) ⭐ 35 | 🐛 0 | 🌐 Haskell | 📅 2025-02-15 - Interactive terminal viewer for KeePass databases.
* [kpmenu](https://github.com/AlessioDP/kpmenu) ⭐ 31 | 🐛 5 | 🌐 Go | 📅 2023-03-06 - Dmenu and Rofi frontend for KeePass.
* [Passlane](https://github.com/Northern-Peaks-Development/passlane) ⭐ 27 | 🐛 2 | 🌐 Rust | 📅 2026-12-01 - Command-line password manager and authenticator using KeePass databases.
* [Bypass](https://github.com/yaroshevych/bypass) ⭐ 24 | 🐛 0 | 🌐 Go | 📅 2026-11-28 - Modern terminal secrets manager for KeePass KDBX 3.x and 4.x vaults on Linux and macOS.
* [kdbx](https://github.com/daxartio/kdbx) ⭐ 21 | 🐛 9 | 🌐 Rust | 📅 2026-11-13 - Command-line client for KeePass databases.
* [KeePassTouch](https://github.com/DannyGB/KeePassTouch) ⭐ 19 | 🐛 20 | 🌐 C++ | 📅 2020-07-18 - KeePass client for Ubuntu Touch.
* [qubes-keepass](https://github.com/codewhitesec/qubes-keepass) ⭐ 18 | 🐛 3 | 🌐 Python | 📅 2025-02-28 - Rofi frontend for KeePassXC on Qubes OS.
* [rkeep](https://github.com/leaty/rkeep) ⭐ 13 | 🐛 4 | 🌐 Rust | 📅 2023-01-25 - Persistent KeePass backend with support for terminal menu frontends.
* [keepass-cli-rs](https://github.com/fuyu0425/keepass-cli-rs) ⭐ 13 | 🐛 0 | 🌐 Emacs Lisp | 📅 2023-03-03 - Rust command-line client with Emacs integration.
* [kdbxviewer](https://github.com/luelista/kdbxviewer) ⭐ 10 | 🐛 0 | 🌐 C | 📅 2023-12-27 - Command-line tool for viewing KeePass 2 database files.
* [KeePassGo](https://github.com/techyang/KeePassGo) ⭐ 8 | 🐛 0 | 🌐 Go | 📅 2023-10-18 - Go and Qt implementation of KeePass.
* [elkee](https://github.com/KeyWeeUsr/elkee) ⭐ 2 | 🐛 0 | 🌐 Emacs Lisp | 📅 2025-10-05 - Native KeePass client for Emacs.
* [KDBXStudio](https://github.com/cumakurt/kdbxstudio) ⭐ 1 | 🐛 0 | 🌐 Python | 📅 2026-08-03 - Qt6 Linux client for KDBX 4 with KeePassXC-Browser integration.
* [KeePass Keyboard for Sailfish OS](https://github.com/solboki/keepass-kbd) ⭐ 1 | 🐛 1 | 🌐 Rust | 📅 2026-11-29 - Keyboard layout integrating a local KeePass database.
* [keetui](https://github.com/sircraig/keetui) ⭐ 0 | 🐛 0 | 🌐 Rust | 📅 2026-10-05 - Terminal interface for KeePass-compatible databases.
* [keepasst](https://github.com/rpmodell/keepasst) ⭐ 0 | 🐛 0 | 🌐 C | 📅 2026-10-07 - Terminal password manager for KeePass 2.
* [keylane](https://github.com/alexpomsft/keylane) ⭐ 0 | 🐛 0 | 🌐 Python | 📅 2026-11-05 - Keyboard-oriented Linux/Wayland KDBX client.
* [keetui (Go)](https://github.com/rmarchei/keetui) ⭐ 0 | 🐛 5 | 🌐 Go | 📅 2026-11-26 - Go terminal interface for KDBX databases.
* [GNOME Secrets](https://gitlab.gnome.org/World/secrets) - GNOME password manager for Linux using KeePass databases. ([website](https://apps.gnome.org/en/Secrets/))
* [kpcli](https://kpcli.sourceforge.io/) - Command-line interface for KeePass 1.x and 2.x database files.

## API Libraries

For the Java library and command-line utility keepassmerge, see [Database Comparison and Merge](#database-comparison-and-merge).

* [pykeepass](https://github.com/libkeepass/pykeepass) ⭐ 512 | 🐛 42 | 🌐 Python | 📅 2026-11-20 - Python library for interacting with KeePass databases with KDBX3 and KDBX4 support.
* [kdbxweb](https://github.com/keeweb/kdbxweb) ⭐ 457 | 🐛 16 | 🌐 TypeScript | 📅 2024-12-24 - High-performance TypeScript library for reading and writing KeePass 2 databases in Node.js and browsers.
* [KeePassJava2](https://github.com/jorabin/KeePassJava2) ⭐ 287 | 🐛 9 | 🌐 Java | 📅 2026-10-10 - Java API for reading and writing KeePass 2.x databases and reading KeePass 1.x databases.
* [gokeepasslib](https://github.com/tobischo/gokeepasslib) ⭐ 286 | 🐛 2 | 🌐 Go | 📅 2026-11-16 - Go library for reading and writing KeePass 2 databases.
* [keepass-rs](https://github.com/sseemayer/keepass-rs) ⭐ 180 | 🐛 17 | 🌐 Rust | 📅 2026-11-30 - Rust library for reading KeePass database files.
* [keepass.io](https://github.com/snapserv/keepass.io) ⭐ 160 | 🐛 8 | 🌐 JavaScript | 📅 2016-09-11 - Node.js library for reading and writing KeePass databases.
* [openkeepass](https://github.com/cternes/openkeepass) ⭐ 137 | 🐛 10 | 🌐 Java | 📅 2020-10-13 - Java library for reading and writing KeePass 2.x database files.
* [KeePassKit](https://github.com/MacPass/KeePassKit) ⭐ 135 | 🐛 8 | 🌐 Objective-C | 📅 2026-09-18 - Objective-C framework for loading, storing, and manipulating KeePass databases.
* [KeePassPHP](https://github.com/shkdee/KeePassPHP) ⭐ 75 | 🐛 4 | 🌐 PHP | 📅 2021-12-20 - PHP library for reading KDBX files.
* [python-keepassxc-browser](https://github.com/hrehfeld/python-keepassxc-browser) ⭐ 47 | 🐛 8 | 🌐 Python | 📅 2024-03-20 - Python library for the KeePassXC browser API.
* [kotpass](https://github.com/keemobile/kotpass) ⭐ 40 | 🐛 13 | 🌐 Kotlin | 📅 2025-09-28 - Kotlin library for reading and writing KDBX 3.x and 4.x files.
* [kdbx.dart](https://github.com/authpass/kdbx.dart) ⭐ 37 | 🐛 12 | 🌐 Dart | 📅 2026-11-18 - Dart implementation of the KeePass database format.
* [keepassxc-go](https://github.com/MarkusFreitag/keepassxc-go) ⭐ 28 | 🐛 1 | 🌐 Go | 📅 2026-08-12 - Go library and CLI for interacting with KeePassXC through its Unix socket.
* [keepassxc-proxy-access](https://github.com/purejava/keepassxc-proxy-access) ⭐ 23 | 🐛 1 | 🌐 Java | 📅 2026-12-01 - Java library for KeePassXC proxy integration.
* [keepass (Crystal)](https://github.com/lipanski/keepass) ⭐ 16 | 🐛 0 | 🌐 Crystal | 📅 2021-04-24 - Crystal parser for KDBX 2 and 3.
* [rust-kpdb](https://github.com/sru-systems/rust-kpdb) ⭐ 14 | 🐛 2 | 🌐 Rust | 📅 2026-03-31 - Rust library for reading and writing KeePass 2 and KeePassX databases.
* [libkeepass (C++)](https://github.com/kindahl/libkeepass) ⭐ 14 | 🐛 1 | 🌐 C++ | 📅 2021-11-21 - C++ library for importing and exporting KeePass databases.
* [python\_keepass\_http](https://github.com/cyrbil/python_keepass_http) ⭐ 9 | 🐛 0 | 🌐 Python | 📅 2020-10-10 - Python client library for the KeePassHTTP API.
* [gkpxc](https://github.com/xakep666/gkpxc) ⭐ 8 | 🐛 1 | 🌐 Go | 📅 2025-09-13 - Go client for KeePassXC browser integration.
* [KeePass.Extensions.Configuration](https://github.com/adamfisher/KeePass.Extensions.Configuration) ⭐ 8 | 🐛 1 | 🌐 C# | 📅 2021-12-08 - KeePass configuration provider for Microsoft.Extensions.Configuration.
* [KPCLib](https://github.com/passxyz/KPCLib) ⭐ 5 | 🐛 3 | 🌐 C# | 📅 2023-12-30 - .NET Standard 2.0 build of KeePassLib.
* [KeePassNetStandard](https://github.com/TimothyByrd/KeePassNetStandard) ⭐ 5 | 🐛 0 | 🌐 C# | 📅 2026-03-14 - .NET Standard port of KeePassLib.
* [KDBXKit](https://github.com/shadone/KDBXKit) ⭐ 4 | 🐛 10 | 🌐 Swift | 📅 2026-11-14 - Swift library for reading and writing KDBX 4 databases.
* [kprpc](https://github.com/kee-org/kprpc) ⭐ 4 | 🐛 0 | 🌐 JavaScript | 📅 2024-03-18 - JavaScript implementation of a KeePassRPC server.
* [go\_keepasshttp](https://github.com/cyrbil/go_keepasshttp) ⭐ 3 | 🐛 1 | 🌐 Go | 📅 2024-04-30 - Go client library for the KeePassHTTP API.
* [kdbx-placeholders](https://github.com/kee-org/kdbx-placeholders) ⭐ 2 | 🐛 4 | 🌐 TypeScript | 📅 2024-03-18 - Library for resolving KDBX placeholders.
* [kdbxtool](https://github.com/coreyleavitt/kdbxtool) ⭐ 2 | 🐛 18 | 🌐 Python | 📅 2026-06-22 - Typed Python library for reading and writing KDBX databases.
* [KeePass developer extensions](https://github.com/andrew-schofield/keepass2-developerextensions) ⭐ 2 | 🐛 0 | 🌐 C# | 📅 2019-01-19 - Helpers for KeePass 2 plugin development.
* [kdbx.rb](https://github.com/rumtid/kdbx.rb) ⭐ 2 | 🐛 0 | 🌐 Ruby | 📅 2020-12-29 - Ruby library for KDBX.
* [KeePassJava2-REDUX](https://github.com/ng-23/KeePassJava2-REDUX) ⭐ 2 | 🐛 0 | 🌐 Java | 📅 2022-08-11 - Fork of KeePassJava2 focused on maintaining its core features.
* [xp-forge KeePass](https://github.com/xp-forge/keepass) ⭐ 2 | 🐛 0 | 🌐 PHP | 📅 2024-03-24 - PHP library for read access to KeePass database files.
* [keepass-dotnet](https://github.com/pidamg/keepass-dotnet) ⭐ 1 | 🐛 2 | 🌐 C# | 📅 2026-10-15 - .NET library for reading and writing KDBX databases.
* [PlgxUnpacker.NET](https://github.com/cristianst85/PlgxUnpacker.NET) ⭐ 1 | 🐛 0 | 🌐 C# | 📅 2024-04-20 - Library for unpacking KeePass plugin packages.
* [File-KDBX](https://github.com/chazmcgarvey/File-KDBX) ⭐ 0 | 🐛 1 | 🌐 Perl | 📅 2022-08-18 - Perl library for encrypted KDBX databases.
* [File-KDBX-XS](https://github.com/chazmcgarvey/File-KDBX-XS) ⭐ 0 | 🐛 0 | 🌐 C | 📅 2022-05-12 - Native performance extension for the Perl File::KDBX library.
* [File-KeePass-KDBX](https://github.com/chazmcgarvey/File-KeePass-KDBX) ⭐ 0 | 🐛 1 | 🌐 Perl | 📅 2022-05-15 - Perl KeePass database interface backed by File::KDBX.
* [File-KeePass-Agent-KDBX](https://github.com/chazmcgarvey/File-KeePass-Agent-KDBX) ⭐ 0 | 🐛 0 | 🌐 Perl | 📅 2022-05-04 - KeePass 2 agent library for Perl.
* [KeePassSharp](https://github.com/nanney54/KeePassSharp) ⭐ 0 | 🐛 1 | 🌐 C# | 📅 2026-11-27 - Experimental .NET implementation of the KDBX format.
* [keepass\_kpscript](https://github.com/Muriel-Salvan/keepass_kpscript) ⭐ 0 | 🐛 0 | 🌐 Ruby | 📅 2022-12-31 - Ruby interface to KeePass through KPScript.
* [kdbx-core](https://github.com/BigToEstDev/kdbx-core) ⭐ 0 | 🐛 1 | 🌐 Rust | 📅 2026-11-30 - Early-stage Rust KDBX 4 engine.
* [keepass-core](https://github.com/Marmaladesoul/keepass-core) ⭐ 0 | 🐛 2 | 🌐 Rust | 📅 2026-11-30 - Rust library for KDBX 3 and 4 round-trip operations and three-way merge.
* [libkeepass-directory-helper](https://github.com/dawinaj/libkeepass-directory-helper) ⭐ 0 | 🐛 0 | 🌐 C++ | 📅 2022-09-03 - Header-only helper for navigating libkeepass entry and group trees.
* [keepassxc-async](https://github.com/just-max/python-keepassxc-async) ⭐ 0 | 🐛 0 | 🌐 Python | 📅 2024-01-20 - Asyncio-compatible Python client for the KeePassXC browser protocol.

## Plugins

### Backup and Synchronization

* [KeeAnywhere](https://github.com/Kyrodan/KeeAnywhere) ⭐ 772 | 🐛 45 | 🌐 C# | 📅 2026-12-01 - KeePass plugin that provides access to cloud storage providers.
* [KeePassOneDriveSync](https://github.com/KoenZomers/KeePassOneDriveSync) ⭐ 440 | 🐛 2 | 🌐 C# | 📅 2026-12-02 - Synchronizes KeePass databases with OneDrive and SharePoint.
* [Google Drive Sync](https://github.com/walterpg/google-drive-sync) ⭐ 212 | 🐛 37 | 🌐 C# | 📅 2023-01-31 - Google Drive synchronization for KeePass 2.
* [KPSimpleBackup](https://github.com/marvinweber/KPSimpleBackup) ⭐ 149 | 🐛 24 | 🌐 C# | 📅 2026-05-03 - KeePass plugin for backing up KDBX files with advanced options.
* [ProtonDriveSync](https://github.com/dhaven/ProtonDriveSync) ⭐ 54 | 🐛 11 | 🌐 C# | 📅 2025-03-21 - Access to database files stored on Proton Drive.
* [SimpleDatabaseBackup](https://github.com/jnko/SimpleDatabaseBackup) ⭐ 53 | 🐛 9 | 🌐 C# | 📅 2022-08-26 - Automatic database backups with minimal configuration.
* [KeePassSync](https://github.com/mitchcapper/KeePassSync) ⭐ 41 | 🐛 3 | 🌐 C# | 📅 2024-07-11 - Database synchronization with remote storage providers.
* [KeePassMasterSlaveSync](https://github.com/Angelelz/KeePassMasterSlaveSync) ⭐ 41 | 🐛 18 | 🌐 C# | 📅 2026-10-24 - Selective synchronization of groups or tagged entries between databases.
* [Yandex Disk Sync](https://github.com/ezyuzin/keepass_yandexdiscsync) ⭐ 4 | 🐛 0 | 🌐 C# | 📅 2025-09-02 - Database synchronization with Yandex Disk.
* [B2Sync](https://github.com/zedseven/B2Sync) ⭐ 3 | 🐛 1 | 🌐 C# | 📅 2022-06-22 - Synchronizes databases with Backblaze B2 storage.
* [Hg.SecureShellSync](https://github.com/HgAlexx/Hg.SecureShellSync) ⭐ 3 | 🐛 0 | 🌐 C# | 📅 2026-08-20 - KeePass database synchronization over SFTP.
* [KeeLiveSync](https://github.com/KeeLiveSync/KeeLiveSync) ⭐ 2 | 🐛 0 | 🌐 C# | 📅 2026-11-08 - Background database synchronization with OneDrive.
* [IOProtocolExt](https://keepass.info/help/v2/ioconnect.html) - Official extension for SCP, SFTP and FTPS on Windows.
* [SftpSync](https://sourceforge.net/projects/keepass-sftp-sync/) - SFTP and SCP database access.
* [DataBaseBackup](https://keepass.info/plugins.html#databasebackup) - Plugin for database backups; does not use the KeePass I/O infrastructure.

### Database Unlocking and Encryption

* [KeePassWinHello](https://github.com/sirAndros/KeePassWinHello) ⭐ 379 | 🐛 70 | 🌐 C# | 📅 2026-06-21 - KeePass 2 plugin for quick database unlock with Windows Hello biometrics.
* [WinHelloUnlock](https://github.com/Angelelz/WinHelloUnlock) ⭐ 193 | 🐛 22 | 🌐 C# | 📅 2026-10-24 - Database unlocking through Windows Hello.
* [KeePassQuickUnlock](https://github.com/JanisEst/KeePassQuickUnlock) ⭐ 139 | 🐛 11 | 🌐 C# | 📅 2019-09-25 - Quick database re-opening with a partial password; review the security trade-offs before use.
* [LockAssist](https://github.com/Rookiestyle/LockAssist) ⭐ 53 | 🐛 0 | 🌐 C# | 📅 2026-08-29 - Additional database locking and unlocking options.
* [KeePassRFID](https://github.com/leosac/keepassrfid) ⭐ 48 | 🐛 6 | 🌐 C# | 📅 2022-11-09 - RFID and NFC smart card key provider.
* [Smart Certificate Key Provider](https://github.com/BodnarSoft/KeePass-Smart-Certificate-Key-Provider) ⭐ 36 | 🐛 11 | 🌐 C# | 📅 2020-01-08 - Database key provider using smart card certificates.
* [KeyManager](https://github.com/sbidy/KeePass-KeyManager) ⭐ 36 | 🐛 10 | 🌐 C# | 📅 2023-01-06 - Manages X.509 certificates for a shared database.
* [CertKeyProvider](https://github.com/markbott/CertKeyProvider) ⭐ 35 | 🐛 3 | 🌐 C# | 📅 2023-01-05 - Database key provider using Windows certificate store certificates.
* [KeePassFIDO2](https://github.com/MartinKolarik/KeePassFIDO2) ⭐ 34 | 🐛 1 | 🌐 TeX | 📅 2020-07-03 - FIDO2-based database key provider.
* [Serpent Cipher](https://github.com/drizzt/KeePass-SerpentCipher) ⭐ 30 | 🐛 1 | 🌐 C# | 📅 2015-08-11 - Optional Serpent cipher for KeePass databases.
* [Salsa Cipher](https://github.com/sbennett1990/KeePass-SalsaCipher) ⭐ 25 | 🐛 1 | 🌐 C# | 📅 2016-04-13 - Optional Salsa20 database cipher for KeePass.
* [KeePass CertificateShortcutProvider](https://github.com/mlaily/KeePass-CertificateShortcutProvider) ⭐ 22 | 🐛 1 | 🌐 C# | 📅 2022-12-03 - Certificate-based alternative database unlocking.
* [KeePassProtectedKeyStore](https://github.com/CSquared167/KeePassProtectedKeyStore) ⭐ 21 | 🐛 0 | 🌐 C# | 📅 2026-06-20 - Protected key store support for KeePass authentication keys.
* [KeePKCS11](https://github.com/Uotan/KeePKCS11) ⭐ 21 | 🐛 0 | 🌐 C# | 📅 2026-11-29 - PKCS#11 key provider for KeePass with cryptographic token support.
* [MultiCipher](https://github.com/titasraha/multicipher) ⭐ 19 | 🐛 4 | 🌐 C# | 📅 2020-04-22 - Optional dual-cipher encryption plugin; databases require compatible implementations.
* [KeePass2Trezor](https://github.com/elebree/KeePass2Trezor) ⭐ 18 | 🐛 4 | 🌐 C# | 📅 2026-08-15 - Trezor hardware key provider.
* [KeePassAutoUnlock](https://github.com/jeremy-bourgin/KeePassAutoUnlock) ⭐ 15 | 🐛 7 | 🌐 C# | 📅 2024-02-08 - Opens a selected database at startup using Windows DPAPI-protected master key storage.
* [KeeChallenge-Modern](https://github.com/tdhayer/KeeChallenge-Modern) ⭐ 14 | 🐛 0 | 🌐 C# | 📅 2026-11-19 - Updated YubiKey challenge-response key provider.
* [Nitrokey KeePass Plugin](https://github.com/Nitrokey/nitrokey-keepass-plugin) ⭐ 12 | 🐛 1 | 🌐 C# | 📅 2019-02-04 - Nitrokey integration for KeePass.
* [SmartcardEncryptedKeyFile](https://github.com/episource/Keepass-SmartcardEncryptedKeyFile) ⭐ 7 | 🐛 2 | 🌐 C# | 📅 2026-11-30 - Smart card support for encrypted KeePass key files.
* [Token Engine Key Provider](https://github.com/digitronicnet/keepass-tokenengine-plugin) ⭐ 5 | 🐛 1 | 🌐 C# | 📅 2020-06-24 - Database key provider for digitronic Token Engine.
* [KeePassPasskeyKeyProvider](https://github.com/brlumen/KeePassPasskeyKeyProvider) ⭐ 4 | 🐛 2 | 🌐 C# | 📅 2026-10-21 - Passkey-based database unlocking via Windows WebAuthn.
* [RamzX Unlock](https://github.com/RamzXHQ/RamzX-Unlock) ⭐ 1 | 🐛 0 | 🌐 C# | 📅 2026-11-04 - Alpha Windows Hello integration for KeePass 2.60+.
* [keepass-fido2](https://github.com/Helveg/keepass-fido2) ⭐ 0 | 🐛 0 | 🌐 C# | 📅 2026-10-31 - FIDO2 and Windows Hello database key provider.
* [OtpKeyProv](https://keepass.info/plugins.html#otpkeyprov) - Database key provider based on OATH HOTP tokens.
* [WinKee](https://keepass.info/plugins.html#winkee) - Automates database opening using Windows DPAPI-protected credentials.
* [DoubleClueKeePassPlugin](https://keepass.info/plugins.html#doubleclue) - Multi-factor authentication integration with DoubleClue.
* [Multi Cert Key Provider](https://creativeit.eu/en/our-software/keepass-plugins/multi-cert-keyprovider-plugin/) - X.509 certificate-based database key provider for multiple users.
* [RSA Cert Key Provider](https://creativeit.eu/en/our-software/keepass-plugins/rsa-cert-keyprovider-plugin/) - RSA certificate-based key provider.
* [KeePerso](https://keepass.info/plugins.html#keeperso) - German electronic identity card integration.
* [Twofish Cipher](https://gogogadgetscott.info/keepass/twofishcipher/) - Alternative Twofish cipher; consider compatibility with other clients.
* [KeeParanoia](https://sourceforge.net/projects/keeparanoia/) - Configures in-memory protection of KeePass fields.

### OTP and Passkeys

* [KeePassOTP](https://github.com/Rookiestyle/KeePassOTP) ⭐ 529 | 🐛 0 | 🌐 C# | 📅 2026-11-05 - KeePass 2 plugin for generating TOTP, HOTP, Steam, and legacy Yandex OTP codes.
* [KeeTrayTOTP](https://github.com/KeeTrayTOTP/KeeTrayTOTP) ⭐ 511 | 🐛 24 | 🌐 C# | 📅 2026-08-14 - KeePass 2.x plugin for TOTP codes, including Steam TOTP support.
* [KeeOtp2](https://github.com/tiuub/KeeOtp2) ⭐ 164 | 🐛 16 | 🌐 C# | 📅 2025-03-21 - One-time password interface compatible with KeePass built-in OTP support.
* [KeePassPasskey](https://github.com/yusei36/KeePassPasskey) ⭐ 100 | 🐛 13 | 🌐 C# | 📅 2026-12-01 - Stores and retrieves passkeys in KeePass on Windows.
* [RamzX OTP](https://github.com/RamzXHQ/RamzX-OTP) ⭐ 0 | 🐛 0 | 🌐 C# | 📅 2026-11-04 - Alpha TOTP and HOTP plugin with QR import.
* [TwoFactorQRCodeReader](https://sourceforge.net/projects/twofactorqrcodereader/) - Imports OTP parameters from QR codes.
* [iTanMaster](https://keepass.info/plugins.html#itanmaster) - Manages indexed transaction authentication numbers.

### Password Generation and Health

* [KeePass2 Have I Been Pwned](https://github.com/andrew-schofield/keepass2-haveibeenpwned) ⭐ 440 | 🐛 27 | 🌐 C# | 📅 2021-11-30 - Checks passwords against Have I Been Pwned.
* [HIBP Offline Check](https://github.com/mihaifm/HIBPOfflineCheck) ⭐ 355 | 🐛 6 | 🌐 C# | 📅 2025-11-16 - KeePass plugin for checking passwords against Have I Been Pwned breach lists online or offline.
* [Readable Passphrase Generator](https://github.com/ligos/readablepassphrasegenerator) ⭐ 188 | 🐛 3 | 🌐 C# | 📅 2025-12-04 - Generates grammatical but nonsensical passphrases.
* [KeePassDiceware](https://github.com/cmdwtf/KeePassDiceware) ⭐ 88 | 🐛 5 | 🌐 C# | 📅 2025-10-28 - Diceware-style passphrase generator.
* [Word Sequencer](https://github.com/fireout/keepasssequencer) ⭐ 68 | 🐛 20 | 🌐 C# | 📅 2017-12-07 - Word-based password generator listed in the official plugin catalog.
* [HaveIBeenPwnedKeePassPlugin](https://github.com/kapsiR/HaveIBeenPwnedKeePassPlugin) ⭐ 55 | 🐛 1 | 🌐 C# | 📅 2025-11-19 - Checks passwords against the Have I Been Pwned service.
* [KP2faChecker](https://github.com/tiuub/KP2faChecker) ⭐ 49 | 🐛 8 | 🌐 C# | 📅 2021-12-05 - Indicates whether websites support two-factor authentication.
* [KeePassHIBP](https://github.com/JanisEst/KeePassHIBP) ⭐ 49 | 🐛 4 | 🌐 C# | 📅 2018-02-24 - Password breach checker integrated into entry and master-key dialogs; verify privacy behavior before use.
* [PasswordChangeAssistant](https://github.com/Rookiestyle/PasswordChangeAssistant) ⭐ 47 | 🐛 1 | 🌐 C# | 📅 2026-06-27 - Assists password changes and password profile synchronization.
* [PEDCalc](https://github.com/Rookiestyle/PEDCalc) ⭐ 41 | 🐛 1 | 🌐 C# | 📅 2026-06-27 - Calculates password expiration dates.
* [QualityHighlighter](https://github.com/sdrichter/QualityHighlighter) ⭐ 29 | 🐛 7 | 🌐 C# | 📅 2021-11-30 - Highlights entries based on password quality.
* [RuleBuilder](https://github.com/ihanson/KeePass-Rule-Builder) ⭐ 26 | 🐛 0 | 🌐 C# | 📅 2026-04-19 - Entry-specific password generation rules.
* [PasswordChangeReminder](https://github.com/tiuub/PasswordChangeReminder) ⭐ 17 | 🐛 9 | 🌐 C# | 📅 2021-11-30 - Configurable password change reminders.
* [KeePassDPG](https://github.com/quinterojose/KeePassDPG) ⭐ 14 | 🐛 1 | 🌐 C# | 📅 2023-12-31 - Configurable dictionary-based password generator.
* [KeePass Diceware Generator](https://github.com/robinmalburn/keepass-diceware-generator) ⭐ 3 | 🐛 0 | 🌐 C# | 📅 2021-04-15 - Diceware password generator using EFF word lists.
* [SentenceToPassword](https://github.com/topaz1008/SentenceToPassword) ⭐ 2 | 🐛 0 | 🌐 C# | 📅 2026-05-23 - Generates a password from a memorable sentence.
* [KeePassPasswordPractice](https://github.com/Shayan-To/KeePassPasswordPractice) ⭐ 2 | 🐛 0 | 🌐 C# | 📅 2021-10-09 - Practice entering a selected entry's password.
* [MarkTwain](https://github.com/tdriver/MarkTwain) ⭐ 0 | 🐛 1 | 🌐 C# | 📅 2026-01-30 - Word-based password generator.
* [Password Counter](https://sourceforge.net/projects/keepasspasswordcounter/) - Identifies entries sharing a password.
* [QualityColumn](https://keepass.info/plugins.html#qcol) - Adds password quality to the main entry list.
* [Pronounceable Password Generator](https://sourceforge.net/projects/pronouncepwgen/) - Optional generator for pronounceable passwords.

### Auto-Type and Search

* [AdvancedAutoType](https://github.com/Rookiestyle/AdvancedAutoType) ⭐ 49 | 🐛 1 | 🌐 C# | 📅 2026-09-18 - Additional Auto-Type features.
* [GlobalSearch](https://github.com/Rookiestyle/GlobalSearch) ⭐ 30 | 🐛 0 | 🌐 C# | 📅 2026-09-18 - Search across open KeePass databases.
* [Disambiguator](https://github.com/drventure/Disambiguator) ⭐ 24 | 🐛 0 | 🌐 Rich Text Format | 📅 2025-12-23 - Additional application matching rules for Auto-Type.
* [KeePass QuickSearch](https://github.com/CennoxX/KeePass-QuickSearch) ⭐ 19 | 🐛 0 | 🌐 C# | 📅 2026-08-17 - Instant search interface for KeePass.
* [AutoTypeSplitter](https://github.com/xatupal/AutoTypeSplitter) ⭐ 19 | 🐛 3 | 🌐 C# | 📅 2019-05-18 - Splits Auto-Type sequences into separate parts.
* [PickCharsDeferred](https://github.com/xatupal/PickCharsDeferred) ⭐ 13 | 🐛 1 | 🌐 C# | 📅 2019-05-18 - Changes the behavior of the pick-characters Auto-Type placeholder.
* [Character Copy](https://github.com/SketchingDev/Character-Copy) ⭐ 8 | 🐛 2 | 🌐 C# | 📅 2022-11-21 - Copies selected characters from entry passwords.
* [FluentPassFinder](https://github.com/yusei36/FluentPassFinder) ⭐ 4 | 🐛 0 | 🌐 C# | 📅 2026-06-28 - KeePass plugin with a fluent design search window for finding entries and triggering autotype.
* [AutoTypeInputLanguage](https://github.com/NightDream2016/AutoTypeInputLanguage) ⭐ 3 | 🐛 2 | 🌐 C# | 📅 2021-09-10 - Switches the keyboard input language to English during Auto-Type.
* [AutoTypeExclude](https://github.com/michue/AutoTypeExclude) ⭐ 3 | 🐛 1 | 🌐 C# | 📅 2026-11-22 - Excludes entries from Auto-Type using window matching.
* [PickCharsPlus](https://github.com/mar7t1n/KeePassPickCharsPlus) ⭐ 2 | 🐛 2 | 🌐 C# | 📅 2026-08-18 - Displays selected characters of entry fields.
* [KeePassQuery](https://github.com/Mikescher/KeePassQuery) ⭐ 1 | 🐛 0 | 🌐 C# | 📅 2019-05-25 - KeePass plugin for querying databases with SQL expressions.
* [AutoTypeEnabledColumn](https://github.com/DanStevens/AutoTypeEnabledColumnKeePassPlugin) ⭐ 1 | 🐛 0 | 🌐 C# | 📅 2015-09-22 - Adds an entry column showing Auto-Type status.
* [ToggleableTCATO](https://github.com/CarrieForle/ToggleableTCATOKeePass) ⭐ 1 | 🐛 0 | 🌐 C# | 📅 2026-07-28 - Toggles two-channel Auto-Type obfuscation.
* [RdpAutoType](https://github.com/bogdandaja/RdpAutoType) ⭐ 0 | 🐛 1 | 🌐 C# | 📅 2026-11-21 - Auto-Type integration for remote desktop sessions.
* [WebAutoType](https://sourceforge.net/projects/webautotype/) - URL-based matching for browser Auto-Type.
* [KPUInput](https://keepass.info/help/kb/autotype_wayland.html) - Official Auto-Type plugin for Linux Wayland sessions.
* [AutoTypeSearch](https://sourceforge.net/projects/autotypesearch/) - Searches entries for global Auto-Type.
* [HotKeyEnabler](https://sourceforge.net/projects/hotkeyenabler/) - Configures entry-specific Auto-Type hotkeys.
* [CheckPasswordBox](https://sourceforge.net/projects/checkpasswordbox/) - Helps avoid accidental Auto-Type into inappropriate fields.
* [AutoTypeShow](https://sourceforge.net/projects/autotypeshow/) - Displays the selected entry following Auto-Type.

### Browser and Application Integration

* [KeePassRPC](https://github.com/kee-org/keepassrpc) ⭐ 681 | 🐛 10 | 🌐 C# | 📅 2024-07-04 - KeePass plugin used by the Kee browser add-on to connect browsers to KeePass.
* [KeeAgent](https://github.com/dlech/KeeAgent) ⭐ 573 | 🐛 75 | 🌐 C# | 📅 2024-07-06 - KeePass 2.x plugin that lets other programs access SSH keys stored in a KeePass database.
* [KeePassNatMsg](https://github.com/smorks/keepassnatmsg) ⭐ 305 | 🐛 10 | 🌐 C# | 📅 2024-01-10 - Native Messaging integration for KeePass and compatible browser extensions.
* [Keebuntu](https://github.com/dlech/Keebuntu) ⭐ 116 | 🐛 11 | 🌐 C# | 📅 2020-06-07 - KeePass 2.x plugins for Linux desktop integration.
* [KeePassRDP](https://github.com/iSnackyCracky/KeePassRDP) ⭐ 80 | 🐛 4 | 🌐 C# | 📅 2025-03-28 - Remote Desktop connection integration for KeePass entries.
* [KeePassHTTP](https://github.com/alan-null/keepasshttp) ⭐ 74 | 🐛 1 | 🌐 JavaScript | 📅 2026-05-13 - Legacy KeePass plugin for browser integration over HTTP; prefer maintained native messaging integrations where possible and review protocol and client trust assumptions. ([original repository](https://github.com/pfn/keepasshttp) ⭐ 2,038 | 🐛 209 | 🌐 JavaScript | 📅 2023-01-21)
* [QuickConnectPlugin](https://github.com/cristianst85/QuickConnectPlugin) ⭐ 66 | 🐛 10 | 🌐 C# | 📅 2025-04-05 - KeePass plugin for connecting to Windows, Linux, and ESXi hosts.
* [AdvancedConnectPlugin](https://github.com/aalbng/AdvancedConnectPlugin) ⭐ 64 | 🐛 1 | 🌐 C# | 📅 2026-08-21 - KeePass plugin for configuring application-specific direct connections.
* [KeePassCommander](https://github.com/MircoBabin/KeePassCommander) ⭐ 40 | 🐛 3 | 🌐 C# | 📅 2026-08-05 - Named-pipe integration for external applications and scripts.
* [KeePassPinEntry](https://github.com/djherbis/keepass-pinentry) ⭐ 26 | 🐛 5 | 🌐 C# | 📅 2024-03-06 - Experimental GPG pinentry integration for KeePass.
* [KeeLocker](https://github.com/Gugli/KeeLocker) ⭐ 16 | 🐛 3 | 🌐 C# | 📅 2024-12-04 - BitLocker volume integration.
* [KeePassOpenId](https://github.com/khelmar/KeePassOpenId) ⭐ 16 | 🐛 5 | 🌐 C# | 📅 2022-12-08 - Associates entries with OpenID provider accounts.
* [KPSAPLaunch](https://github.com/arteeecz/KeePass-plugins) ⭐ 10 | 🐛 5 | 🌐 C# | 📅 2023-07-11 - SAP GUI and Business Client integration. ([maintained fork](https://github.com/abgunes/SAPAutoLogon) ⭐ 3 | 🐛 0 | 🌐 C# | 📅 2026-11-06)
* [AppIdLinker](https://github.com/zedseven/AppIdLinker) ⭐ 4 | 🐛 0 | 🌐 C# | 📅 2020-09-13 - Adds Android application IDs to entries to improve mobile entry matching.
* [TeamViewerAndAmmyy](https://github.com/EmilKmetski/KeePassTeamViewerAndAmmy) ⭐ 4 | 🐛 1 | 🌐 C# | 📅 2022-12-08 - Remote support application integration.
* [KeePassRunAsPlugin](https://github.com/6cUbi57z/KeePassRunAsPlugin) ⭐ 3 | 🐛 8 | 🌐 C# | 📅 2019-02-07 - Legacy plugin for starting applications using selected credentials.
* [OneTimeSecretShare](https://github.com/davidsiv/KeePass-OneTimeSecretShare) ⭐ 2 | 🐛 0 | 🌐 C# | 📅 2026-09-20 - Integrates with OneTime Secret for intentional sharing of selected secrets; review the service and its trust model.
* [KeePassVeraCryptMount](https://github.com/F2NA50OC1/KeePassVeraCryptMount) ⭐ 1 | 🐛 0 | 🌐 C# | 📅 2026-11-07 - VeraCrypt volume mounting integration. ([alternative maintained fork](https://github.com/TheFreeman193/KeePassVeraCryptMount) ⭐ 0 | 🐛 0 | 🌐 C# | 📅 2026-11-16)
* [KeeDocker](https://github.com/moritonal/KeeDocker) ⭐ 1 | 🐛 0 | 🌐 C# | 📅 2020-01-02 - Plugin for launching Docker containers.
* [KeePass Web SSO](https://github.com/andrea-feichtmayr/keepass-web-sso) ⭐ 0 | 🐛 0 | 🌐 C# | 📅 2019-09-10 - URL scheme integration for single sign-on workflows.
* [KeeAutoExec](https://keepass.info/plugins.html#keeautoexec) - Official plugin for automatically opening additional databases.
* [KeePassRest](https://www.smartftp.com/en-us/keepassrest) - REST interface for KeePass integration with SmartFTP.
* [KeeSAPLogon](https://sourceforge.net/projects/keesaplogon/) - SAP logon integration.
* [RDPPlugin](https://keepass.info/plugins.html#rdpplugin) - Remote Desktop Protocol integration.
* [Remote Desktop Manager Plugin](https://devolutions.net/integration-center/keepass/) - KeePass integration in Devolutions Remote Desktop Manager.

### Import and Export Plugins

* [KeePassBrowserImporter](https://github.com/JanisEst/KeePassBrowserImporter) ⭐ 213 | 🐛 22 | 🌐 C# | 📅 2024-04-11 - Imports credentials from web browsers.
* [KeePassSubsetExport](https://github.com/lukeIam/KeePassSubsetExport) ⭐ 57 | 🐛 10 | 🌐 C# | 📅 2023-03-12 - Exports selected subsets of entries to separate databases.
* [1P2KeePass](https://github.com/diimdeep/1P2KeePass) ⭐ 46 | 🐛 7 | 🌐 C# | 📅 2022-12-07 - Imports 1Password Interchange Format files.
* [MSWifiPlugin](https://github.com/elgesl/keepass-mswifiimport) ⭐ 45 | 🐛 9 | 🌐 C# | 📅 2017-10-13 - Imports Windows wireless network profiles for backup.
* [SIC2KeePass](https://github.com/Alezy80/SIC2KeePass) ⭐ 32 | 🐛 0 | 🌐 C# | 📅 2022-12-19 - KeePass plugin for importing SafeInCloud databases directly or from exported XML.
* [MSDN/TechNet Key Importer](https://github.com/svickn/microsoft-key-importer-plugin) ⭐ 18 | 🐛 3 | 🌐 C# | 📅 2017-12-20 - Imports Microsoft license key export XML files.
* [KeePassNewKeyExport](https://github.com/JanisEst/KeePassNewKeyExport) ⭐ 16 | 🐛 2 | 🌐 C# | 📅 2018-01-11 - Exports selected entries into a database with a different master key.
* [OnePIF](https://github.com/juanii/OnePIF) ⭐ 13 | 🐛 1 | 🌐 Roff | 📅 2022-12-08 - Imports 1Password Interchange Format files.
* [SimpleSelectionExport](https://github.com/markjszy/SimpleSelectionExport) ⭐ 11 | 🐛 3 | 🌐 C# | 📅 2020-10-04 - Exports selected entries to a plain text file.
* [OneVault](https://github.com/juanii/OneVault) ⭐ 7 | 🐛 2 | 🌐 C# | 📅 2022-12-08 - Imports 1Password OPVault bundles.
* [KeePassPfpConverter](https://github.com/adrium/KeepassPfpConverter) ⭐ 7 | 🐛 0 | 🌐 C# | 📅 2026-03-13 - Imports and exports Pain-free Passwords backup files.
* [CardFileKPPlugin](https://github.com/antboy/CardFileKPPlugin) ⭐ 4 | 🐛 0 | 🌐 C# | 📅 2017-11-03 - Imports Microsoft Cardfile files.
* [Seclave Plugin](https://github.com/seclave/seclave_keepassplugin) ⭐ 0 | 🐛 0 | 🌐 C# | 📅 2026-11-22 - Exports entries to Seclave password manager hardware.
* [Vault3Importer](https://sourceforge.net/projects/kpvault3importer/) - Imports Vault3 XML data.
* [KdbxLite](https://keepass.info/plugins.html#kdbxlite) - Creates secondary KDBX files without entry attachments.
* [TheVaultExport](https://keepass.info/plugins.html#thevault) - Exports to The Vault CSV format.
* [KeeOldFormatExport](https://keepass.info/plugins.html#keeoldfmt) - Exports to older KeePass database formats.
* [CodeWallet 3 Import](https://keepass.info/plugins.html#cw3import) - Imports CodeWallet 3 text exports.

### Themes and Icons

* [KeeTheme](https://github.com/xatupal/KeeTheme) ⭐ 584 | 🐛 45 | 🌐 C# | 📅 2026-11-20 - Custom themes for KeePass 2.
* [Yet Another Favicon Downloader](https://github.com/navossoc/KeePass-Yet-Another-Favicon-Downloader) ⭐ 568 | 🐛 29 | 🌐 C# | 📅 2022-05-09 - Downloads website favicons for KeePass entries.
* [ColoredPassword](https://github.com/Rookiestyle/ColoredPassword) ⭐ 92 | 🐛 0 | 🌐 C# | 📅 2026-06-27 - Color-coded password characters.
* [KeePass Custom Icon Dashboarder](https://github.com/incognito1234/KeePass-Custom-Icon-Dashboarder) ⭐ 87 | 🐛 9 | 🌐 C# | 📅 2023-04-16 - Downloads and manages custom entry icons.
* [ExeIconPicker](https://github.com/Eveldee/KeePass-ExeIconPicker) ⭐ 75 | 🐛 3 | 🌐 C# | 📅 2021-11-30 - Imports icons from executable files.
* [DarkenKP](https://github.com/BradyThe/DarkenKP) ⭐ 41 | 🐛 1 | 📅 2026-01-25 - Dark color scheme for KeeTheme.
* [FluentPass](https://github.com/YoungSx/fluentpass) ⭐ 15 | 🐛 7 | 🌐 C# | 📅 2026-11-13 - Fluent Design interface plugin for KeePass 2.
* [FluentTheme](https://github.com/WestMc002/KeePass-Fluent-Theme) ⭐ 12 | 🐛 0 | 🌐 C# | 📅 2026-11-30 - Windows 11-inspired KeePass themes.
* [KeePassFaviconExtractor](https://github.com/zeynelozturk/KeepassFaviconExtractor) ⭐ 6 | 🐛 0 | 🌐 C# | 📅 2026-11-15 - Downloads website favicons for entries.
* [KeeFetch](https://github.com/tzii/KeeFetch) ⭐ 6 | 🐛 2 | 🌐 C# | 📅 2026-12-01 - Favicon downloader for KeePass 2.
* [KeePass Modern Dark Theme](https://github.com/kulmi84/KeePass-Modern-Dark-Theme) ⭐ 1 | 🐛 1 | 🌐 C# | 📅 2026-11-08 - Dark KeeTheme styles and monochrome icons.
* [Pleasant KeePass Dark Mode](https://github.com/kulmi84/Pleasant-KeePass-Dark-Mode) ⭐ 1 | 🐛 0 | 🌐 C# | 📅 2026-10-08 - Dark theme for Pleasant KeePass.
* [KeePass Catppuccin](https://github.com/sebimohr/keepass-catppuccin) ⭐ 0 | 🐛 0 | 📅 2025-11-16 - Catppuccin color theme for KeePass 2.
* [KeePassFont](https://github.com/gh-andre/KeePassFont) ⭐ 0 | 🐛 0 | 🌐 C# | 📅 2026-05-18 - Adjusts KeePass interface fonts.
* [Favicon Downloader](https://sourceforge.net/projects/keepass-favicon/) - Downloads icons for website entries.

### KeeWeb Plugins

* [KeeWeb plugins](https://github.com/keeweb/keeweb-plugins) ⭐ 36 | 🐛 4 | 🌐 JavaScript | 📅 2024-05-03 - Upstream KeeWeb plugin and translation repository.
* [KeeWeb Iconify](https://github.com/KeJunMao/keeweb-plugin-iconify) ⭐ 2 | 🐛 0 | 🌐 TypeScript | 📅 2022-08-28 - Custom icons from Iconify for KeeWeb.

### Entry Management and Interface

* [KPEntryTemplates](https://github.com/mitchcapper/KPEntryTemplates) ⭐ 335 | 🐛 24 | 🌐 C# | 📅 2026-03-19 - Custom entry forms and templates.
* [KeePassQRCodeView](https://github.com/JanisEst/KeePassQRCodeView) ⭐ 127 | 🐛 5 | 🌐 C# | 📅 2022-09-11 - Displays entry fields as QR codes.
* [EarlyUpdateCheck](https://github.com/Rookiestyle/EarlyUpdateCheck) ⭐ 81 | 🐛 1 | 🌐 C# | 📅 2026-09-22 - Checks for KeePass and plugin updates before opening a database.
* [KPFloatingPanel](https://github.com/mitchcapper/KPFloatingPanel) ⭐ 42 | 🐛 10 | 🌐 C# | 📅 2021-11-30 - Floating panel for quick access to KeePass entries.
* [KPEnhancedListView](https://github.com/betonme/kpenhancedlistview) ⭐ 37 | 🐛 5 | 🌐 C# | 📅 2023-01-12 - Enhanced KeePass entry list with inline editing.
* [PatternPass](https://github.com/zedseven/PatternPass) ⭐ 19 | 🐛 0 | 🌐 C# | 📅 2020-07-31 - Stores and displays pattern-based passwords.
* [KPColorChange](https://github.com/Rookiestyle/KPColorChange) ⭐ 11 | 🐛 0 | 🌐 C# | 📅 2026-06-27 - Highlights expired and soon-to-expire entries.
* [NotesFontSelector](https://github.com/Rookiestyle/NotesFontSelector) ⭐ 10 | 🐛 0 | 🌐 C# | 📅 2026-06-27 - Customizes the entry notes font.
* [TrayRecentFiles](https://github.com/fdbeirao/KeePassTrayRecentFiles) ⭐ 9 | 🐛 0 | 🌐 C# | 📅 2021-11-30 - Lists recently opened files in the system tray menu.
* [GroupColumn](https://github.com/jnash67/KeePassGroupColumn) ⭐ 9 | 🐛 1 | 🌐 C# | 📅 2025-08-09 - Adds a group column to the entry list.
* [KeePassCPEO](https://github.com/quinterojose/KeePassCPEO) ⭐ 8 | 🐛 1 | 🌐 C# | 📅 2023-12-31 - Adds custom options to the password expiration menu.
* [KeePassTimestampChanger](https://github.com/JanisEst/KeePassTimestampChanger) ⭐ 7 | 🐛 1 | 🌐 C# | 📅 2021-12-01 - Edits entry timestamps; changes can affect synchronization.
* [ReferenceCheck](https://github.com/Rookiestyle/ReferenceCheck) ⭐ 4 | 🐛 0 | 🌐 C# | 📅 2026-06-27 - Displays field references and warns about deleting referenced entries.
* [KeePassTrayIconLockState](https://github.com/Aldaviva/KeePassTrayIconLockState) ⭐ 3 | 🐛 0 | 🌐 C# | 📅 2026-10-11 - Modern Windows tray icon reflecting database lock state.
* [KeeSetPriority](https://github.com/jalorodri/KeeSetPriority) ⭐ 3 | 🐛 2 | 🌐 C# | 📅 2022-03-21 - Configures KeePass process priority.
* [ExtendSelection](https://github.com/georgoswonkos/ExtendSelectionPlugin) ⭐ 2 | 🐛 0 | 🌐 C# | 📅 2025-06-11 - Extends text selection to whole words.
* [Password Modified Column](https://github.com/andrew-schofield/keepass2-passwordmodifiedcolumn) ⭐ 1 | 🐛 0 | 🌐 C# | 📅 2017-06-23 - Adds a column for the password's last modification date.
* [KeepLastEntry](https://github.com/ArtyoZ/KeepLastEntry) ⭐ 0 | 🐛 0 | 🌐 PowerShell | 📅 2026-09-21 - Restores the last selected entry.
* [KeeUnicodeURL](https://github.com/ArtyoZ/KeeUnicodeURL) ⭐ 0 | 🐛 0 | 🌐 C# | 📅 2026-09-23 - Displays Unicode representations of internationalized domain names.
* [Title Display](https://github.com/apollo2k4/titledisplay) ⭐ 0 | 🐛 0 | 🌐 C# | 📅 2022-07-28 - Customizes the main window title.
* [KeePassGroupViews](https://github.com/BlackF1re/KeePassGroupViews) ⭐ 0 | 🐛 0 | 🌐 C# | 📅 2026-11-18 - Per-group column layouts.
* [KPEnhancedEntryView](https://sourceforge.net/projects/kpenhentryview/) - Enhanced entry details panel with editable fields.
* [KeeResize](https://keepass.info/extensions/v2/keeresize/) - Makes additional KeePass dialogs resizable.
* [NotesSearch](https://besch-it.com/keepass-notes-search-plugin-innerhalb-der-kommentare-suchen-search-within-notes-field/) - Searches within entry notes.
* [KeeUIExt](https://keepass.info/plugins.html#keeuiext) - Official plugin extending KeePass interface customization.
* [EditEntryGroup](https://sourceforge.net/projects/editentrygroup/) - Adds a group selector to the entry editor.
* [KPSourceForgeUpdateChecker](https://sourceforge.net/projects/kpsfupdatechecker/) - Update-checking integration for KeePass plugins hosted on SourceForge.
* [KPFieldsAdminConsole](https://sourceforge.net/projects/kpfieldsadminconsole/) - Statistics and bulk editing of entry fields.
* [KeeModifiedBy](https://keepass.info/plugins.html#keemodifiedby) - Records the operating system account and computer that edited an entry.
* [On-Screen Keyboard 2](https://keepass.info/plugins.html#osk2) - Windows on-screen keyboard for the master password dialog.
* [QrCodeGenerator](https://keepass.info/plugins.html#qrcodegen) - Displays passwords as QR codes.

## Tools

### Database Comparison and Merge

* [keepass-diff](https://github.com/Narigo/keepass-diff) ⭐ 371 | 🐛 28 | 🌐 Rust | 📅 2024-08-17 - Command-line tool written in Rust for showing differences between two KeePass database files.
* [KeePassDiff 2](https://github.com/tomlin7/keepassdiff2) ⭐ 19 | 🐛 2 | 🌐 Python | 📅 2026-11-11 - Desktop utility for comparing and merging KDBX databases. ([original version](https://github.com/tomlin7/KeePassDiff) ⭐ 35 | 🐛 2 | 🌐 Python | 📅 2026-06-08)
* [kp-diff](https://github.com/aivanovski/kp-diff) ⭐ 18 | 🐛 8 | 🌐 Kotlin | 📅 2026-06-27 - Command-line tool written in Kotlin for showing differences between KeePass database files.
* [keepass-merge](https://github.com/louib/keepass-merge) ⭐ 8 | 🐛 0 | 🌐 Rust | 📅 2024-12-22 - Command-line utility for merging KDBX databases.
* [keepassmerge (Java)](https://github.com/toby1984/keepassmerge) ⭐ 3 | 🐛 1 | 🌐 Java | 📅 2023-05-31 - Java library, command-line tool and web application for merging KDBX 3.1 and 4.0 databases.
* [KDBX Diff Analyzer](https://github.com/smolkapps/kdbx-diff) ⭐ 1 | 🐛 0 | 🌐 JavaScript | 📅 2026-11-24 - Self-hosted web utility for comparing databases and transferring, importing or deduplicating entries; use only a trusted local instance.
* [go-keepass-diff](https://github.com/hoelzro/go-keepass-diff) ⭐ 0 | 🐛 10 | 🌐 Go | 📅 2025-04-22 - Go utility for comparing KeePass databases.

### Backup and File Synchronization

* [keepass-print](https://github.com/mojoaxel/keepass-print) ⭐ 1 | 🐛 2 | 🌐 JavaScript | 📅 2024-01-21 - JavaScript command-line tool for printing password lists for long-term backup; protect the plaintext output.
* [kdbx-vault-sync](https://github.com/manuel-koch/kdbx-vault-sync) ⭐ 0 | 🐛 0 | 🌐 Shell | 📅 2026-11-27 - Synchronizes KeePassXC vaults across macOS hosts using rsync.
* [keepassxc-webdav-sync](https://github.com/mikap3/keepassxc-webdav-sync) ⭐ 0 | 🐛 0 | 🌐 Shell | 📅 2026-10-25 - WebDAV synchronization integration for KeePassXC.
* [keepass-cloud-syncer](https://github.com/barfi/keepass-cloud-syncer) ⭐ 0 | 🐛 0 | 🌐 PowerShell | 📅 2023-09-12 - PowerShell synchronization utility for KeePass.
* [keepass-bw-sync](https://github.com/crudobi/keepass-bw-sync) ⭐ 0 | 🐛 0 | 🌐 Rust | 📅 2026-11-21 - Early-stage synchronization utility for KeePass and Bitwarden.
* [ns8-passbolt-export](https://github.com/tebbiworld/ns8-passbolt-export) ⭐ 0 | 🐛 0 | 🌐 Vue | 📅 2026-12-02 - NethServer 8 module for encrypted Passbolt backups in KDBX 4.
* [keepassDrive](https://github.com/prygrn/keepassDrive) ⭐ 0 | 🐛 0 | 🌐 Python | 📅 2024-04-07 - Google Drive synchronization helper for KeePass databases.
* [Groceries](https://github.com/sultanuttarik/Groceries) ⭐ 0 | 🐛 0 | 🌐 Python | 📅 2025-04-26 - Windows GUI for scheduled KDBX backups and retention.
* [KeePassXC Cloud Sync](https://github.com/gamba69/KeePassXC-Cloud-Sync) ⭐ 0 | 🐛 0 | 🌐 C# | 📅 2026-11-22 - Windows utility for synchronizing encrypted KDBX files across cloud storage providers.

### Migration and Conversion

* [pass import](https://github.com/pass-extension/pass-import) ⭐ 919 | 🐛 14 | 🌐 Python | 📅 2026-11-29 - Extension for pass that imports KeePass and other password-manager data; its pimport utility also supports KDBX output.
* [Bitwarden to KeePass](https://github.com/davidnemec/bitwarden-to-keepass) ⭐ 226 | 🐛 9 | 🌐 Python | 📅 2026-04-21 - Migrates Bitwarden data to KDBX.
* [lastpass2keepass](https://github.com/anirudhjoshi/lastpass2keepass) ⭐ 164 | 🐛 2 | 🌐 Python | 📅 2016-06-28 - Legacy utility for converting LastPass exports to KeePass XML.
* [enpass-to-keepass](https://github.com/jsphpl/enpass-to-keepass) ⭐ 52 | 🐛 5 | 🌐 Python | 📅 2023-03-31 - Tool for converting Enpass CSV exports for import into KeePass databases with KeePassXC.
* [atk](https://github.com/graynk/atk) ⭐ 45 | 🐛 0 | 🌐 Go | 📅 2025-02-16 - Converts Aegis exports to KeePass-compatible data.
* [Buttercup Importer](https://github.com/buttercup/buttercup-importer) ⭐ 45 | 🐛 26 | 🌐 JavaScript | 📅 2024-04-28 - Library for importing KeePass XML exports into Buttercup; direct KDBX import was removed in version 3.
* [Bitwarden to KeePass (k3karthic)](https://github.com/k3karthic/bitwarden-to-keepass) ⭐ 42 | 🐛 0 | 🌐 Python | 📅 2026-11-02 - Converts Bitwarden exports to KeePass databases.
* [KeePass2 to KeePassX Converter](https://github.com/dvorka/keepass2-to-keepassx) ⭐ 22 | 🐛 0 | 🌐 Java | 📅 2018-08-29 - Java tool for converting KeePass 2 databases to legacy KeePassX format.
* [kp2bw](https://github.com/kjanat/kp2bw) ⭐ 21 | 🐛 3 | 🌐 Python | 📅 2026-12-02 - Migrates KeePass databases to Bitwarden or Vaultwarden.
* [pass-to-keepassxc](https://github.com/proprietary/pass-to-keepassxc) ⭐ 10 | 🐛 0 | 🌐 Python | 📅 2019-12-20 - Migration from pass password stores to KeePassXC.
* [enpass2keepassxc](https://github.com/nilsding/enpass2keepassxc) ⭐ 10 | 🐛 0 | 🌐 Crystal | 📅 2024-07-15 - Converts Enpass JSON exports to KeePassXC-compatible XML.
* [enpasstokeepass](https://github.com/joergschultzelutter/enpasstokeepass) ⭐ 10 | 🐛 1 | 🌐 Python | 📅 2025-08-05 - Imports Enpass JSON exports and attachments into KeePass.
* [bw2kpxc](https://github.com/iamgreggarcia/bw2kpxc) ⭐ 9 | 🐛 1 | 🌐 Python | 📅 2024-02-20 - Converts Bitwarden JSON exports to KeePassXC-compatible CSV.
* [bitwarden-exporter](https://github.com/arpanrec/bitwarden-exporter) ⭐ 5 | 🐛 9 | 🌐 Python | 📅 2026-12-01 - Bitwarden to KeePass export utility.
* [last2kdbx](https://github.com/imyelo/last2kdbx) ⭐ 4 | 🐛 0 | 🌐 TypeScript | 📅 2021-03-11 - Converts LastPass CSV exports to KDBX.
* [enpassjson2keepasscsv](https://github.com/ahilwers/enpassjson2keepasscsv) ⭐ 4 | 🐛 0 | 🌐 Python | 📅 2020-01-19 - Converts Enpass JSON exports into KeePass-compatible CSV.
* [eWallet2KeePass](https://github.com/ormico/ewallet2keepass) ⭐ 3 | 🐛 0 | 🌐 C# | 📅 2017-04-03 - Converts eWallet exports to KeePass XML.
* [migrateKasperskyPasswordManagerToKeePassXC](https://github.com/mikejkelley/migrateKasperskyPasswordManagerToKeePassXC) ⭐ 3 | 🐛 0 | 🌐 Python | 📅 2024-10-18 - Converts Kaspersky Password Manager text exports to CSV for KeePassXC.
* [KeePass Converter](https://github.com/propan/keepass-converter) ⭐ 2 | 🐛 0 | 🌐 Clojure | 📅 2014-01-05 - Converts KeePass exports to CSV files.
* [kp21p](https://github.com/niksamokhvalov/kp21p) ⭐ 2 | 🐛 2 | 🌐 JavaScript | 📅 2023-04-10 - Migration utility for moving from KeePass to 1Password.
* [merge-csv-keepass](https://github.com/skorotkiewicz/merge-csv-keepass) ⭐ 2 | 🐛 0 | 🌐 JavaScript | 📅 2021-06-01 - Merges CSV exports and removes duplicates.
* [bcup2kdbx](https://github.com/dizitart/bcup2kdbx) ⭐ 1 | 🐛 5 | 🌐 JavaScript | 📅 2026-11-16 - Converts Buttercup vaults to KDBX 4.
* [firefox2keepass](https://github.com/calebe94/firefox2keepass) ⭐ 1 | 🐛 0 | 🌐 Shell | 📅 2024-01-10 - Converts Firefox login exports into KeePass-compatible CSV.
* [pass2csv](https://github.com/calebe94/pass2csv) ⭐ 1 | 🐛 0 | 🌐 Shell | 📅 2025-07-11 - Converts pass password-store data into KeePass-compatible CSV.
* [bwkp](https://github.com/Neur0toxine/bwkp) ⭐ 1 | 🐛 0 | 🌐 Go | 📅 2026-11-21 - Bidirectional Bitwarden and KeePassXC migration utility.
* [buttercup-to-keepassxc](https://github.com/kevinoliveira/buttercup-to-keepassxc) ⭐ 1 | 🐛 1 | 🌐 TypeScript | 📅 2024-09-14 - Converts Buttercup exports to KeePassXC-compatible CSV.
* [keyring-to-kdbx](https://github.com/McCio/keyring-to-kdbx) ⭐ 0 | 🐛 9 | 🌐 Python | 📅 2026-04-13 - Migrates system keyring credentials into KDBX.
* [keepass-to-bitwarden-validator](https://github.com/bnutz/keepass-to-bitwarden-validator) ⭐ 0 | 🐛 0 | 🌐 Python | 📅 2026-07-10 - Checks completeness of KeePass to Bitwarden or Vaultwarden migrations.
* [e2kp](https://github.com/haroon/e2kp) ⭐ 0 | 🐛 0 | 🌐 C# | 📅 2020-05-25 - Converts eWallet data into KeePass format.
* [FirefoxPasswordCsv4KeePass](https://github.com/Chronona/FirefoxPasswordCsv4KeePass) ⭐ 0 | 🐛 0 | 🌐 Python | 📅 2026-11-29 - Reformats Firefox CSV exports for KeePass.
* [mrpassword2keepass](https://github.com/nblock/mrpassword2keepass) ⭐ 0 | 🐛 0 | 🌐 Python | 📅 2018-12-13 - Migration from MrPassword to KDBX.
* [keepass-vault-migrator](https://github.com/hb3nce04/keepass-vault-migrator) ⭐ 0 | 🐛 0 | 🌐 Python | 📅 2026-03-11 - Migration utility for moving from KeePass to HashiCorp Vault.
* [sic2kp](https://github.com/nom0x0nk/sic2kp) ⭐ 0 | 🐛 0 | 🌐 Python | 📅 2026-02-21 - Migration from SafeInCloud to KeePass with custom-field support.
* [aegis-keepass](https://github.com/wsj-br/aegis-keepass) ⭐ 0 | 🐛 0 | 🌐 Python | 📅 2026-11-12 - Local web utility for importing Aegis OTP data into KDBX.
* [Antares](https://github.com/be-ys-cloud/Antares) ⭐ 0 | 🐛 0 | 🌐 Go | 📅 2022-09-07 - Imports and exports secrets between KeePass and HashiCorp Vault.
* [kwallet-password-import](https://github.com/Tojori/kwallet-password-import) ⭐ 0 | 🐛 0 | 🌐 C++ | 📅 2026-10-09 - Imports KeePassXC CSV exports into KDE Wallet.
* [KPM2CSV](https://github.com/Th3Shadowbroker/KPM2CSV) ⭐ 0 | 🐛 0 | 🌐 Go | 📅 2022-04-15 - Converts Kaspersky Password Manager exports into CSV.
* [KeePassToKaspersky](https://github.com/hyuse98/KeePassToKaspersky) ⭐ 0 | 🐛 0 | 🌐 Java | 📅 2026-09-22 - Converts KeePassXC CSV exports to the Kaspersky Password Manager format.
* [CSV2XML](https://sourceforge.net/p/keepass/discussion/329220/thread/f7f9fd03/) - PowerShell converter for CSV files with extra fields and groups.
* [CSV2KDBX](https://sourceforge.net/p/keepass/discussion/329220/thread/f5d520fa26/) - PowerShell converter for CSV to KDBX.
* [Proton Pass JSON to CSV](https://sourceforge.net/p/keepass/discussion/329220/thread/5316cf53b3/) - Migration converter for Proton Pass JSON exports.
* [Password Boss JSON to CSV](https://sourceforge.net/p/keepass/feature-requests/2865/) - Migration converter for Password Boss JSON exports.
* [Sydatec Password Guard to CSV](https://sourceforge.net/p/keepass/discussion/329221/thread/56dd1d8e3d/) - Migration converter for Password Guard exports.
* [KeePass XML to CSV](https://sourceforge.net/p/keepass/discussion/329220/thread/1c37d4367c/) - PowerShell converter for KeePass XML exports.
* [KeePass CSV export stylesheet](https://www.yaroc.ch/__contribs__/KeePass_csv_export_xsl/) - Configurable XSL stylesheet for KeePass CSV export.
* [CodeWallet 6 Konverter](https://keepass.info/plugins.html#cw6tocsv) - Converts CodeWallet 6 exports with support for group mapping.
* [eWallet Data Liberator](https://keepass.info/plugins.html#ewalletdatalib) - Migration utility for eWallet data.

### Launchers and Desktop Integration

* [KPass](https://github.com/Angoll/KPass) ⭐ 56 | 🐛 3 | 🌐 Shell | 📅 2022-11-12 - Alfred workflow integrating with KeePassXC.
* [KRunner KeePassXC](https://github.com/naglfar/krunner-keepassxc) ⭐ 34 | 🐛 0 | 🌐 Python | 📅 2026-12-01 - KRunner integration for KeePassXC using Secret Service.
* [Alfred KeePassXC Workflow](https://github.com/lxbrvr/alfred-keepassxc-workflow) ⭐ 26 | 🐛 4 | 🌐 Python | 📅 2022-07-03 - Alfred workflow for accessing KeePassXC entries.
* [ulauncher-keepassxc](https://github.com/pbkhrv/ulauncher-keepassxc) ⭐ 24 | 🐛 19 | 🌐 Python | 📅 2023-07-21 - Ulauncher extension for quickly searching a KeePassXC database.
* [StreamDeck KeePass](https://github.com/VictorGrycuk/StreamDeck-KeePass) ⭐ 11 | 🐛 1 | 🌐 C# | 📅 2024-01-29 - Stream Deck integration for KeePass databases.
* [keepassxc-fzf](https://github.com/creusvictor/keepassxc-fzf) ⭐ 10 | 🐛 0 | 🌐 Shell | 📅 2026-02-18 - Interactive terminal search for KeePassXC entries using fzf.
* [keepassxc-dmenu](https://github.com/natrys/keepassxc-dmenu) ⭐ 9 | 🐛 0 | 🌐 Tcl | 📅 2026-05-15 - Dmenu-based KeePassXC entry selection and Auto-Type.
* [rofi-keepass](https://github.com/M3NIX/rofi-keepass) ⭐ 2 | 🐛 0 | 🌐 Python | 📅 2020-03-10 - Rofi frontend for KeePass.
* [sesam](https://github.com/john-athan/sesam) ⭐ 2 | 🐛 0 | 🌐 Swift | 📅 2026-11-24 - macOS search interface for KeePassXC, 1Password and Keychain.
* [Vicinae KeePassXC](https://github.com/sagebind/vicinae-keepassxc) ⭐ 1 | 🐛 0 | 🌐 TypeScript | 📅 2025-12-02 - Vicinae integration for KeePassXC Auto-Type.
* [alfred-keepass-workflow](https://github.com/ifooth/alfred-keepass-workflow) ⭐ 1 | 🐛 0 | 🌐 Go | 📅 2023-03-26 - Alfred workflow for KeePass.
* [uTools KeePassXC](https://github.com/trentlee0/utools-keepassxc) ⭐ 1 | 🐛 0 | 🌐 TypeScript | 📅 2026-01-14 - uTools launcher integration using KeePassXC CLI.
* [KP Manager](https://github.com/fmartineze/kpmanager) ⭐ 0 | 🐛 0 | 🌐 TypeScript | 📅 2026-11-28 - Launcher for multiple KeePassXC databases.
* [OmaKeePick](https://github.com/mirecad/omakeepick) ⭐ 0 | 🐛 0 | 🌐 Rust | 📅 2026-11-24 - Read-only KeePass picker for Omarchy.
* [SuperCmd KeePass](https://github.com/joaogsleite/supercmd-keepass) ⭐ 0 | 🐛 0 | 🌐 TypeScript | 📅 2026-05-24 - Experimental read-only KDBX viewer for SuperCmd and Raycast.
* [KPLauncher](https://keepass.info/plugins.html#kplauncher) - Official utility for launching KeePass using a selected CPU architecture.

### Credential Integration and Automation

* [keypaste](https://github.com/notinferred/keypaste) ⭐ 861 | 🐛 4 | 🌐 C# | 📅 2026-12-01 - Local KDBX-based secrets manager with configurable approval rules.
* [git-credential-keepassxc](https://github.com/Frederick888/git-credential-keepassxc) ⭐ 320 | 🐛 15 | 🌐 Rust | 📅 2026-10-14 - Git credential helper that uses KeePassXC as a credential store.
* [Ansible KeePass Lookup](https://github.com/viczem/ansible-keepass) ⭐ 129 | 🐛 9 | 🌐 Python | 📅 2024-08-04 - Ansible lookup plugin for KeePass database entries.
* [SecretManagement.KeePass](https://github.com/JustinGrote/SecretManagement.KeePass) ⭐ 122 | 🐛 20 | 🌐 PowerShell | 📅 2024-08-14 - Proof-of-concept KeePass extension for PowerShell SecretManagement.
* [KeePassXC Cryptomator](https://github.com/purejava/keepassxc-cryptomator) ⭐ 115 | 🐛 0 | 🌐 Java | 📅 2026-12-01 - Cryptomator integration for storing vault passwords in KeePassXC.
* [KeePassXC Proxy Rust](https://github.com/varjolintu/keepassxc-proxy-rust) ⭐ 99 | 🐛 3 | 🌐 Rust | 📅 2025-05-30 - Native Messaging proxy for KeePassXC browser integrations.
* [KeePassXC Mail](https://github.com/kkapsner/keepassxc-mail) ⭐ 76 | 🐛 7 | 🌐 JavaScript | 📅 2026-10-19 - MailExtension integration with KeePassXC.
* [KeePass URL Overrides](https://github.com/kvaps/keepass-url-overrides) ⭐ 52 | 🐛 6 | 🌐 Visual Basic | 📅 2023-12-10 - Collection of KeePass 2 URL override scripts.
* [keepassxc-proxy-client](https://github.com/hargoniX/keepassxc-proxy-client) ⭐ 46 | 🐛 4 | 🌐 Python | 📅 2026-07-11 - Command-line client for KeePassXC proxy integration.
* [PowerPass](https://github.com/chopinrlz/powerpass) ⭐ 35 | 🐛 0 | 🌐 C# | 📅 2026-06-02 - PowerShell secrets management with KeePass 2 integration on Windows.
* [keeenv](https://github.com/scross01/keeenv) ⭐ 35 | 🐛 0 | 🌐 Python | 📅 2026-11-30 - Populates application environment variables from a KeePass database.
* [desktop-secrets](https://github.com/it-atelier-gn/desktop-secrets) ⭐ 33 | 🐛 2 | 🌐 Go | 📅 2026-11-29 - Local secrets integration for application configuration and subprocess environments.
* [ansible-keepass](https://github.com/Nekmo/ansible-keepass) ⭐ 26 | 🐛 7 | 🌐 Python | 📅 2020-04-21 - Ansible privilege escalation integration for KeePass.
* [kpxcpc](https://github.com/nwwdles/kpxcpc) ⭐ 17 | 🐛 1 | 🌐 Go | 📅 2024-02-13 - Command-line client for the KeePassXC proxy.
* [keepassxc-cli (biometric wrapper)](https://github.com/mietzen/keepassxc-cli) ⭐ 15 | 🐛 2 | 🌐 Python | 📅 2026-05-22 - KeePassXC command-line wrapper with biometric unlocking.
* [salakala](https://github.com/auth70/salakala) ⭐ 15 | 🐛 0 | 🌐 TypeScript | 📅 2025-10-17 - Application configuration utility with KeePass and other secret providers.
* [keepass-2-file](https://github.com/Dracks/keepass-2-file) ⭐ 13 | 🐛 12 | 🌐 Rust | 📅 2026-11-20 - Command-line tool for generating plaintext config files from secrets stored in a KeePass database.
* [secrets-dispatcher](https://github.com/nikicat/secrets-dispatcher) ⭐ 13 | 🐛 7 | 🌐 Go | 📅 2026-11-26 - Secret Service proxy that adds per-application approval and an audit log in front of any Secret Service keyring, including KeePassXC's, showing which apps read stored entries.
* [keepassxc-ssh-agent](https://github.com/mietzen/keepassxc-ssh-agent) ⭐ 10 | 🐛 0 | 🌐 Python | 📅 2026-10-23 - macOS SSH agent proxy with Touch ID integration.
* [parnas](https://github.com/sndl/parnas) ⭐ 7 | 🐛 6 | 🌐 Kotlin | 📅 2026-04-28 - Configuration parameter storage utility with a KeePass backend.
* [KeePass for SiYuan](https://github.com/Zuoqiu-Yingyi/siyuan-plugin-keepass) ⭐ 7 | 🐛 5 | 🌐 TypeScript | 📅 2026-10-15 - SiYuan plugin; repository is a read-only subtree of the upstream monorepo.
* [Black-Cockpit KeePass collection](https://github.com/Black-Cockpit/keepass) ⭐ 6 | 🐛 1 | 🌐 Python | 📅 2026-10-03 - Ansible collection for managing secrets in KeePass databases.
* [keepass-env](https://github.com/tandav/keepass-env) ⭐ 5 | 🐛 2 | 🌐 Python | 📅 2024-01-22 - Loads configuration values from KDBX databases.
* [keepass-auth-source](https://github.com/fishbacon/keepass-auth-source) ⭐ 3 | 🐛 2 | 🌐 Emacs Lisp | 📅 2025-06-24 - Emacs auth-source integration for KeePass.
* [vault-keepassxc-client](https://github.com/hansmi/vault-keepassxc-client) ⭐ 3 | 🐛 1 | 🌐 Python | 📅 2026-12-01 - Retrieves Ansible Vault passwords through KeePassXC integration.
* [keepass-gradle-plugin](https://github.com/Anvell/keepass-gradle-plugin) ⭐ 1 | 🐛 0 | 🌐 Kotlin | 📅 2025-08-02 - Gradle integration for KeePass-backed project configuration.
* [Tabby KeePass SSH](https://github.com/search5/tabby-ssh-keepass) ⭐ 1 | 🐛 0 | 🌐 TypeScript | 📅 2026-07-22 - Tabby plugin for KeePass-backed SSH authentication.
* [keessh-nogui](https://github.com/gavinwy/keessh-nogui) ⭐ 1 | 🐛 0 | 🌐 Rust | 📅 2025-09-13 - Headless SSH agent using KDBX 4 databases.
* [switchenv](https://github.com/christiaanwesterbeek/switchenv) ⭐ 1 | 🐛 14 | 🌐 JavaScript | 📅 2022-12-03 - Switches application environment files using KeePass entries.
* [keepassxc-wsl](https://github.com/is-blackhole/keepassxc-wsl) ⭐ 1 | 🐛 0 | 🌐 TypeScript | 📅 2026-11-20 - Accesses KeePassXC running on Windows from WSL using its browser integration.

### Scripting and Developer Tools

* [PoShKeePass](https://github.com/PSKeePass/PoShKeePass) ⭐ 255 | 🐛 56 | 🌐 PowerShell | 📅 2020-01-18 - PowerShell module for KeePass.
* [PlgxExtractor](https://github.com/Geograph-us/PlgxExtractor) ⭐ 13 | 🐛 1 | 🌐 C# | 📅 2020-12-28 - Utility for unpacking KeePass plugin packages.
* [KeePassPluginDevTools](https://github.com/dlech/KeePassPluginDevTools) ⭐ 12 | 🐛 5 | 🌐 C# | 📅 2022-05-10 - Helpers for unit testing KeePass plugins.
* [PowerShellKeePass](https://github.com/My-Random-Thoughts/PowerShellKeePass) ⭐ 8 | 🐛 1 | 🌐 PowerShell | 📅 2020-10-29 - PowerShell 5 module for KeePass database management.
* [PlgxUnpacker.Tools](https://github.com/cristianst85/PlgxUnpacker.Tools) ⭐ 3 | 🐛 0 | 🌐 C# | 📅 2024-04-20 - Tools for unpacking KeePass plugin packages.
* [KeePosh](https://github.com/MikeShepard/KeePosh) ⭐ 2 | 🐛 4 | 🌐 PowerShell | 📅 2015-10-07 - PowerShell module for KeePass.
* [KeePass Plugin Boilerplate](https://github.com/zedseven/KeePass-Plugin-Boilerplate) ⭐ 1 | 🐛 0 | 🌐 Batchfile | 📅 2020-09-13 - Starter project for KeePass plugin development.
* [KeePassPluginVifHelper](https://github.com/zedseven/KeePassPluginVifHelper) ⭐ 1 | 🐛 0 | 🌐 C# | 📅 2020-07-06 - Creates and signs plugin version information files.
* [kdbxParser](https://github.com/d-Rickyy-b/kdbxParser) ⭐ 1 | 🐛 0 | 🌐 Go | 📅 2024-04-06 - Command-line viewer for KDBX metadata.
* [KeePassImportExport](https://github.com/thordreier/KeePassImportExport) ⭐ 1 | 🐛 0 | 🌐 PowerShell | 📅 2024-04-05 - PowerShell entry import and export wrappers.
* [SimpleKeePass](https://github.com/TomasBouda/SimpleKeePass) ⭐ 0 | 🐛 0 | 🌐 PowerShell | 📅 2022-09-22 - PowerShell module for KeePass databases.
* [KeepassPowershell](https://github.com/hummigbird1/KeepassPowershell) ⭐ 0 | 🐛 1 | 🌐 C# | 📅 2026-11-01 - PowerShell cmdlets for KeePass databases.
* [KPScript](https://keepass.info/help/v2_dev/scr_sc_index.html) - Official KeePass scripting utility.

### Packaging and Deployment

* [keepass4web-rs](https://github.com/lixmal/keepass4web-rs) ⭐ 56 | 🐛 15 | 🌐 Rust | 📅 2026-12-01 - Rust web server for accessing KeePass databases; review deployment trust before use.
* [Docker KeePassXC](https://github.com/linuxserver/docker-keepassxc) ⭐ 40 | 🐛 0 | 🌐 Dockerfile | 📅 2026-11-26 - Container image with a browser-accessible KeePassXC desktop.
* [KeePassXC Flathub](https://github.com/flathub/org.keepassxc.KeePassXC) ⭐ 35 | 🐛 4 | 📅 2026-10-22 - Flatpak packaging for KeePassXC.
* [KeeWeb on YunoHost](https://github.com/YunoHost-Apps/keeweb_ynh) ⭐ 14 | 🐛 2 | 🌐 HTML | 📅 2026-08-25 - YunoHost package for KeeWeb.

### Other Utilities

* [andcli](https://github.com/tjblackheart/andcli) ⭐ 163 | 🐛 2 | 🌐 Go | 📅 2026-11-15 - Terminal 2FA authenticator supporting KDBX vaults.
* [KeePass Icons](https://github.com/Rhodney/keepass-icons) ⭐ 120 | 🐛 1 | 📅 2025-01-22 - Icon collection for KeePass entries.
* [ykDroid](https://github.com/pp3345/ykDroid) ⭐ 113 | 🐛 11 | 🌐 Java | 📅 2023-06-04 - Android YubiKey challenge-response USB and NFC driver.
* [K2AUSBKeyboard](https://github.com/whs/K2AUSBKeyboard) ⭐ 44 | 🐛 3 | 🌐 Java | 📅 2020-05-14 - USB keyboard plugin for Keepass2Android.
* [medic](https://github.com/sts10/medic) ⭐ 25 | 🐛 6 | 🌐 Rust | 📅 2026-05-28 - Password health checker for KeePass databases.
* [HIBPBloomFilter](https://github.com/mihaifm/HIBPBloomFilter) ⭐ 14 | 🐛 0 | 📅 2025-11-14 - Prebuilt Bloom-filter data for the HIBP Offline Check plugin.
* [KeePass Fidelity](https://github.com/helcel-net/keepass-fidelity) ⭐ 13 | 🐛 0 | 🌐 Kotlin | 📅 2026-12-02 - Android loyalty card manager with standalone KDBX storage or Keepass2Android integration.
* [KeeLink](https://github.com/andreacioni/KeeLink) ⭐ 8 | 🐛 2 | 🌐 Java | 📅 2025-09-02 - Keepass2Android QR-based integration with an optional self-hosted web service.
* [PassUp](https://github.com/1uckyPh4nt0m/PassUp) ⭐ 6 | 🐛 0 | 🌐 Rust | 📅 2021-12-14 - Password update utility supporting KeePass-compatible vaults.
* [keep-in-touch](https://github.com/louib/keep-in-touch) ⭐ 3 | 🐛 0 | 🌐 Rust | 📅 2024-02-11 - Contact manager based on encrypted KDBX 4 databases.
* [keepassxcfilter](https://github.com/johndoe31415/keepassxcfilter) ⭐ 1 | 🐛 0 | 🌐 Python | 📅 2021-12-09 - Filters KeePassXC database entries by tags.
* [KdbxPad](https://github.com/koy77/kdbxpad) ⭐ 0 | 🐛 0 | 🌐 C# | 📅 2026-10-12 - Password-protected text editor using standard KDBX containers.

## Security

* [John the Ripper keepass2john](https://github.com/openwall/john/blob/bleeding-jumbo/src/keepass2john.c) ⭐ 13,983 | 🐛 530 | 🌐 C | 📅 2026-11-16 - Tool for extracting KeePass database hashes for John the Ripper and Hashcat.
* [KeeFarce](https://github.com/denandz/KeeFarce) ⭐ 1,030 | 🐛 4 | 🌐 C++ | 📅 2015-11-17 - Tool for extracting passwords from KeePass 2.x databases directly from memory.
* [KeeThief](https://github.com/GhostPack/KeeThief) ⭐ 963 | 🐛 1 | 🌐 C# | 📅 2020-11-18 - Tool for extracting KeePass 2.x key material from memory and enumerating KeePass trigger-system behavior.
* [mod0keecrack](https://github.com/devio/mod0keecrack) ⭐ 133 | 🐛 2 | 🌐 C | 📅 2018-07-26 - KeePass 2 database master-password cracker.
* [KeePassHax](https://github.com/HoLLy-HaCKeR/KeePassHax) ⭐ 86 | 🐛 0 | 🌐 C# | 📅 2020-12-11 - Historical security research project concerning KeePass process memory exposure.

## Docs and Articles

* [KeePassJava2 Format Notes](https://github.com/jorabin/KeePassJava2#keepassjava2-and-keepass) ⭐ 287 | 🐛 9 | 🌐 Java | 📅 2026-10-10 - Schema and diagram for KeePassJava2 database handling.
* [KeePass Enhanced Security Configuration](https://github.com/onSec-fr/Keepass-Enhanced-Security-Configuration) ⭐ 65 | 🐛 0 | 🌐 PowerShell | 📅 2026-02-23 - Community guide to KeePass security settings; assess advice against the official documentation.
* [KeePass and KeeAgent Setup](https://github.com/mendhak/keepass-and-keeagent-setup) ⭐ 49 | 🐛 2 | 📅 2019-07-27 - Guide to KeeAgent and SSH key management.
* [KeePassXC Specs](https://github.com/keepassxreboot/keepassxc-specs) ⭐ 30 | 🐛 5 | 🌐 HTML | 📅 2020-01-21 - Schema and documentation for KeePassXC database handling.
* [KeePass Chinese Translation](https://github.com/LightAPIs/KeePass-cn) ⭐ 26 | 🐛 0 | 📅 2022-05-11 - Simplified Chinese language resources for KeePass.
* [German passphrase word lists](https://github.com/diplomendstadium/wortlisten) ⭐ 18 | 🐛 0 | 📅 2026-02-11 - German word lists for KeePassXC passphrase generation.
* [KeePass\_plugins](https://github.com/CennoxX/KeePass_plugins) ⭐ 2 | 🐛 0 | 📅 2026-12-01 - Structured metadata and links for plugins listed in the official catalog.
* [Awesome KeeWeb](https://github.com/emamut/awesome-keeweb) ⭐ 2 | 🐛 0 | 📅 2020-06-22 - Additional curated list of KeeWeb plugins and themes.
* [KeePass plugins by Dirk Heitzmann](https://github.com/dirkheitzmann/keepass-plugins) ⭐ 0 | 🐛 0 | 📅 2025-10-31 - Author-maintained overview and version information for KeePass plugins.
* [KDBX from scratch](https://github.com/bongani-m/kdbx-from-scratch) ⭐ 0 | 🐛 0 | 🌐 Rust | 📅 2026-11-21 - Educational Rust KDBX parser and accompanying articles.
* [KeePass Help Center](https://keepass.info/help/base/index.html) - Official KeePass documentation and tutorials.
* [KeePass Edition Comparison](https://keepass.info/compare.html) - Official feature and format comparison of KeePass 1.x and 2.x.
* [KDBX 4](https://keepass.info/help/kb/kdbx_4.html) - Official documentation for the KDBX 4 file format.
* [Reverse Engineered KeePass (KDBX 3) File Format](./doc/kdbx_format.html) - Reverse-engineered documentation for the KDBX 3 file format.
* [Reading a KeePass 2 file with Go](https://www.sysorchestra.com/reading-a-keepass-file-from-go/) - Historical article about parsing KeePass 2 database files with Go. ([local notes](./doc/reading-keepass-2-with-go.md))
* [KeePass file format explained](https://gist.github.com/lgg/e6ccc6e212d18dd2ecd8a8c116fb1e45) - Notes explaining the KeePass database file format.
* [KeePass v2.x (KDBX v3.x) file format](https://gist.github.com/msmuenchen/9318327) - Notes about the KeePass v2.x KDBX v3.x file format.
* [KDBX V4 format](https://palant.info/2023/03/29/documenting-keepass-kdbx4-file-format/) - Detailed article documenting the KeePass KDBX 4 file format.
* [How difficult to crack KeePass master password?](https://security.stackexchange.com/questions/8476/how-difficult-to-crack-keepass-master-password) - Discussion of KeePass master password brute-force resistance.
* [KeePass Plugins and Extensions](https://keepass.info/plugins.html) - Official directory of KeePass extensions.
* [CVE-2023-32784](https://nvd.nist.gov/vuln/detail/CVE-2023-32784) - Security advisory for a memory disclosure issue affecting KeePass before 2.54.
* [KDBX Compendium](https://sseemayer.github.io/kdbx-compendium/1-introduction/index.html) - Developer documentation and interoperability notes for KDBX.
* [Plugin Integrity](https://keepass.info/integrity_etc.html) - Official checksums and signatures for KeePass extensions.
* [KeePass Plugin Installation and Security](https://keepass.info/help/v2/plugins.html) - Official instructions for installing plugins and assessing their trust requirements.
* [KeePass import and export formats](https://keepass.info/help/base/importexport.html) - Official documentation of supported migration and interchange formats.
* [KeePass generic CSV importer](https://keepass.info/help/kb/imp_csv.html) - Official documentation for importing CSV data.

### Docs and Articles RU

* [Настраиваем URL Overrides в Keepass2](https://habr.com/ru/articles/303894/) - Guide to KeePass 2 URL Overrides for SSH, RDP, VNC, and other connections.
* [Пример базы Keepass для сетевого администратора](https://habr.com/ru/articles/304680/) - Practical KeePass database structure and automation examples for network administrators.

***

> _Enhansomed by [enhansome](https://github.com/enhansome) on 2026-12-02._
