2.18.29: no more blank timeline when a part of the app doesn't load

- Fixed: opening a project could show an empty timeline and an empty Mixer even though the video played and you could hear it. One of the app's script files hadn't loaded when the window opened (the computer was busy), so the timeline couldn't draw.
- If a part of the app doesn't load the first time, Munke Business now loads it again on its own before you start. If it still can't, a red note tells you to close and reopen the app.
- The timeline now draws even if the waveform part is missing.
- The app's built-in server accepts many more connections at once, so this is much less likely to happen on busy PCs.
- After an update the app always uses the new version of every script, never an old copy.
