# LocalSub release workflow

- Read README.md and INSTALL.md. For end-user downloads, use the exact Windows x64 Portable asset from a pinned release tag, not GitHub's source ZIP.
- Fetch the SHA256SUMS.txt asset alongside the ZIP and compare the ZIP's SHA-256 before extraction. Download and installation are separate; seek the user's permission before launching an app, downloading multi-GB models, or installing a browser extension when it was not requested.
- Extract to a user-owned location. Do not bypass SmartScreen, alter managed-browser policy, install an extension silently, or open a local service to the network.
- Do not publish credentials, personal paths, caption logs, private Remote addresses, installed models, local settings, or environment files.
- For source changes, smoke-test startup, a neutral Japanese/English sample, SRT export, and the checksum against the built artifact. Do not infer hardware requirements from model download sizes.

