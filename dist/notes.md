2.0.1: fixes

- Live preview no longer stalls or skips at cuts: the next shot is loaded in the background and swapped in, instead of seeking the footage at every cut. Shots that carry straight on don't seek at all.
- Heavy footage (long, over 1080p, or MKV/MOV) gets small preview copies made in the background the first time you play it, so the preview stays smooth. Renders still use your originals.
- Quick draft now shows its progress and a Cancel button right in the viewer, and the button says "Making draft…" while it works.
- Fixed "Couldn't reach Munke Business" when pressing Check now in Updates, and when saving some settings (like vertical framing defaults and keyboard shortcuts).
- Any unexpected error now shows a readable message (and is written to Documents\StyleCut\errors.log) instead of looking like the app went away.
