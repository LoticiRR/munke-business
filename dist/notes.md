2.10.0: Munke Business on Mac and Linux (Chromebooks too)

- **Mac** (Apple Silicon and Intel, macOS 11 or newer): download `MunkeBusiness-2.10.0-mac.zip`, drag Munke Business into Applications and open it. The first time, click "Open Anyway" in System Settings > Privacy & Security, and a Terminal window sets up Python and FFmpeg. Renders use the Mac's built-in video encoder (VideoToolbox), so they're fast.
- **Chromebook, Debian, Ubuntu, Mint**: download `MunkeBusiness-2.10.0-linux.deb` and double-click it. On a Chromebook, turn on Linux first (Settings > About ChromeOS > Developers) and move the file into "Linux files". The app opens in Chrome.
- **Any other Linux**: download `MunkeBusiness-2.10.0-linux.tar.gz`, unpack it and run `bash install.sh`.
- On every computer, renders use the graphics card when it can (NVIDIA, or Apple's encoder on a Mac) and the processor otherwise, so nothing needs a particular card.
- Mac and Linux copies update themselves from inside the app, like Windows does.
- Fixed: when a newer version starts while an older one is still open, the older one now closes fully and hands over right away.
- Includes 2.9.1 (your pick stays picked when the playhead moves).
- Windows works exactly as before.
