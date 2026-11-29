2.11.1: Faster first-time setup, face finder fixed

- Fixed: first-time setup on an Intel Mac could sit for 10+ minutes at "Adding caption translation and AI voiceover tools...". It now only uses ready-made packages, and it moves on after 10 minutes at most (those tools are extras, the app works without them).
- Fixed: a new install could end up with OpenCV 5, which drops the face finder used by vertical framing and the Effects tab's black eyes. Every install now stays on OpenCV 4, and updating repairs installs that already got version 5.
- Includes 2.11.0 (Effects) and 2.10.0 (Mac and Linux versions).
