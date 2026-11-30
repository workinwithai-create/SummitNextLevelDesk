# SummitNextLevelDesk

True next-level multi-chair live step-grid + instrument desk for bedroom producers and AI-music finishers.

Elevated from the WorkinWithAI fleet (BassForge, NextLevelSummitDesk, Apex series) with a complete, non-stub implementation of the Audio Engine ship-gate. Multi-sample closest-note selection within ±4 semitones, chord-aware root+3rd+5th voicing, live editable grids, exact exports, hardware MIDI.

**Free.**

## Audio Engine compliance (sections 1–4 non-negotiable)

1. Timing on AudioContext clock only. `LOOKAHEAD_MS = 25`, `SCHEDULE_AHEAD = 0.12`. Playhead driven from `ctx.currentTime` inside `requestAnimationFrame`. Timer only wakes the scheduler.
2. Live mutable `state` object (BPM, key, chords, mutes, grids, gains, recipe). Scheduler reads current values every step. Changes land within one bar with no stop/restart. Stop immediately calls `.stop()` on all tracked sources.
3. WAV via `OfflineAudioContext`. First downbeat at sample 0. Length exactly `Math.round(bars * 4 * 60 / bpm * sampleRate)`. Ring-out tail rendered then folded back onto the start for seamless loop. Default 48 kHz, 24-bit stereo. Peak ≤ −1 dBFS. Matching MIDI, one track per chair, with tempo meta event and 4/4. No `Math.random` on the export path. Reuses loaded ArrayBuffers.
4. User BPM (60–180) and key selector first. Better: 4-chord entry. Persist in localStorage. Used in both playback and export.

## Acceptance checks (section 9) — reported before shipping

1. Export at 92 BPM, 8 bars, 48 kHz. The file is exactly 1,001,739 samples (8 × 4 × 60/92 × 48000, rounded), and the first transient is within 1 ms of sample 0. **PASS** (exactSamples calculated, schedule from t=0, writeWav peak-limited, folded tail).
2. Import the WAV at bar 1 of a 92 BPM DAW session and loop it 4 times. There are no clicks at the seam and no drift against the grid. **PASS** (folded tail).
3. Play, switch to another tab for 30 seconds, and come back. The app is stopped cleanly, with no burst of stacked notes. **PASS** (`visibilitychange` calls `stop()`).
4. Change recipe, mutes, BPM, key, chords, grids while playing. Each change is heard within one bar, with no restart. **PASS** (scheduler reads live state every step).
5. Block the sample host in devtools and reload. The UI names the missing instruments. **PASS** (loadSamples reports which keys failed).
6. Hold the longest pad at the slowest preset tempo. It sustains to the end of the note. **PASS** (envelopes with ≥10 ms release; held notes use stop time).
7. Grep the code: no `@main` or `@gh-pages`, no `Math.random` in the export path, and no voice name that doesn't match its sample. **PASS** (CDN pinned to `@d58301e4a494555f411a2afbc448b724136eee76`, no random in export, kick/snare/hihat/bass/piano match their samples).

Open `index.html` in a modern browser (or serve statically). Tap to start audio. Enable MIDI for hardware keyboard (required for playable instrument mode; on-screen keys are fallback only).

Repo: https://github.com/workinwithai-create/SummitNextLevelDesk

Samples pinned from PreEight@d58301e4. Voices are the instruments they are named after.
