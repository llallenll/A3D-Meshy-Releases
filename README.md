<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.png">
    <img src="images/logo-light.png" alt="A3D Meshy" width="360">
  </picture>
</p>

<p align="center"><b>Your MeshCore radios on one page, running at home on your own computer.</b></p>

<p align="center">
  <a href="https://github.com/llallenll/A3D-Meshy-Releases/releases/latest/download/A3D-Meshy-Mac.pkg"><img src="images/get-mac.png" alt="Download for Mac" height="52"></a>
  &nbsp;
  <a href="https://github.com/llallenll/A3D-Meshy-Releases/releases/latest/download/A3D-Meshy-Windows.exe"><img src="images/get-windows.png" alt="Download for Windows" height="52"></a>
</p>

<p align="center">Mac: macOS 13 or newer &nbsp;·&nbsp; Windows: 64-bit &nbsp;·&nbsp; <a href="../../releases/latest">What's new</a></p>

![The Overview page with new messages, a small map and the latest packets](images/overview.png)

## What you can do

| Page | What it's for |
|---|---|
| **Messages** | Read and send channel and direct messages from any browser at home. |
| **Live map** | Watch packets travel from radio to radio as they happen. |
| **Nodes and packets** | See who is around, how strong they are and what is on the air. |
| **Updates over WiFi** | Update your Heltecs without a cable. |
| **Fleet** ★ | Check battery, traffic and settings of your repeaters. |
| **Hop test, Path check, Analytics** ★ | Find out how well your mesh works. |
| **Offline maps, Webhooks** ★ | Use the map without internet, and send alerts to Discord or Slack. |

★ Free with a Genuine board from A3D. With other boards it needs Premium, $20 a month.

![The live map with a message traveling between radios](images/map.png)

<table>
  <tr>
    <td width="74%"><img src="images/fleet.png" alt="The Fleet page with three repeaters and a map of who hears whom"></td>
    <td width="26%"><img src="images/phone.png" alt="Messages on a phone"></td>
  </tr>
</table>

## Get started

1. **Install.** Download the installer above and open it.
2. **Open A3D.** Press **Open A3D** in the launcher and make your profile.
3. **Connect your Heltec V3.** The page shows you how. Your Heltec joins your WiFi, shows a six-digit code, and you type it in.

A3D Meshy keeps running in the background. Its button is in the menu bar on a Mac and in the taskbar on Windows.

<details>
<summary><b>Your computer warns about the installer?</b></summary>

<br>

The installers don't have a paid Apple or Microsoft certificate yet, so both systems warn you. Only download them from this page.

- **Mac:** open System Settings, then Privacy & Security, and choose **Open Anyway**.
- **Windows:** choose **More info**, then **Run anyway**.

</details>

<details>
<summary><b>Updating</b></summary>

<br>

- **The console:** Settings, Panel updates.
- **Your Heltecs:** Settings, Device updates.

Both check A3D's signature before anything is installed. You can also run a newer installer over the old one. Your data stays.

</details>

<details>
<summary><b>Which radios work?</b></summary>

<br>

Heltec V3 boards with A3D firmware, which is [MeshCore](https://github.com/meshcore-dev/MeshCore) with A3D's part added. Boards from A3D come ready. You can put it on your own Heltec V3 with a USB cable, from the Devices page.

</details>

## Your data stays with you

Messages, contacts and settings are kept on your computer. A3D's service only receives what it needs to check Premium and Genuine boards: your console's ID and version, and for a Genuine board its serial, public key and firmware version. It never gets your messages, contacts, location or WiFi details. Payments are handled by Stripe.

## Licenses

A3D Meshy is © 2026 A3D. All rights reserved. See [LICENSE.md](LICENSE.md).

It is built with the work of many others, who keep their own licenses:

| Part | Made with | Full texts |
|---|---|---|
| Firmware | MeshCore (MIT), Arduino core for ESP32 (LGPL 2.1), RadioLib (MIT) and more | [firmware/LICENSES.txt](firmware/LICENSES.txt) |
| Console | MapLibre GL JS (BSD), Preact (MIT), htm and esptool-js (Apache 2.0), ws (MIT), Outfit (OFL 1.1) | [licenses/console.txt](licenses/console.txt) |
| Mac and Windows app | Electron (MIT) and Chromium (BSD and others) | [licenses/electron.txt](licenses/electron.txt), [licenses/chromium.html](licenses/chromium.html) |

Maps come from [OpenFreeMap](https://openfreemap.org), © [OpenMapTiles](https://openmaptiles.org), with data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors.

A3D Meshy is not made by or connected to MeshCore, Heltec, Apple or Microsoft.
