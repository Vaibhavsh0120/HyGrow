# Contributing to HyGrow

Read the [code of conduct](CODE_OF_CONDUCT.md) and [reuse terms](LICENSE). For changes that require copying or modifying project material, obtain written permission first. You can report a problem or suggest an improvement through GitHub Issues. Report suspected vulnerabilities [privately](SECURITY.md).

Use this repository for setup guides, shared project material, and the revisions that connect the components. For a change within one component, start in its own repository.

| Component | What belongs there |
| --- | --- |
| [Software](https://github.com/Keys-3/HyGrow_Software) | Apps, web shop, API, accounts and stored records |
| [IoT](https://github.com/Vaibhavsh0120/HyGrow_IoT) | ESP32-S3 firmware, sensors and Web Doctor |
| [AI](https://github.com/sam120904/HyGrow_AI) | Leaf classifier, training and inference |

## Check the change

1. Read the [workspace guide](AGENTS.md) and [maintenance guide](MAINTENANCE.md). Run `git submodule status --recursive` to see the component revisions.
2. For documentation, check links, image paths and commands from the directory named in the guide.
3. For a cross-component change, verify each side with compatible revisions. Publish the child commits before updating the parent pins.
4. Run `git diff --check` and inspect `git diff --submodule=short`. Include only the pins that belong to your change.

## Submit for review

Keep each change focused. Explain the user impact, how to verify it and any checks still pending. Credit sources and confirm that you have permission to contribute the files. Remove account details, private repository links, local paths containing names, and device identifiers before sharing evidence.
