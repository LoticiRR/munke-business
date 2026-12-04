## Munke Business 2.19.13

- Exported sound no longer ends up seconds behind the picture. On newer ffmpeg (9.1) the black gap card made ffmpeg rebuild the video partway through and drop about 2 seconds of picture, which also pushed the news broadcast into the next scene. Every shot now carries the same color tags and the export never rebuilds mid-video. Tested on a Windows PC with ffmpeg 9.1: sound and picture line up within one frame.
- Placed sounds (like the news intro sound) export at the same level you hear in the preview. The preview now also follows the Sound effects fader in the mixer, so if a sound is too quiet, raise that fader.
- Shots kept from older versions are made again once so the fix applies.
