2.16.2: Setup fix for new computers

- Fixed: on a computer without Python, Setup stopped with "...\Python%V\python.exe"" was unexpected at this time" and never installed anything. Setup now finds Python properly and installs Python 3.12 itself when it's missing (with winget, or straight from python.org if winget isn't there).
- Setup skips the Microsoft Store "python" shortcut, works with user names and folders that have spaces or brackets, and now finds NVIDIA graphics cards when run from Setup.

2.16.1: everything on the tracks drags

- New Effects lane under your footage: every pad effect, spooky look, reaction zoom, scare effect, glitch and VHS stretch shows as a bar. Drag it to move it, drag an edge to make it longer or shorter, click it to jump there, double-click to remove it.
- Music bars and memes / B-roll on the transitions lane now drag too: move them, or stretch either edge.
- On every track the pointer turns into ↔ on an edge you can stretch and a hand in the middle, small grips mark each end, a tip shows the new time, edges snap to the yellow playhead, and the viewer shows the frame under the edge you're dragging.

- Drag the left or right edge of an effect on the timeline to make it start earlier or later, or run longer or shorter. The pointer turns into ↔ on the edge of any clip on a video track, a small grip shows on each end of an effect, a tip shows the new start or end, the edge snaps to the yellow playhead, and the viewer shows the frame at the edge while you drag. The effect re-draws (and re-tracks) for its new length when you let go.
- Face-found effects can now run past the end of their shot: drag past the cut (or step past it in Fine-tune) and the next shots get the same effect, each one its own effect you can fine-tune.
- Fixed: the Start and End ◀ ▶ arrows in Fine-tune didn't change the time when the effect already filled its shot, and clicking them quickly only moved one frame. Now every click moves a frame, the time updates right away, and the viewer jumps to that frame. Start here and End here use the yellow playhead.
- New effects start at the yellow playhead (For sets how long). Pick "The whole shot" to fill the shot like before.
- Fixed: re-drawing an effect while the viewer was on another shot could put it on the wrong shot.
