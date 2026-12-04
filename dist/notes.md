## Munke Business 2.19.11

**Export works again when a shot is moved, sized or turned.** Shots on V1 (or videos on V2 and up) whose size changes over time with keyframes or a Pop animation, and are also turned or faded, stopped the export with "Frame size or format changed without filter graph reinitialization" on newer ffmpeg (7.1 and later, including 9.1). The picture is now placed on a fixed-size canvas before it is turned, so the export runs through and looks the same as before.

Also includes 2.19.10: the live preview no longer stops partway and jumps back to the start.

