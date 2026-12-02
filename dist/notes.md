2.18.32: Setup tries harder when ONNX Runtime files are in use

- Fixed: if Munke Business (or a virus scan) was still holding the face-tracking files when Setup updated them, Setup gave up right away with "Access is denied". Now it closes Munke Business again, waits a few seconds and tries up to 3 times before asking for a restart.
- Setup now treats any leftover piece of the old ONNX Runtime folder as "still in use", so a half-removed folder can't cause "cannot import name ... from 'onnxruntime'" any more.
- Still in place from 2.18.21: Setup closes Munke Business first (even when it's hidden in the background) and reinstalls ONNX Runtime into an empty folder.
