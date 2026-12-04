## Munke Business 2.19.14

- **Graphics on top of the video move smoothly in exports.** Every third frame of an overlay was shown twice and the next one skipped, so things like the News broadcast ticker stuttered (stop, jump, stop). The export now times every frame exactly, and the ticker moves the same distance every frame.
- **Show kit graphics are sharp in 1080p exports.** Full-screen graphics were drawn at 1280x720, heavily compressed, and then stretched up, which made text look blocky. They're now drawn at full 1080p with much better quality. Graphics already in your edits are redrawn once on your next export.
- **The ticker moves at your edit's frame rate.** If your style's Frame rate is 30 or 60, the ticker is drawn at that rate too, so it glides even more smoothly.
