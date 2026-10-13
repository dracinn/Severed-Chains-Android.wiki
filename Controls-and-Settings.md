# Controls and Settings

## Touch controls

- On-screen controls styled after a glass-and-gold controller: shoulder buttons (L1/L2/R1/R2) along the top, a face-button diamond, and Select/Start pills centered at the bottom.
- The left joystick floats to wherever your thumb lands.
- Face-button diamonds can be moved (drag the middle) and resized (pinch).

## Controls menu options

- **Touch Controls Opacity** — dims all controls including the shoulder/Select/Start pills. Defaults to 65% on fresh installs.
- **Touch Face Button Style** — PlayStation / Xbox / Switch letter styling for the overlay. Note: this styles the *touch overlay*; in-game button prompts are game textures and always show PlayStation glyphs.

## Physical controllers

Fully supported, same as upstream — detected on hotplug. While a gamepad is in use the touch overlay stays out of the way.

## Performance notes

- The engine renders at 240p internally and scales up. On mid-range GPUs (e.g. Adreno 619) the Native/1080p resolutions roughly halve the frame rate — 720p is a good balance. This is fill-rate bound, not a bug.
