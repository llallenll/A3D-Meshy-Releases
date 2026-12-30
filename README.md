# A3D Meshy downloads

The website and firmware for A3D Meshy devices.

## Install the console

1. Install [Node.js](https://nodejs.org) 22.13 or newer on the computer that will run it.
2. Download `a3d-meshy-console-….tar.gz` from the [newest release](../../releases/latest) and unpack it.
3. Open a terminal in the unpacked folder and run `npm start`.
4. Open the address it prints.

Already have a console? Open Settings, then Panel updates.

## What is here

- **Releases:** the console. `panel.json` holds the version and A3D's signature, which a console checks before it updates itself.
- **`firmware/`:** signed updates for Heltec V3 devices from A3D. Your console finds these and installs them over WiFi, so there is nothing to download by hand. They are built from [MeshCore](https://github.com/meshcore-dev/MeshCore). Licenses are in `firmware/LICENSES.txt`.

Only devices flashed by A3D or by your own console can connect.
