# Changelog

## 2026-02-17 - UI Polish + Range Updates

### Changes
1. **Custom Toggle Switch**: Replaced basic checkbox with styled toggle switch
   - Matches overall UI aesthetic
   - Smooth animations and visual feedback
   - Purple accent when enabled
2. **Octave Range Update**: Changed from -2/+2 to 0/+2
   - Removed low octaves (-1, -2) that were too low
   - Now only uses octaves 0, +1, +2
   - Auto shift works across new range
3. **Default Settings**:
   - Tempo default: 10 seconds (slider value 64)
   - Auto shift: enabled by default
4. **Title Update**: Changed webpage title to "AMBIANCE" (all caps)

### UI Updates
- Styled toggle switch for "auto shift"
- Status indicator shows "on" or "off"
- Consistent visual language throughout

### Technical Details
- Custom CSS toggle with `.toggle-switch` and `.toggle-slider`
- Auto shift range: `[0, 1, 2]` instead of `[-2, -1, 0, 1, 2]`
- Tempo slider default: `value="10"`
- Auto octave toggle: `checked` by default

---

## 2026-02-17 - Markov Chain Harmony

### Changes
- Added intelligent chord progression system using Markov chains
- New "musicality" slider (0-100%) controls blend between random and harmonic progressions
- Transition weights based on music theory (I-IV-V, etc.)
- Scale-aware: Major, Minor, Dorian, Lydian, Pentatonic

### Features
- Low musicality (0-30%): Experimental, unpredictable
- Medium (40-70%): Balanced structure with surprises
- High (80-100%): Traditional song-like progressions

See `MARKOV_HARMONY.md` for full documentation.
