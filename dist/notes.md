## Munke Business 2.19.12

**Exports keep the sound in sync with the picture.** On long edits with many shots the sound could slowly slide ahead of the picture by up to about a tenth of a second, then jump back and slide again. Each shot's sound and picture are now joined by their exact frame and sample counts, so the sound stays in sync for the whole video. A shot's picture also now starts from the exact cut point, so footage at a different frame rate from the edit (30 fps phone video on a 24 fps film) no longer runs slightly ahead of its sound.

**"Match the color grade" is off by default.** This style setting pushed footage toward the style's look in the export only, which made dark phone footage come out far too saturated and bright. It's now off for new styles and switched off once in existing styles. If you turn it back on in the style settings, it stays on. It's also much gentler now, and the live preview shows it, so the export matches what you see while editing.
