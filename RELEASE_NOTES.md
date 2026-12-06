# HyGrow update notes

## December 2026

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
