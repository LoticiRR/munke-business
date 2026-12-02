2.18.24: Meltdown and Frenzy glitches all show up

- Fixed: in the live preview, Fast forward, Slow motion, Reverse and the sound glitches (chipmunk voice, demon voice, bitcrush, wobble, echo, haunted whisper, underwater drone) didn't play. They were only named in a tag in the corner, so a Meltdown or Frenzy edit looked like a lot of its glitches were missing. Now the app makes a small copy of each of those shots with its glitch (the same way the final video does it), and the preview plays it in step with the edit, picture and sound. The first time a shot comes up it can take a moment; the next few shots are made ahead while you watch.
- Fixed: Zoom pump never showed in the final video (only in the preview). It now pumps in and out in the render too.
- Fixed: Slow motion shots in the final video had only half their frames and ran a bit longer than their sound. They're smooth and the right length now, so the sound stays in sync after them.
- Picture glitches, zoom, framing and captions are still drawn on top in the preview, as before.

2.18.23: Show in folder comes to the front

- Fixed: "Show in folder" (after Move / share, Post it, and sending feedback) opened File Explorer behind the Munke Business window, so it looked like nothing happened. The Explorer window now comes up in front with the file selected.
- The Move / share window also shows where the .munke file was saved, so you can copy the path.

2.18.21: updates no longer fail with "Access is denied"

- Fixed: Setup could stop with "Could not install packages due to an OSError: [WinError 5] Access is denied" and then "ONNX Runtime - cannot import name 'set_default_logger_callback'". After you close its window, Munke Business keeps running in the background for a minute or more, and it still had the face tracking files open while Setup tried to replace them.
- Setup now closes Munke Business itself before it changes anything, including that background part. It reopens at the end as usual.
- The face tracking package is removed completely and put back clean, so a half-replaced copy can't be left behind. If something else still has the files open, Setup tells you to restart the PC and run it again.
- Updates are faster: when the list of packages hasn't changed and they all work, Setup skips downloading them again. Repair Munke Business in the Start menu still does the full check and fix.

2.18.20: everything from the full test pass

Timeline and keys
- On a laptop screen the timeline now gets more room, so V1 and the sound tracks show without scrolling. Tracks are a little slimmer there, the colour legend is hidden, and an empty spare video track is just a thin line (it grows when you drag something onto it).
- J, K and L work like Resolve: L plays (press again for 2x, 4x...), J plays backwards (again for faster), K stops. Hold K and tap J or L to move one frame. Ctrl+B splits, like S.
- Camera shake moved from K to Shift+K. If you saved your own shortcuts, they're moved over for you.
- Esc no longer blanks the viewer. It closes the Other moments list, or deselects.
- Split (S) with nothing picked no longer cuts your music. The song still slides with the footage; pick the music bar if you do want to split it.
- Track names have a dark backing so they read over clips, and an effect that runs over several shots shows as one bar with one name.

Viewer
- The Play / Shot / Pads / Fun / Scopes buttons under the picture are always visible now. The picture shrinks a bit to fit them, also when a message or the multicam strip appears.
- The readout under the picture names the camera you're seeing (for example "Cam 2 · camB.mp4") and that clip's own time.

Adding things faster
- Show kit: double-click a tile, or press its +, to add it at the playhead straight away. A single click still opens its settings, and now scrolls them into view.
- Media: double-click a sound to put it on the first free sound track at the playhead (pictures and clips go on top of the video). Dropping a sound anywhere on the timeline works too; it finds a free sound track.
- New Transitions shelf at the top of the Effects tab: every transition plays when you point at it. Drag one onto a cut on the timeline (a yellow line shows which cut), or click it to put it on the cut nearest the playhead. Set the length under the tiles.

Rendering and posting
- A new render no longer wipes out the last one. The previous video is kept as <name>_v1.mp4 (then _v2, ...), in the same folder.
- YouTube pack without a transcript: no more made-up titles like "Is This Place Really Haunted?". You get titles that work as they are, plus a few with a [blank] to fill in.

Smaller fixes
- The message line at the top has a ✕, and clears itself once you carry on editing.
- "Swap for another moment" says why it couldn't swap right under the button.
- The section buttons in the Shot tab no longer float over what you're reading.
- Also in this version (from 2.18.18): the timeline keeps its scroll position after sound edits, the file picker says what it's picking and remembers your folder, Esc closes the picker and the Live pads, Caption words says when the speech model couldn't download, and "Pick up where you left off" opens your last project in one click.

2.18.19: move or share a project

- New 📦 Move / share button, on each project on the Projects tab and at the top of the editor. It packs the edit and everything it uses (videos, sounds, music, pictures, effects, captions and the style) into one .munke file.
- Pick "Edit and its videos" to take it to any PC, or "Edit only" (a small file) when the other PC already has the same videos; they're found there by name and size.
- Save it straight into your Google Drive, OneDrive or Dropbox folder, or onto a USB drive, with Change…. YouTube only keeps the finished video, so this is the way to keep editing somewhere else.
- On the other PC, or for a friend with Munke Business: Projects > Open a moved project…, or just drag the .munke file onto the app. Its files go in Documents\StyleCut\moved, and it opens right where you left off. Files that PC already has are used in place, not copied twice.
- Captions and the footage scans come along, so nothing has to be listened to again.
- Opening a project that PC already has asks whether to replace that copy or keep both, so you can move an edit back and forth.
- Rendered videos and proxies stay behind; they're made again when needed.

2.18.17: Show kit graphics stay up as long as their bar

- Fixed: a Show kit graphic (like News broadcast) that was made longer on the timeline than it was first made started flickering on and off in the live preview after a few seconds, and in the final video it just vanished at that point. The graphic was still the short one it was made as, and the preview kept restarting it from the top.
- Now when you drag the end of a Show kit bar, or type a new Length, the graphic is drawn again at the new length, so it stays up (and fades out) right where its bar ends. You'll see "Drawing the … again" while it works, usually a few seconds.
- Quick draft and the final render check this too, so a graphic is never cut short in the video.
- How to change how long a Show kit graphic stays: drag the end of its bar on the timeline, or pick it, change Length in the Show kit panel and press "Update the selected one". The Length box under the preview works too.
- Any video clip on V2 and up now simply ends at its last frame in the preview instead of flickering, the same as in the render.

2.18.16: box-select anything on the timeline

- Fixed: dragging a box on the timeline left the yellow box drawn there and picked nothing. The box now goes away when you let go, and everything it touches is picked.
- The box picks anything on any track: shots on V1, clips on V2 and up, Effects lane bars, adjustment layers, transitions, sound effects, sound clips on A2 and up, and music.
- While you drag, everything the box touches gets a dashed yellow outline, so you can see what you're about to pick.
- Start the box on any empty spot of the timeline, including the gaps between tracks. Hold Shift or Ctrl while you drag to add to what's already picked.
- Press Esc during the drag to drop the box without changing what's picked. Drag past the edge of the timeline and it scrolls along.
- Then drag, nudge, copy, cut, paste or delete everything picked together, as before.

2.18.15: edit sound like video

- Sound clips on A2 and up, sound effects on the FX lane and music bars now edit the same way as shots on V1.
- Split: put the playhead over a sound and press S (or the ✂ button). With nothing picked, S cuts V1 and every linked track under the playhead, now including music and sound effects. With a sound picked, only that sound is cut. Both halves keep playing the right part of the sound, with no fade or dip at the cut.
- Trim: grab the start or end of any sound and drag. Dragging the start trims into the sound (the part you cut off is gone) instead of sliding the whole sound along. Sound effects and music can now be trimmed at the start too.
- Ctrl-drag an edge to ripple: everything after it on the same track moves up or back with it. Alt-drag an edge where two sounds touch to roll the cut between them.
- Alt-drag the middle of a sound to slip it: it stays in place and plays an earlier or later part of the sound.
- Edges and moves snap to the yellow playhead, to cuts and to the edges of other clips (🧲 on). Hold Shift while dragging for no snap.
- The shot keys work on a picked sound too: I and O start or end it at the playhead, [ ] and , . move its start or end by 1 second (Shift for one frame), and Alt+← / Alt+→ swap it with the sound before or after it on its track. New Shift+Delete deletes the picked sounds and closes the gap on their track.
- Music: you can Ctrl-click, Shift-click or box-select several music bars and drag, nudge, change the volume of, copy, cut, paste or delete them together. Music bars show their waveform and have fade dots on their corners like sound clips. The music panel has "Starts this far into the song", Fade in and Fade out.
- Music now plays in the live preview. Before, you only heard it in Quick draft and the final video.
- All of it is heard the same way in the live preview, Quick draft, the final video and the Resolve export.
- Includes 2.18.14 (transitions in the preview), 2.18.13, 2.18.12 and 2.18.11.

2.18.14: transitions play in the preview

- Fixed: a built-in transition (Dissolve, Dip to black, wipes, Circle open, Star wipe and the rest) showed as a plain cut when you played the edit, so it looked like it wasn't working. Only Quick draft and the final video had it. The live preview now plays it too, the same way the render does: centred on the cut, with the first shot running on under the second one.
- It also shows when you pause or scrub through the cut, so you can see exactly where it starts and ends.
- On the timeline the ◆ marker now stretches across the whole transition, so you can see how long it is. Drag Length in the shot panel and the marker and preview change with it.
- To delete a transition: click its marker and press Delete (from 2.18.12), or double-click it and press the new ✕ Remove next to Built-in in the shot panel. The shot stays.
- Includes 2.18.13 (drag the eyes right on the picture) and 2.18.12 (delete anything on the timeline).

2.18.13: drag the eyes right on the picture

- Pause on a frame of an eyes effect and drag an eye on the picture. You don't have to open Change it or the Fine-tune panel first: click the effect on the timeline (or just grab an eye) and the L, R and ✥ rings show on the face.
- L and R move each eye, ✥ moves both. Let go and the effect is re-drawn there (the Effects tab opens so you can watch it update), and the frames before and after glide to it.
- Works the same for other effects that follow something (glow, veins, symbols): drag the ✥ ring.
- The effect's box in the Shot tab now says you can drag it on the picture.
- Includes 2.18.11 (sound effect fades).

2.18.12: delete anything on the timeline

- Click anything on the timeline and press Delete or Backspace to remove it. That now includes transitions (the small marker at a cut), meme and B-roll inserts, adjustment layers on the Layers lane, and music sections, on top of titles, overlays, effects, sound effects and sound clips.
- To delete a transition: click its marker at the cut and press Delete. The cut goes back to a plain cut. Double-click the marker if you want to change the transition instead.
- Shift-click or Ctrl-click to pick several things, even of different kinds (two transitions, a music section and a sound effect), and delete them all at once. Ctrl+Z brings them back.
- On a shot, Delete still removes it and closes the gap, Backspace still leaves a black gap, and Shift+Backspace still deletes just its sound.
- Includes 2.18.11 (fade sound effects in and out).

2.18.11: fade sound effects in and out

- Sound effects you place (Braam, Boom, Riser, your Library sounds and the rest) now have Fade in and Fade out, right under Volume when you pick one in Sound > Sound effects. There are quick buttons too: Fade out ½ s, 1 s, or over the whole sound.
- On the timeline, every sound effect and every sound clip on A2 and up shows two small yellow dots at its top corners. Drag the left dot right to fade in, the right dot left to fade out. The fade shows as a slope across the clip so you can see where it starts.
- Drag the right edge of a sound effect inward to make it shorter (a Braam that stops after 1 second instead of 2.6). "Full length" in the panel brings the whole sound back.
- Fades and shorter lengths are heard in the live preview, in Quick draft and in the final video. The Resolve export uses the shorter length too.
- Copy and paste keeps a sound's fades.
- Includes 2.18.10 (delete just the sound of a shot).

2.18.10: delete just the sound of a shot

- New 🔇 Delete just the sound. Click a shot (or Shift/Ctrl-click several), then press Shift+Backspace or the button in the 🔊 Clip volume bar. The picture stays and the shot's own sound is gone, like unlinking and deleting the audio in Resolve.
- It takes out the camera's sound too when you use Multicam, and an L or J cut won't carry that shot's sound into the next one. Your sound clips, music and sound effects aren't touched.
- The shot shows 🔇 on the timeline, its waveform goes flat, and the live preview, Quick draft, the render and the Resolve export are all silent for it.
- Press it again (↩ Bring sound back) or Ctrl+Z to put the sound back. You can change the key in Keyboard shortcuts.
- Includes 2.18.8.

2.18.8: multicam sound follows the camera

- New "Sound" switch in the Cams tab: "One mic" or "Follows the camera". With "Follows the camera", each shot uses the mic of the camera you see: switch to Cam 2 and you hear Cam 2's mic, back to Main and you hear the main clip's mic.
- Where the camera changes in the middle of one take, the two mics crossfade over a fraction of a second so the switch doesn't pop or dip. Cuts between different moments keep their normal short fades.
- It works in the live preview while you switch angles, in the render and in the Resolve export.
- A camera without sound uses the main clip's mic on its shots. Only one mic plays at a time, so there's no echo.
- "One mic" works like before: pick one camera's mic (or the main clip's) for the whole clip. The switch can also get a keyboard shortcut in Keyboard shortcuts (press ?).
- Includes 2.18.7 (copy, cut and paste on the timeline).

2.18.7: copy, cut and paste anything on the timeline

- Ctrl+C copies whatever you picked on the timeline: shots on V1, titles, memes, B-roll and pictures on the video tracks, drawn effects, sound clips, sound effects, music and Effects lane bars. One thing or a whole selection (Ctrl-click, Shift-click or drag a box).
- Ctrl+V pastes it at the yellow playhead. Things keep their spacing: the first one lands on the playhead and the rest sit the same distance after it as before. Video and sound clips stay on their track, or move to the nearest free one if something is already there.
- Pasted shots go into V1 at the playhead. The shot there is split and everything after it slides along, the same as dropping a clip in from the Media tab.
- Ctrl+X cuts (copies, then takes the originals out). Ctrl+D duplicates what's picked right after itself.
- What you paste is picked straight away, so you can drag it, nudge it or delete it. Every paste and cut is one Ctrl+Z.
- The copy stays until you copy something else, so you can paste it many times, and into another project.
- The multi-selection panel has Copy, Cut and Duplicate buttons. The keys are in Keyboard shortcuts (press ?) and can be changed.
- Fixed: a new shortcut no longer loses its key just because the Image editor uses the same key for something else.
- Includes 2.18.6 (pick several effects and delete them together).

2.18.6: pick several effects and delete them together

- Effects work like clips now. Click an effect to pick it, then Ctrl-click or Shift-click more to add them (click one again to take it back out). Press Delete or Backspace and they all go at once. Ctrl+Z puts them back.
- This works for the bars on the Effects lane (glitch, VHS, flash, spooky looks, reaction zooms and the rest) and for the drawn effects on the video tracks (eyes, veins, mist and so on), and you can mix them with sound clips, sound effects and video clips in one selection.
- Dragging a box across empty timeline space picks Effects lane bars too.
- The panel on the right says how many effects and clips are picked, with a Delete all button. The toolbar's 🗑 button deletes everything picked as well.
- Backspace with only effects picked just deletes them. With a shot picked as well, the shot still turns into black like before.
- Includes 2.18.5.

2.18.5: timeline fixes (Backspace gap, zoom slider, fixed buttons, follow the playhead)

- Fixed: Backspace never left a gap. Keyboard shortcuts saved before 2.15.5 still had Backspace on "Delete", so it ripple-deleted instead. Those saved shortcuts are now updated once: Backspace leaves black where the selected shot was (or adds 1 s of black at the playhead when nothing is selected), and Delete removes and closes up. You can still change either one in Keyboard shortcuts.
- Fixed: after clicking the timeline zoom slider, no keyboard shortcut worked until you clicked somewhere else. Sliders let go of the keyboard as soon as you let go of the mouse.
- The timeline's buttons, zoom and length bar stay put at the top of the timeline. Only the tracks scroll under them, and the time ruler stays visible too.
- While the video plays, the timeline scrolls along with the playhead, so it never runs off the edge, at any zoom.
- Includes 2.18.4 (change the sound of one clip without moving the others).

2.18.4: change the sound of one clip without moving the others

- Fixed: making one clip louder or quieter changed the level of the clips around it in the render, and most of the change itself disappeared. The final loudness step was riding the level over time, so it pulled a quieter clip back up and turned the next clips down after a louder one. Now the whole video gets one steady level for the loudness you picked, worked out as if no clip had been changed, plus a peak limiter so it never clips. A clip you set to -10 dB is 10 dB quieter and every other clip sounds exactly as before.
- New 🔊 Clip volume bar at the top of the Shot panel when you click a clip, with -3, +3, 0 and Mute. It changes only that clip. Shift- or Ctrl-click more clips and it changes all the selected ones together.
- The Mixer now says its faders change the whole video, and points to Clip volume for one clip.

2.18.3: the playhead snaps to clip edges

- Drag the yellow playhead (or click or drag along the time ruler) close to the start or end of a clip and it snaps right onto that edge. It works for your footage shots, video and title overlays, memes and B-roll, audio clips, music and sound effects. "Close" is a few pixels at the zoom you're using, so zoom in to land between edges.
- The playhead glows and the time tip names what it snapped to, like "start of audio clip".
- It uses the same 🧲 Snap button (Shift+N) as clips snapping to the playhead. Hold Alt while you drag to move the playhead freely for one drag. The arrow keys still step one frame at a time without snapping.

2.18.2: titles show up right away, and Meltdown glitches play in the preview

- Fixed: adding a title (or a picture or video overlay) showed nothing in the preview. It was placed right at the playhead, where its "Pop" entrance starts at 0% opacity, and the start could round to a frame after the playhead. Now it starts on the playhead, and while it's selected and the preview is paused you see it in full so you can edit it. When you play, it still pops in and fades out as before.
- Fixed: the Opacity and Grow / shrink sliders for an overlay showed the entrance animation (like 1% and 0.33x) instead of what you set. They now show your own values.
- Fixed: the Chaos weird moves (Meltdown, Frenzy, Rush and Terror) only appeared in the final render, so the timeline showed their icons but the live preview played the clip clean. The preview now shows the picture moves: RGB split, strobe, acid colours, inverted, mirror, flip-flop, pixelated, ghost trail, datamosh, earthquake, zoom pump, TV static, flickering light, night vision, ghost flash and stutter. Moves that change the timing or the voice (fast forward, slow motion, reverse, chipmunk, demon voice, bitcrush and the rest) are named in a tag in the corner of the preview; you hear and see them in Quick draft and the render.

2.18.1: easier to find remote access

- The 📱 Phone window now shows "Use it away from home" with a Set up remote access button right away. Before, it only appeared after you switched on "Let my phone connect". Pressing it switches the phone connection on for you and opens the step-by-step Tailscale setup.

2.18.0: Munke on your phone

- New 📱 Phone button at the top. Switch on "Let my phone connect", scan the QR code with your phone's camera, and Munke opens on your phone. Add it to your home screen and it works like an app. There's nothing to download from an app store.
- On the phone you can:
  - See your projects and watch a quick preview of the whole edit, made by your PC.
  - Tap a shot to play it with its effects, trim its start and end, change its speed, move it, delete it, make it a must-keep, or swap it for another moment. Undo works too.
  - Add spooky looks and effects (night vision, thermal, found footage, VHS, possession glitch, blood red, lights out, demon voice...), weird moves and voice effects to any shot.
  - Turn captions on or off and fix caption words.
  - Make a Short (15 to 90 seconds) from the same videos.
  - Start the final render and watch its progress, then upload to YouTube, make the TikTok version and share it, or download the video.
- Your PC does all the work and your footage stays on it. The PC editor picks up changes made on the phone.
- Security: phone access is off until you switch it on. Each phone pairs once with a code that works one time for 5 minutes, and gets its own key. Paired phones are listed on the PC, and you can remove any of them. Only devices on your home network or your Tailscale can connect, and the phone can't browse your files or change settings.
- New "Set up remote access" walks you through Tailscale (free), so the phone works on mobile data or any Wi-Fi. It checks each step for you and gives your PC a private secure link. On that link the phone app sends you a notification when a render, upload or Short is done, even when the app is closed. On home Wi-Fi you'll see an alert while Munke is open on the phone.
- Munke can keep the PC awake while your phone is using it or something is rendering (on by default, in the Phone window).
- The first time you switch it on, Windows may ask whether Python can use private networks. Press Allow.

2.17.2: Setup repairs half-finished installs

- Fixed: on some computers Munke Business opened but "Make a plan" failed with "No module named 'numpy'". An earlier Setup had used a Python that was too new (3.14 or 3.15), the app's packages couldn't install for it, and Setup still said it was finished. Setup now spots that, rebuilds the app's private Python with Python 3.12, and checks every package really loads before it says it's done. If a download fails, it tries again once.
- New Repair: if a part is missing, a bar at the top of the app says so with a Repair button that closes the app and puts the missing parts back. "Repair Munke Business" is also in the Start menu.

2.17.1: uses your graphics card on any computer

- Munke Business now checks each computer's graphics card and uses it where that's faster. If the card can't do a job, the job runs on the processor, so it still works on every computer.
- 10-bit (HEVC) export now uses AMD and Intel graphics as well as NVIDIA and Mac. Older cards that can't do 10-bit export in 8-bit on the card.
- Face tracking (eyes, veins, possessed eyes) can run on any recent graphics card: NVIDIA, AMD or Intel on Windows, or Apple's chip on a Mac. It times the card against the processor and uses whichever is faster.
- About now has a "This computer" box. It shows the graphics card and what export, face tracking and captions are using. "Re-check hardware" tests again after a new card or driver.
- Feedback reports now include the graphics card and what each job used.

2.17.0: studio pack (sound, speed, layers, masks, titles)

- AI voice isolation: one switch per clip (or "Isolate voices in every clip") takes out hiss, hum, wind, fans, AC and room noise and keeps the voice. It runs on your computer with a small built-in AI model. It's free, with no account and no upload. Press "With these settings" to hear 10 seconds before you render.
- EQ for every clip (bass, middle, treble) with presets like Warm voice, Clear voice and Less boom. Ten new voice effects: robot, whisper, monster, chipmunk, megaphone, walkie-talkie, underwater, ghost, alien and stadium.
- Speed ramps: draw how the speed changes inside a shot, or pick Slow-mo hit, Bullet time, Speed up, Slow down, Zip in or Zip out. The live preview plays the changing speed.
- Masks: draw a box, an oval or any shape on the preview. Then blur, pixelate, darken, brighten, black and white, blood red or glow inside it, or outside it for a spotlight or color pop. Press "Follow it" and the shape follows what it covers through the shot.
- New Layers track under your footage:
  - "+ Adjust" adds an adjustment layer, a look over everything under it. It has presets (Horror, Dream, Old film, Flashback...) and sliders for brightness, contrast, color, warmth, blur, dark corners, film grain and more. Drag it and stretch it like any clip.
  - "Nest" turns the selected shots into one nested clip. Drag it to move them together, give it its own effects, and change the speed of all of it at once.
- Curve editor: the new "Curves" button in every Keyframes section shows zoom, pan, size, position and opacity as curves. Drag the keys, and pick Ease in, Ease out, Ease in-out, Smooth, Overshoot or Hold for each one.
- 14 animated title templates at the top of the Show kit tab: Slam, Bounce words, Glitch in, Typewriter, Blood drip, Creepy shake, Neon sign, Rainbow wave, Movie title, Split reveal, Episode title, Stamp, Countdown and Name tag.
- Includes the 2.16.2 Setup fix.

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
