<div align="center">

# 🎮 NX2-Lite

### A standalone Raspberry Pi Zero 2 W companion for SmileBASIC on Nintendo Switch 2

Automates bootstrap **writing, saving, loading and execution** over USB HID — with its own Wi-Fi access point and web dashboard.

**No PC. No router. No desktop tether.**

<br/>

![Platform](https://img.shields.io/badge/platform-Raspberry%20Pi%20Zero%202%20W-C51A4A?logo=raspberrypi&logoColor=white)
![OS](https://img.shields.io/badge/OS-Debian%2013%20·%20aarch64-A81D33?logo=debian&logoColor=white)
![Backend](https://img.shields.io/badge/backend-Flask%20%2B%20Waitress-000000?logo=flask&logoColor=white)
![Access Point](https://img.shields.io/badge/Wi--Fi%20AP-192.168.4.1-4C9A2A)
![Interface](https://img.shields.io/badge/USB-HID%20keyboard-0A7EA4)
![Status](https://img.shields.io/badge/status-beta-F5A623)
![License](https://img.shields.io/badge/license-pending-lightgrey)

</div>

---

NX2-Lite replaces the permanently connected desktop computer usually required during SmileBASIC exploit execution and KaiHen install. A **Raspberry Pi Zero 2 W** hosts a lightweight web interface, broadcasts its own Wi-Fi access point and exposes a USB HID keyboard interface. The device is designed to be driven from a **phone, tablet or computer** using a local browser.

> [!NOTE]
> Everything runs on the Pi itself — no cloud service and no existing home network are required for the intended setup workflow.

---

## ✨ Features

- 🧍 **Standalone operation** — local browser-based control, without relying on a cloud service or an existing home network for the intended setup workflow.
- 📶 **Built-in Wi-Fi access point** — `NX2-Lite`, with a fixed local address of **`192.168.4.1`**.
- ⚙️ **Wi-Fi settings** — scan nearby 2.4 GHz networks, connect via NetworkManager, reuse saved profiles, and display the active connection and IP.
- 🔀 **Dynamic channel management** — the access point adapts to the channel of the external Wi-Fi connection. Brief disconnections are expected when channels change.
- 🛡️ **Wi-Fi Guardian** — an independent systemd watchdog checks the AP roughly every 20 s and attempts recovery when needed, with shared locking to coordinate with network changes.
- ✅ **Connection verification** — checks actual Wi-Fi association and IP assignment, with rollback attempts on failure and browser-side reconnection feedback.
- ⌨️ **USB HID keyboard** — Linux USB gadget interface for supported text-entry workflows using a US keyboard layout.
- 📄 **BASIC file workspace** — upload, preview, store and remove `.bas` files; checksum validation, selectable typing speeds, progress reporting and cancellation.
- 🧩 **Component management** — local controls and activity logs for configured development components. External integrations are optional.
- 📊 **System dashboard** — RAM, swap, storage, CPU load, uptime, backend resource usage and component logs.
- 🚀 **Automatic startup** — web server, access point, USB gadget and recovery timer are all managed by systemd.

---

## 🖼️ Interface previews

The responsive web dashboard is designed for local access from a phone, tablet or computer. These illustrations reproduce the v0.3.2 interface layout using demonstration data; they are not live device screenshots.

| BASIC file workspace | Wi-Fi settings |
| :---: | :---: |
| <img src="screenshots/01-install.svg" alt="NX2-Lite BASIC file workspace preview" width="420"> | <img src="screenshots/02-settings.svg" alt="NX2-Lite Wi-Fi settings preview" width="420"> |
| File upload, program preview and typing speed | Network scanning, active connection and access point status |

| System resources | Activity log |
| :---: | :---: |
| <img src="screenshots/03-system.svg" alt="NX2-Lite system resources preview" width="420"> | <img src="screenshots/04-logs.svg" alt="NX2-Lite activity log preview" width="420"> |
| Available memory, backend usage and uptime | Local diagnostics and recovery events |

---

## 🧰 Hardware

| Item | Purpose |
| --- | --- |
| **Raspberry Pi Zero 2 W** | Reference hardware |
| **microSD card** (16 GB used in development) | Operating system and application |
| **Reliable micro-USB power supply** | Power |
| **USB data cable / suitable adapter** | USB gadget connection for compatible host devices |
| **Phone, tablet or computer** | Local web interface |

---

## 🏁 Intended first-run experience

Once the public image has been prepared and tested:

1. **Download** the beta image from GitHub Releases and verify its published SHA-256 checksum.
2. **Flash** the image to a compatible microSD card using Raspberry Pi Imager or another trusted tool. ⚠️ *This erases the selected card.*
3. **Insert** the card into the Pi and power it on.
4. **Join** the device's `NX2-Lite` Wi-Fi network using the installation credentials supplied with the release.
5. **Open** **http://192.168.4.1:8080** in a browser.
6. **Configure** an optional external 2.4 GHz Wi-Fi connection under **Settings**.
7. **Use** the dashboard and supported local development tools as needed.

> [!TIP]
> The intended workflow does **not** require SSH, a desktop installation or manual Linux configuration.

---

## 🌐 Network architecture

```mermaid
flowchart TD
    ext["Optional external Wi-Fi"] --> wlan0["wlan0 - Wi-Fi client"]
    wlan0 --> pi["Raspberry Pi Zero 2 W<br/>Debian 13 / aarch64"]
    pi --> ap0["ap0 - NX2-Lite AP<br/>192.168.4.1"]
    ap0 --> client["Phone / Tablet / PC<br/>HTTP port 8080"]

    style ap0 fill:#14532d,stroke:#22c55e,color:#dcfce7
    style client fill:#1e3a8a,stroke:#3b82f6,color:#dbeafe
```

The Pi Zero 2 W uses a **single Wi-Fi radio**, so its client and access-point interfaces must share a channel. A network change can briefly interrupt the browser connection — reconnect to the `NX2-Lite` access point if needed. The access point always retains its configured local IP. An external router using the same subnet may require a different configuration; this scenario has not been validated.

---

## 🧱 Software architecture

| Component | Role |
| --- | --- |
| **Debian 13** (aarch64) | Operating system |
| **Python / Flask / Waitress** | Local web backend |
| **HTML / CSS / JavaScript** | Browser interface |
| **NetworkManager / nmcli** | Wi-Fi connection management |
| **Linux ConfigFS / USB HID** | Virtual keyboard interface |
| **systemd** | Startup and recovery orchestration |

### Services

| Unit | Role |
| --- | --- |
| `nx2-lite.service` | Web application on TCP port 8080 |
| `nx2-wifi.service` | Access point initialization |
| `nx2-wifi-watchdog.timer` | Periodic access-point health check |
| `nx2-wifi-watchdog.service` | Access-point recovery when needed |
| `nx2-hid-gadget.service` | USB HID gadget initialization |
| `NetworkManager.service` | Network management |

---

## 🧪 Validation status

Tested on the development Raspberry Pi Zero 2 W:

| | Check |
| --- | --- |
| ✅ | Automatic web server, AP and USB gadget startup after reboot |
| ✅ | Watchdog timer persistence across reboot |
| ✅ | Automatic AP recovery after deliberate deactivation |
| ✅ | Scan and switch between two configured networks on different channels |
| ✅ | Preserve AP IP after a successful network switch |
| ✅ | Browser reconnection feedback during network changes |
| ✅ | USB HID device initialization and configured UDC state |
| ✅ | Local web API health check after reboot |
| ⬜ | Cold boot with no known external Wi-Fi available |
| ⬜ | Connect to a completely new network from the first-run UI |
| ⬜ | Restore and test the sanitized image on a separate microSD |
| ⬜ | Validate installation-specific credentials, identity and access controls |

---

## 🔐 Security and privacy

> [!WARNING]
> The development web interface is currently **HTTP-only** and provides **no application-level authentication**. It is intended for **trusted local networks only**. Do **not** expose port 8080 to the Internet or to untrusted shared networks. The beta's first-run access-control and credential setup remain to be finalized.

The public image must **not** contain personal Wi-Fi profiles, saved passwords, private SSH keys, personal logs, shell history, unique credentials or recoverable remnants of private data. Each installation should have its own system identity and SSH host keys if SSH is enabled. **Never publish a raw backup of a personal microSD card.**

Use the device only with hardware and software you are authorized to access. NX2-Lite is an **independent project, not affiliated with or endorsed by Nintendo**. No commercial games, proprietary firmware, keys or unauthorized third-party binaries are intended to be distributed with this repository. Optional third-party components must be reviewed for licensing and redistribution permissions before release.

---

## 📦 Releases

Planned initial release artifacts:

- `NX2-Lite-v0.3.2-beta1.img.xz` — sanitized, bootable system image
- `SHA256SUMS.txt` — release integrity checksums
- `CHANGELOG.md` — changes and known limitations

> No download link is provided until the image is built and validated. The repository is documentation-first; the source and redistribution scope will be decided before publication.

---

## 🗺️ Roadmap

- [ ] Complete standalone boot and new-network enrollment testing
- [ ] Finalize first-run security and credential provisioning
- [ ] Produce a clean, reproducible public image
- [ ] Document supported hardware and optional integrations
- [ ] Evaluate optional OLED status display and physical controls

---

## 💬 Feedback

When reporting a problem, please include the **NX2-Lite version**, **Pi model**, **affected feature** and relevant **redacted** logs.

> [!CAUTION]
> Never post passwords, private keys or personal network configuration.

---

## 📄 License

Project licensing and third-party redistribution notices are **pending review**. No open-source license is asserted by this draft.

<div align="center">
<sub>NX2-Lite · an independent homebrew project · not affiliated with Nintendo</sub>
</div>
