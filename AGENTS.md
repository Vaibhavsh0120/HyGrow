# HyGrow workspace guide

- HyGrow is a final-year college project built for real growers and customers. Design account, device, and crop flows so a first-time user can complete them through the normal app or website.
- Resolve user, device, network, and crop settings from the authorized account and normal setup flows. Keep example IDs, IPs, credentials, and personalized values in fixtures or local configuration. Use environment settings for shared deployment configuration.

- This workspace contains separate Git repositories. Use the owning checkout for status, diffs, and tests, and preserve changes in the other checkouts. The root repository records the pinned submodule commits.
- `HyGrow_Software/` owns the app, API, account flows, and server-side device and crop records. Read its `AGENTS.md` before modifying those areas.
- `HyGrow_IoT/` owns the ESP32 firmware and onboard Web Doctor. Follow its `AGENTS.md` and bump the IoT version before pushing firmware or Web Doctor changes. Pairing and real sensor behavior require separate device verification.
- `HyGrow_AI/` owns model and inference code. `HyGrow_Docs/` holds project materials. Verify behavior in the owning source before updating documentation.
- Start with the Documentation section of the owning repository's root `README.md`. Update that index when adding or moving a guide. Label earlier audits and experiments with the version or date they cover.
- When a change crosses app, API, and firmware boundaries, trace the request or data from the producer to the consumer and check version compatibility. Keep hardware, local build, and deployed verification distinct.
- Treat screenshots and attached materials as evidence. Follow the user's written request and use screenshot markings to locate the requested change.
- For every UI change, capture the updated screens and important interaction states from the working build. Provide a local HTML gallery grouped by screen, with desktop and phone views in light and dark themes where supported. Open each screenshot at full size on click. Put changed screens first, label any older reference shots, and link the gallery in the final reply. Use fixtures or redacted data and keep the gallery outside Git.
- Use black, neutral grey, or charcoal for dark-mode backgrounds, cards, panels, and controls. Green may appear in foreground icons and data marks.

## Maintaining and releasing HyGrow

- Work and push on `main` in the existing primary checkout of each owning repository and in the HyGrow parent. Do not create separate branches or worktrees.
- Start with the [maintenance and release guide](MAINTENANCE.md). Follow a feature through its owning checkout, normal UI or API entry point, stored data, and deploy target. Use fixtures for routine account and firmware tests.
- Before pushing, review the complete diff, run the owning checkout's checks, and update the root's submodule pins after the matching commits reach their remotes. Record the deployed revision and report hardware verification separately.
- Use an enrolled development board for firmware trials. The OTA command requires an authorized owner session, one board ID, and an explicit release version. Keep account credentials, provisioning keys, Wi-Fi secrets, and unredacted customer data out of commits, logs, and support bundles.
