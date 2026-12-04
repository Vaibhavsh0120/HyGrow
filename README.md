<p align="center">
  <img src="HyGrow_Docs/media/hygrow-banner.jpg" width="100%" alt="Illustration of a tabletop hydroponic system with leafy greens and a sensor enclosure">
</p>

<h1 align="center">HyGrow</h1>

<p align="center"><strong>Hydroponic monitoring, crop logs, and farm tools</strong></p>

<p align="center">
  <a href="https://hygrow-india.duckdns.org/">Open the web app</a> ·
  <a href="https://github.com/Keys-3/HyGrow_Software/releases/latest">Get the mobile app</a> ·
  <a href="#quick-start">Run HyGrow locally</a>
</p>

<p align="center">
  <a href="https://github.com/Keys-3/HyGrow_Software/actions/workflows/verify.yml"><img src="https://github.com/Keys-3/HyGrow_Software/actions/workflows/verify.yml/badge.svg?branch=main" alt="Software checks"></a>
  <a href="https://github.com/Vaibhavsh0120/HyGrow_IoT/actions/workflows/verify.yml"><img src="https://github.com/Vaibhavsh0120/HyGrow_IoT/actions/workflows/verify.yml/badge.svg?branch=main" alt="Firmware checks"></a>
  <a href="https://github.com/Keys-3/HyGrow_Software/releases/latest"><img src="https://img.shields.io/github/v/release/Keys-3/HyGrow_Software?label=mobile" alt="Latest mobile release"></a>
</p>

HyGrow is a college project that connects an ESP32-S3 grow controller to an Android, iOS, and web app. Use the dashboard to check a growing system, then follow each crop from planting to harvest in Plant Logs.

| Area | What you can do |
| --- | --- |
| **Dashboard** | Check air temperature, humidity, VPD, pH, TDS, reservoir level, light, and water temperature as the enabled sensors report them. See alerts and recent trends. |
| **Plant Logs** | Start a crop cycle for a device, record observations and photos, see trends, mark a harvest, and export records. |
| **Devices** | Pair a board over Bluetooth, name it, and recover its Wi-Fi connection. Rename a device without changing its permanent UID. |
| **Web Doctor** | Open the board’s own web dashboard for sensor diagnostics, calibration, and demo mode. |
| **Plant and farm tools** | Use configured disease and growth services, manage inventory, list produce, and track orders. |

## How it works

```mermaid
flowchart LR
    Sensors[Grow-system sensors] --> Board[ESP32-S3]
    Board <-->|Diagnostics and calibration| Doctor[Web Doctor]
    Board <-->|Bluetooth setup on mobile and supported browsers| App[Android, iOS and web]
    Board -->|Authenticated Direct Wi-Fi| App
    Board -->|Paired cloud upload| API[Express API]
    API <-->|Accounts, dashboard readings, crop summaries and orders| Postgres[(PostgreSQL)]
    API -->|Rate limits and temporary coordination| Redis[(Redis)]
    Postgres -->|Committed telemetry outbox| Worker[Telemetry worker]
    Worker -->|Raw sensor readings| Mongo[(MongoDB)]
    API -->|Cloud dashboard and Plant Logs| App
    API -->|Plant inference| AI[Configured AI services]
```

| View | Where the readings come from |
| --- | --- |
| Cloud dashboard | A paired ESP32 sends signed telemetry to the Express API. The app requests the latest device reading through the API. |
| Direct dashboard | Android, iOS, and supported browsers discover the selected paired ESP32 on the same Wi-Fi. |
| Plant Logs | The app reads its account's daily summaries, notes, and photos through the Express API. |
| Raw telemetry | MongoDB stores accepted samples for seven days from server receipt. |

Use Cloud when the browser cannot reach the board directly. Missing or disabled readings stay unavailable. Choose **Calibrate sensor** in device settings to open Web Doctor in a separate browser tab or in the mobile app. [Telemetry and crop history guide](https://github.com/Keys-3/HyGrow_Software/blob/main/docs/TELEMETRY.md)

The [research architecture figures](HyGrow_Docs/research/architecture) include 300 DPI PNGs for the firmware, frontend, backend workflows, complete system, and module architecture.

## Get the app

| Platform | Where to start |
| --- | --- |
| Web | Open the [HyGrow web app on Oracle](https://hygrow-india.duckdns.org/) and sign in to the dashboard. |
| Android | Download the APK from the [latest mobile release](https://github.com/Keys-3/HyGrow_Software/releases/latest). |
| iOS | Download the unsigned IPA from the [same release](https://github.com/Keys-3/HyGrow_Software/releases/latest) for LiveContainer or external signing. |
| LiveContainer | In **Sources → +**, paste the permanent [HyGrow source URL](https://github.com/Keys-3/HyGrow_Software/releases/latest/download/apps.json). It follows the latest successfully published release. |

## Quick start

### Run the software on Windows

Install **Node.js 22.13+** and use **PowerShell 5.1 or newer**. Install `age` if you’ll restore the encrypted environment backups.

```powershell
git clone --recurse-submodules https://github.com/Vaibhavsh0120/HyGrow.git
Set-Location HyGrow/HyGrow_Software
.\dev.ps1
```

| Menu option | Use it to |
| --- | --- |
| **1 · Setup** | Install frontend and backend dependencies from their own lockfiles. |
| **2 · Decrypt** | Restore both local `.env` files with your private age key entered in the terminal. If setting up a new environment, fill in the two `.env.example` templates instead. |
| **3 · Encrypt** | Back up the local environment files as `.env.age` for Git. |
| **4 · Check environment** | Check that both `.env` files have exactly the keys in their templates. |
| **5 · Local** | Start the frontend and local API. Open the URL printed by Expo. The API defaults to port 3000. |
| **6 · Hosted** | Start the frontend against the hosted API. |

Stop the services with **Ctrl+C**. The [software guide](https://github.com/Keys-3/HyGrow_Software#run-locally) covers direct commands, native LAN development, and environment setup. [Docker deployment](https://github.com/Keys-3/HyGrow_Software/blob/main/docs/DOCKER.md) is also available.

If the repository was cloned without its components, run `git submodule update --init --recursive` from the project root.

### Set up an ESP32-S3 board

Follow the [wire and flash steps](https://github.com/Vaibhavsh0120/HyGrow_IoT#first-setup) and the [wiring diagram](https://github.com/Vaibhavsh0120/HyGrow_IoT/blob/main/docs/ESP32-S3%20Sensor%20Wiring%20Diagram.png). For a managed board, the path is:

```mermaid
flowchart LR
    A["Enroll and flash the board"] --> B["Open Manage devices → Add device"]
    B --> C["Find the board over Bluetooth"]
    C --> D["Choose saved or new Wi-Fi and enter the device access password"]
    D --> E["Open Dashboard and start a crop in Plant Logs"]
```

Hold **BOOT** for **3 seconds**, then release to turn Bluetooth pairing on or off. The onboard light blinks green while pairing is open, and pairing closes after **5 minutes**. A **30-second** hold and release clears pairing and Wi-Fi while preserving pins and calibration. Managed enrollment requires the matching deployed API. [Coolify deployment and device enrollment guide](https://github.com/Keys-3/HyGrow_Software/blob/main/docs/COOLIFY.md#device-lifecycle)

## Repository map

See the [maintenance and release guide](MAINTENANCE.md) for the checks, deployment steps, and customer support priorities across these repositories.

| Component | Where to work |
| --- | --- |
| [HyGrow Software](https://github.com/Keys-3/HyGrow_Software) | `Frontend` for Expo and native modules, `Backend` for the API, and `deploy` for the Coolify web container. |
| [HyGrow IoT](https://github.com/Vaibhavsh0120/HyGrow_IoT) | ESP32-S3 firmware, sensor drivers, Bluetooth setup, and the local Web Doctor. |
| [HyGrow AI](https://github.com/sam120904/HyGrow_AI) | Training and deployment code for the leaf disease classifier. |
| [Project documents](HyGrow_Docs/) | Project synopsis, presentations, and research notes. |

The software, firmware, and AI are Git submodules. Publish component changes before updating their references here.

If HyGrow helps with your project, [star this repository](https://github.com/Vaibhavsh0120/HyGrow).
