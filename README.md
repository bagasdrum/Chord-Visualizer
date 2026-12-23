# Drum Cover Visualizer Lite

A lightweight browser-based MIDI drum visualizer. Current prototype uses an SVG stickman drummer and primitive drum kit so the MIDI engine can be tested before custom art is added.

## Run
Open `index.html` in a modern browser. No installation or build step is required. For GitHub Pages, enable **Settings → Pages → Deploy from a branch → main / root**.

## Current prototype
- Import a Standard MIDI file.
- Reads MIDI percussion channel (channel 10 / zero-based channel 9), tempo changes, note velocities and note timing.
- Basic GM drum mapping, with visual drum hit flash, small vibration and cymbal movement.
- Demo hits and keyboard test: A kick, S snare, D closed hi-hat, F open hi-hat, G high tom, H low tom, J floor tom, K crash, L china.
- Lightweight SVG/CSS animation; no 3D engine or external dependencies.

## Next
Improve drum-map editor, playback clock/seek accuracy, MP3 synchronization, limb targeting and foot/pedal animation. This is an early functional prototype; test with different MIDI exports because drum maps and percussion channel conventions vary.


## Built-in pattern
The page opens with a ready-to-play 4-bar basic rock groove at 100 BPM. Press **Play** immediately, or choose **Default groove** to reload it. Importing a MIDI file replaces the built-in pattern.
