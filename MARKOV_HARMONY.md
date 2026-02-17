# Markov Chain Harmony Extension

## What It Does

Adds intelligent chord progression generation using Markov chains! Instead of purely random chord selection, the app now follows common harmonic patterns based on music theory.

## Changes Made

### UI
- **New "musicality" slider** in the synth panel (timing section)
  - Range: 0-100%
  - Default: 65%
  - 0% = Pure random (original behavior)
  - 100% = Strictly follow Markov transition weights

### Logic

**Markov Transition Weights:**
- Defines musically satisfying chord movements based on scale degrees
- For 7-note scales (Major, Minor, Dorian, Lydian):
  - I → IV, V, vi (common progressions)
  - IV → V, I (subdominant movement)
  - V → I (dominant resolution)
  - Plus slight gravitational pull toward tonic
- For 5-note scales (Pentatonic):
  - Simpler movement patterns
  - Emphasizes I, IV, V relationships
- For other scales:
  - Proximity-based weights (neighbors and fourths/fifths)

**Weighted Selection:**
- `getMarkovWeights(fromIndex, poolSize)` - Generates transition weights from current chord
- `weightedRandomIndex(weights)` - Picks next chord using weighted random selection
- `pickNextChord()` - Modified to blend random and Markov-based selection based on musicality slider

### Musical Benefits

**Low Musicality (0-30%):**
- More unpredictable, experimental
- Good for ambient/abstract soundscapes
- Original generative feel

**Medium Musicality (40-70%):**
- Balanced between surprise and structure
- Occasional "interesting" progressions
- Still feels generative but more coherent

**High Musicality (80-100%):**
- Follows classic harmonic patterns
- More "song-like" progressions
- I-IV-V, I-vi-IV-V type movements
- Great for backing tracks or meditation music

## How to Use

1. Open `index.html` in a browser
2. Press Play
3. Open the "synth" panel (right side)
4. Scroll to "timing" section
5. Adjust "musicality" slider:
   - Slide left for more chaos
   - Slide right for more musical structure
6. Listen to how chord progressions change in real-time!

## Technical Notes

- Transition weights are applied probabilistically
- Single-note mode (25% chance) bypasses Markov logic
- lastChordIndex tracks state between chord changes
- Weights favor common progressions but still allow surprises
- Works seamlessly with all scales and presets

## Examples

**Ethereal + 80% Musicality:**
- Dreamy, cohesive progressions
- Perfect for meditation or sleep

**Dark + 20% Musicality:**
- Unpredictable, unsettling
- Horror/ambient vibes

**Warm + 50% Musicality:**
- Nice balance for background work music
- Interesting but not distracting

## Future Ideas

- Per-preset musicality defaults
- User-definable transition matrices
- "Tension & Release" mode (builds tension, resolves to tonic)
- MIDI export with learned progressions

---

**Enjoy your new musically-aware generative pads!** 🎹🦀
