## Munke Business 2.19.16

Found with a full export test sweep (12 test edits covering mixed frame rates, phone footage, black gap cards, V1 position and size, overlays with sound, flashbacks, the Previously on recap, the news intro, transitions, multicam, effects, the mixer and vertical Shorts), rendered on ffmpeg 6 and ffmpeg 9.

- Sound no longer creeps ahead of the picture after black gap cards on newer ffmpeg (9.x). Each black card lost a little sound, and in a 4-minute test edit the sound ended up 0.3 s early. Now within a frame for the whole video.
- Slow motion keeps its sound with the picture. Half speed was about 20 ms early, quarter speed about 50 ms and 0.1x about 130 ms.
- Speed ramps keep their sound in sync to the end of the ramp (was up to 40 ms off).
- Motion blur no longer puts the picture a frame behind its sound.
- The Blood red pad and the VHS look export the way the preview shows them (they came out much darker), and the glitch preview now shows the same punchier contrast as the export.
- Shots kept from older versions are made again once so the fixes apply.
