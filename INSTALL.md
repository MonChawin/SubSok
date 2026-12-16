# Install SubSok

## Windows x64 portable beta
Use a tagged release and the asset named SubSok-Windows-x64-Portable.zip. Extract it to a user-owned folder, then run Start SubSok.cmd. Do not run it inside the ZIP. No administrator access is expected for the desktop app. First run requires internet to download the selected Whisper and Gemma files and the model runtime; offline translation is available after the downloads. Plan for roughly 4 GB for the Lite setup and leave extra space for extraction and download verification.

For tab mode, the Chromium extension is a separate install. In this private beta, use the program's instructions to Load unpacked and choose the included extension folder. Do not disable security controls or modify managed browser policies. The browser-free Windows audio and SRT modes do not require that extension.

### Download only using GitHub CLI
Substitute the exact published tag (or use an authenticated account with access for the private draft):
    gh release download TAG --repo MonChawin/SubSok --pattern SubSok-Windows-x64-Portable.zip --pattern SHA256SUMS.txt

Compare Get-FileHash -Algorithm SHA256 .\SubSok-Windows-x64-Portable.zip with SHA256SUMS.txt before extracting. Obtain the installer from that same repository. A checksum checks integrity and does not replace publisher identity or code signing.

### Clean removal
Close SubSok, then remove the extracted app folder. To reclaim model storage without removing settings, use the separate **Remove** buttons in the app first. Model cache and settings are intentionally outside the portable folder so updates can reuse them.


### VPN and local capture

Once models are downloaded, this portable beta does inference on this PC. Windows audio capture does not depend on the browser extension, and tab capture only contacts 127.0.0.1 on this PC. If a browser VPN extension interferes with the local connection, try **Windows audio** and select your browser as the audio source. The beta does not include remote/Tailscale support.
