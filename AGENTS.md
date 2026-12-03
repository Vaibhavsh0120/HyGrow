# HyGrow workspace guide

- This workspace contains separate Git repositories. Use the owning checkout for status, diffs, and tests, and preserve changes in the other checkouts. The root repository records the pinned submodule commits.
- `HyGrow_Software/` owns the app, API, account flows, and server-side device and crop records. Read its `AGENTS.md` before modifying those areas.
- `HyGrow_IoT/` owns the ESP32 firmware and onboard Web Doctor. Follow its `AGENTS.md` and bump the IoT version before pushing firmware or Web Doctor changes. Pairing and real sensor behavior require separate device verification.
- `HyGrow_AI/` owns model and inference code. `HyGrow_Docs/` holds project materials. Verify behavior in the owning source before updating documentation.
- When a change crosses app, API, and firmware boundaries, trace the request or data from the producer to the consumer and check version compatibility. Keep hardware, local build, and deployed verification distinct.
- Treat screenshots and attached materials as evidence. Follow the user's written request and use screenshot markings to locate the requested change.
- Use black, neutral grey, or charcoal for dark-mode backgrounds, cards, panels, and controls. Green may appear in foreground icons and data marks.
