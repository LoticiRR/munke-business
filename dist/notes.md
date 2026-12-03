## Munke Business 2.19.6

- Fixed: the sound level meter beside the preview (the two thin left/right bars) could get stuck at an old size and stretch down over the timeline after the viewer got smaller while the video was paused. It now always sits beside the picture and never reaches past the viewer.
- Steadier preview resizing: the viewer, side tabs and timeline toolbar resize once per frame instead of fighting each other (stops the "ResizeObserver loop" flood in the error log).
