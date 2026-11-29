# Munke Business

*munke see, munke cut*

Desktop auto-editor for Windows, Mac and Linux (Chromebooks included). New versions are published on the [Releases](../../releases) page; the app checks here once a day and offers the update.

| Computer | Download from the newest release | How to install |
|---|---|---|
| Windows 10/11 | `MunkeBusiness-Setup-<version>-installer.zip` | Unzip it and run the setup. |
| Mac (Apple Silicon or Intel, macOS 11+) | `MunkeBusiness-<version>-mac.zip` | Drag Munke Business into Applications and open it. The first time, click "Open Anyway" in System Settings > Privacy & Security; a Terminal window then sets up Python and FFmpeg. |
| Chromebook, Debian, Ubuntu, Mint | `MunkeBusiness-<version>-linux.deb` | Chromebook: turn on Linux in Settings > About ChromeOS > Developers, move the file into "Linux files" and double-click it. Others: double-click it, or `sudo apt install ./MunkeBusiness-<version>-linux.deb`. |
| Any other Linux | `MunkeBusiness-<version>-linux.tar.gz` | Unpack it and run `bash install.sh`. |

Everything runs and stays on your own computer. Renders use the graphics card's video encoder when there is one (NVIDIA on Windows/Linux, Apple's VideoToolbox on a Mac) and the processor otherwise.
