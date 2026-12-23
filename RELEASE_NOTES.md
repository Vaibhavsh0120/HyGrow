# HyGrow update notes

## December 2026

- App 1.8.2 shows the current reading source and puts a Pairing mode switch in Device settings. Bluetooth works during verified pairing. Auto checks that Direct has recovered before leaving a healthy Cloud connection. Removing a board clears its local key and changing the primary owner cancels pending firmware downloads.
- Firmware 3.2.19 verifies a fresh Wi-Fi connection when a password changes on the same network. Five incorrect device passwords start a 30-second wait. Firmware 3.2.18 added sample timing and Wi-Fi status for the Bluetooth dashboard.
- App 1.8.1 shows all enabled sensors in two columns on phones. Scroll down for the remaining readings. A floating firmware notice opens What’s new for the selected device. It hides while scrolling, and the close button dismisses that release for this board. Only the primary owner can confirm installation.
- App 1.8.0 and firmware 3.2.17 add guided Wi-Fi changes in Manage devices. Release BOOT at steady blue, or use Pairing mode on the board's local Wi-Fi. After password verification, the board reports nearby networks, signal strength and live readings over Bluetooth. Retry a failed connection without resetting ownership or ending a crop.
- The installed app opens with an animated welcome. The website keeps its public project pages, and account forms use one centered card. Six public pages have canonical URLs and a sitemap.
- Phone, iPad, and desktop layouts give actions consistent placement. Temporary feedback stays out of the card layout.
- Crop logs use estimated stages by crop and date, offer fitted daily reading tiles, and show all available chart sensors in one selector. Exports support a chosen date range and CSV, JSON, or a ZIP with available photos.
- Each device reports its hardware sensor state separately from crop alert settings. Older crop cycles use the crop’s night limits when a separate night profile was never saved. Previously saved readings remain accessible after a sensor is switched off.
- Firmware 3.2.16 reorganizes Web Doctor settings for access, hardware, and timing. Water-level calibration stays in Live Calibration and remains accessible from HyGrow’s device settings. The firmware build verifies that bundled assets match across Windows and Linux.
- GitHub Actions waits for software and database checks before sending the existing deployment request to Coolify or publishing a mobile OTA update. Encrypted environment backups cover the repository root and both software packages.
- The optional root environment file is for pgAdmin access. The backend uses separate, descriptive environment names for the Hugging Face disease and growth models.
- A fresh software checkout can use the hosted Coolify API over HTTPS. The hosted flow uses the deployed database and device authentication configuration, with no local database setup.
- The server environment names identify the device-token signing key and the public web origin used in account emails. Coolify supplies the signing key to the API. Direct readings use a separate paired-board credential.
- Coolify production values are backed up as encrypted environment files. Isolated development uses a separate `.env.local` file. The production API requires MongoDB alongside PostgreSQL and Redis.
- The Firmware Update page distinguishes an available update, an active install, a failed check, and owner-only access. Desktop controls align with their panels and phone controls sit below their related text.
- `dev.ps1 SetupLocal` creates an isolated development profile and a development device signing key. The Coolify backups remain separately restorable and usable with the hosted workflow.
- Each root README links to current guides and dated records. The software quick start uses the numbered setup menu, and detailed crop, firmware, account, and environment procedures live in their guides.
- The AI and IoT READMEs introduce each component and its architecture. Their documentation indexes link to the full model, board setup, and firmware guides. Firmware verification still compares against the previous revision after a commit is amended.
- The software uses the Coolify account, telemetry, and marketplace APIs. The retired Firebase services, scheduler, and Razorpay checkout were removed from source. Existing paired-device records and wire identifiers are preserved.
