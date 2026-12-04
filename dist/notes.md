## Munke Business 2.19.17

- **Remove background (AI): no green screen needed.** Select a video on V2 or above and switch on **Remove background (AI)** (under Green screen). The app finds the person in every frame and takes everything else out, so someone filmed anywhere can be put into your scene on V1. Then use Position and size to place them.
  - Made for people: whole body, hair and clothes. The edges are refined to follow the picture, and they stay steady from frame to frame.
  - **Edge** (grow or tighten) and **Soft edge** sliders change the cut-out live, in the preview and in the export, with no waiting.
  - It runs on your PC, on the graphics card when there is one. The first time, it downloads the person model (176 MB, one time). After that, a clip takes about as long as it plays on a mid-range graphics card (longer without one). You can keep editing while it works.
  - Switch it off to get the original back; switching it on again is instant.
  - If you make the clip longer than the part that was done, a **Do the new part** button appears.
- **V1 shots too:** Remove background on a V1 shot keeps the person and puts a **blurred**, **black** or **color** background behind them.
- Exports to Resolve (FCPXML) use the original clip.

### Also in this release: export fixes (from 2.19.16)

Found with a full export test sweep (12 test edits covering mixed frame rates, phone footage, black gap cards, V1 position and size, overlays with sound, flashbacks, the Previously on recap, the news intro, transitions, multicam, effects, the mixer and vertical Shorts), rendered on ffmpeg 6 and ffmpeg 9.

- Sound no longer creeps ahead of the picture after black gap cards on newer ffmpeg (9.x). Each black card lost a little sound, and in a 4-minute test edit the sound ended up 0.3 s early. Now within a frame for the whole video.
- Slow motion keeps its sound with the picture. Half speed was about 20 ms early, quarter speed about 50 ms and 0.1x about 130 ms.
- Speed ramps keep their sound in sync to the end of the ramp (was up to 40 ms off).
- Motion blur no longer puts the picture a frame behind its sound.
- The Blood red pad and the VHS look export the way the preview shows them (they came out much darker), and the glitch preview now shows the same punchier contrast as the export.
- Shots kept from older versions are made again once so the fixes apply.
