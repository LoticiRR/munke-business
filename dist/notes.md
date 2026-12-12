## Munke Business 2.19.20

- **Mac setup no longer needs Homebrew, so it's quick on Intel Macs again.** Homebrew stopped making ready-made packages for Intel Macs, so its first-time setup there was compiling Python and FFmpeg for an hour or more. Setup now downloads a ready-made Python 3.12 and FFmpeg (each checked against its fingerprint) into Munke Business's own folder. No Mac password prompt, and Apple Silicon Macs get the same quicker setup.
- A Python 3.12 or FFmpeg that Homebrew already put on your Mac keeps being used, so existing Mac installs don't download anything new.
