# Generative Pads

A browser-based generative music synthesizer that creates evolving ambient pad sounds. It automatically cycles through harmonically related chords, producing atmospheric soundscapes with configurable timbre and musical parameters.

## How It Works

The app randomly selects chords from a scale-aware pool and plays them as layered pad voices using the Web Audio API. Oscillator stacks, filtering, envelopes, and convolution reverb shape the sound in real time.

## Running

No build step required. Open `index.html` in a modern browser.

```bash
# Or serve locally
python3 -m http.server 8000
```

Press **Play** or hit **Spacebar** to start/stop.

## Controls

- **Preset** — Six sound presets: Ethereal, Warm, Glass, Dark, Choir, Shimmer
- **Root Note / Scale / Octave** — Musical key, scale type (Major, Minor, Dorian, Lydian, Minor Pentatonic), and octave shift
- **Synth Panel** (slide-out) — Fine-grained control over:
  - Envelope (attack, release)
  - Filter (cutoff, resonance)
  - Character (detune, vibrato, drift)
  - Timing (chord change interval)

## Tech

- Single self-contained HTML file — no dependencies, no frameworks
- Web Audio API: OscillatorNode, GainNode, BiquadFilterNode, ConvolverNode
- Up to 4 stackable oscillator layers per voice
- Algorithmic impulse response for reverb
- Formant synthesis for the Choir preset
