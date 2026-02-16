# CLAUDE.md

## Project Overview

Generative Pads — a browser-based generative ambient music synthesizer. The entire application lives in a single `index.html` file (~1060 lines) with no external dependencies.

## Architecture

- **Single file**: All HTML, CSS, and JavaScript are in `index.html`. No build system, no modules, no package manager.
- **Audio engine**: Built entirely on the Web Audio API.
  - Signal chain: Oscillators → BiquadFilter (lowpass) → GainNode (envelope) → Master Gain + ConvolverNode (reverb) → AudioContext destination
  - Voices are created fresh per chord and released with a linear gain ramp to zero.
  - LFO nodes are created inline per oscillator for vibrato.
- **Presets** (`PAD_PRESETS` object, ~line 482): Six named presets define oscillator layer configs, envelope times, filter settings, and timing. The "choir" preset uses a special formant synthesis path with bandpass filter banks.
- **Chord generation**: `buildChordPool()` creates scale-aware triads/seventh chords. `voiceChord()` applies MIDI voicing across octaves. `pickNextChord()` randomly selects without repeating. `scheduleNextChord()` uses `setTimeout` with randomized timing.

## Key Functions

- `playChord(midiNotes)` — Core voice creation and playback
- `buildChordPool()` — Generates chord pool from root note + scale
- `scheduleNextChord()` — Timing loop for chord changes
- `updateSynthFromPreset(preset)` — Applies preset to all UI controls
- `createImpulseResponse()` — Generates reverb impulse algorithmically

## Conventions

- No build step. To test changes, reload `index.html` in a browser.
- All state is in global variables at the top of the `<script>` block.
- UI controls update global state directly; changes take effect on the next chord.
- MIDI note numbers are used throughout (e.g., 60 = middle C).

## Common Tasks

- **Add a new preset**: Add an entry to `PAD_PRESETS` and a corresponding `<option>` in the preset `<select>` element.
- **Add a new scale**: Add the interval pattern to the `SCALES` object and a corresponding `<option>` in the scale `<select>`.
- **Modify the signal chain**: Look for `playChord()` — that's where oscillators, filters, and gain nodes are wired up.
- **Change scheduling behavior**: Modify `scheduleNextChord()` and `pickNextChord()`.
