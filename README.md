# Vocal Effect Lab

A single-file HTML demo of a vocal effects processor, built for a signals & systems course.

Record your voice, apply an effect, and see what it does in the frequency domain.

## Features
- **Record / load / synth sample voice**, A/B compare with the original, live mic mode (use headphones)
- **EQ graph**: total frequency response |H(f)| of 7 cascaded biquad filters plus live input/output spectrum; drag the bands directly
- **Effects**: pitch correction (YIN pitch detection, snapped to key/scale), pitch shift, diatonic harmonizer, 18-band vocoder, compressor, distortion, bit-crusher, ring modulator, chorus/flanger, doubler, delay (normal / ping-pong), convolution reverb
- **26 presets** (classic + pro vocal-processor styles), plus save/export/import of your own effects
- **Export** the processed voice as WAV

## Run
Open `index.html` in Chrome, or serve it over HTTPS / `localhost` so the browser allows microphone access.
No build step or external libraries are needed: it uses only the Web Audio API and AudioWorklet.
