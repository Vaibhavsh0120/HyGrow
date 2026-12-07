# HyGrow maintenance and release guide

## Where to make changes

| Area | Owning checkout | Verification |
| --- | --- | --- |
| Dashboard, mobile, account, cloud, and customer records | `HyGrow_Software` | Run `npm test` and `npm run typecheck` in `Frontend`. Run `npm run build:web` for web changes and `npm test` in `Backend` for API changes. |
| ESP32 sensors, pairing, telemetry, firmware updates, and Web Doctor | `HyGrow_IoT` | Follow its `AGENTS.md` for versioning, asset checks, firmware build, and LittleFS build. Verify device behavior on a lab board. |
| Models and inference | `HyGrow_AI` | Check the owning model or service and reproduce against its fixture or evaluation data. Review any changed software API contract. |
| Research and product materials | `HyGrow_Docs` | Trace factual claims to owning source, test output, or bench evidence. |

## From change to release

1. Inspect the owning checkout and root pins. Reproduce the issue through the normal dashboard, app, API, or device flow. Record the scope and the expected result.
2. Use test accounts, simulated boards, and a dedicated lab unit for writes. Verify the happy path, bad input, retries, and the effect of switching accounts or devices where applicable. Keep raw credentials and personal data out of evidence.
3. Review the staged diff and test the affected entry points before pushing. For a software release, choose **Change software version** in `HyGrow_Software/dev.ps1` and commit the updated app manifest. A version increase on `main` starts mobile builds, the Expo update, and Coolify deployment after checks pass. Push owning repositories first, then update the root pins. Use commit IDs to match GitHub checks, deployments, and releases.
4. Validate official firmware updates on a lab board before a wider rollout. The [software firmware guide](https://github.com/Keys-3/HyGrow_Software#firmware-updates) documents the per-device CLI. Record the board model, installed version, target version, update result, and actual reboot behavior. Where possible, exercise power loss during download and rollback after an unhealthy trial boot. Keep the last known-good firmware and a USB recovery path available.
5. For an incident, record when it started, the affected software and firmware revisions, and one reproducible symptom. Tie reports to request IDs and boot IDs when available. Give the customer a status and next action in plain language.

## Priorities before customer shipments

| Priority | What to build | What to verify |
| --- | --- | --- |
| Provisioning | Give each board a permanent serial, hardware revision, unique enrollment secret, and QR-assisted pairing. Document Wi-Fi requirements, owner transfer, and replacement. | Pair two new boards, switch between them, change Wi-Fi, and transfer one to another account. |
| Release safety | Validate stable firmware on lab hardware before wider rollout. Start stable rollouts with a small group. Add a release pause, firmware compatibility by hardware revision, and independent signing for production images. | Try a wrong model and a modified image. Exercise a power cut during download and a failed trial boot on hardware. Confirm pairing, calibration, and queued readings survive. |
| Device security | Replace shared setup passwords with per-device credentials. Encrypt Web Doctor's local transport and rotate the board's Direct access key when ownership changes. Validate Secure Boot and flash encryption on manufacturing test units. | Verify that a removed owner loses cloud and local access. Check signed update and recovery behavior with the production provisioning settings. |
| Customer support | Add a redacted support bundle with device model, firmware version, last contact, reset reason, sensor faults, and update history. Show users what the bundle contains before sharing it. | Reproduce an outage from the bundle without requesting the customer's Wi-Fi password or account token. |
| AI maintenance | Add a repeatable two-board simulator and staging account setup. Make CI, deploy, health, and release state readable by machine. Give automation read-only support access by default and keep write access scoped to the target and action. | Hand a fresh maintainer one failing scenario and verify they can reproduce it, write a test, ship a fix, and identify the deployed revision. |
| Operations | Document the security-update support period and customer contact channel. Monitor outages, failed updates, and backup age. Schedule a restore drill for database records and uploaded assets. | Restore into an isolated environment and compare account, ownership, crop, and device records. |

The [NIST IoT cybersecurity capabilities catalog](https://pages.nist.gov/IoT-Device-Cybersecurity-Requirement-Catalogs/) covers device identification, software updates, device-state awareness, and manufacturer support. The [ESP32-S3 OTA guide](https://docs.espressif.com/projects/esp-idf/en/release-v5.5/esp32s3/api-reference/system/ota.html) documents app-slot updates and boot rollback.
