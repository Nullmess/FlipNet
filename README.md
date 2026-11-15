<p align="center">
    <img src="assets/branding/flipnet-icon.png" width="160" alt="FlipNet">
</p>

<h1 align="center">
    <strong>FlipNet</strong>
</h1>

<br>

<p align="center">
    🐬 Weave prototype FAP for Flipper Zero network access without Wi-Fi hardware.<br>
    <sub>For administration, diagnostics, and authorized security testing only.</sub>
</p>

<p align="center">
    <a href="https://github.com/nullmess/FlipNet/stargazers">
        <img src="https://img.shields.io/github/stars/nullmess/FlipNet?style=flat&logo=github" alt="Stars">
    </a>
    <a href="https://github.com/nullmess/FlipNet/releases/latest">
        <img src="https://img.shields.io/github/v/release/nullmess/FlipNet?style=flat&label=release" alt="Release">
    </a>
    <a href="LICENSE">
        <img src="https://img.shields.io/github/license/nullmess/FlipNet?style=flat" alt="License">
    </a>
    <img src="https://hits.sh/github.com/nullmess/FlipNet.svg?label=views" alt="Views">
</p>

<p align="center">
    <img src="assets/branding/flipnet-cover.png" alt="FlipNet preview" width="900">
</p>

---

## ✨ Features

- USB and BLE communication with automatic USB priority
- Dynamic menus based on the active PC or Android companion
- DNS, TLS, HTTP, port scanning and network discovery
- Device health, security, services, VPN and phone information
- Web search, weather, RSS feeds and Wikipedia
- Calculator, units, currency, translation and time tools
- Android application launcher from the Flipper Zero
- Android Companion view combining phone and gateway monitoring
- Android file manager for Flipper SD/internal storage
- Monitors, alerts and protected automation actions
- Targets, groups, favorites and local history
- Declarative desktop plugins without executable code
- Silent background connection checks
- Loading screens shown only for user-requested operations

---

## 🛠️ Useful Commands

```text
make fap             Build the Flipper application
make fap-launch      Build and launch it on the Flipper
make android         Build the Android APK
make android-install Build and install the Android APK
make bridge-wheel    Build the Python gateway wheel
make bridge-install  Install the Python gateway
make clean           Remove generated outputs
```

---

## 🖇️ Architecture

```text
Flipper Zero
    ├── USB CDC ─── PC gateway
    ├── BLE ─────── PC gateway
    ├── USB OTG ─── Android gateway
    └── BLE ─────── Android gateway
```

In Auto mode, FlipNet tries USB first, then BLE, then switches to Offline when no gateway is available.

---

## 🧩 Plugins

FlipNet plugins are declarative `.flipnet-plugin` packages. They cannot contain executable code.

```sh
flipnet-bridge plugin validate ./my-plugin.flipnet-plugin
flipnet-bridge plugin install ./my-plugin.flipnet-plugin --sha256 CHECKSUM
flipnet-bridge plugin list
```

---

## 👤 Author

Give a ⭐️ if this project helped you!

---

## 📄 License

Copyright © 2026 [Nullmess](https://github.com/Nullmess).

This project is licensed under the [MIT License](LICENSE).
