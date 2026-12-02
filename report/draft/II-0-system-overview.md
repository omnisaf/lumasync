# II. Literature Reviews for Technical Modules — system overview

> **Owner:** Sathvik drafts, everyone reviews. **Target length:** ½ page plus one figure.
> The template asks for: a system block diagram, how the blocks work together, and which module
> owns each block.

## Block diagram

TODO — figure for the Word file. Source of truth: the pipeline in
[`docs/ARCHITECTURE.md`](../../docs/ARCHITECTURE.md). Rough shape:

```
 mic / line-in ──► [M1 Audio] ──AudioFrame──► [M3 Rhythm] ──RhythmState──┐
                        │                                                 │
                        └──AudioFrame──► [M5 ML / recognition] ──MusicContext──┤
                                                                          ▼
 MIDI / UI controls ──LiveControls──────────────────────────────► [M4 Superposition]
 song library (planned looks) ───────────────────────────────────►        │
                                                                    LightIntent
                                                                          ▼
                                                               [M2 Lighting] ──DMX──► lights
```

## How the blocks work together

TODO — one paragraph. Points to cover:
- Modules exchange data only through the types in `lumasync/contract.py`
  (`AudioFrame`, `RhythmState`, `MusicContext`, `LiveControls`, `LightIntent`).
- Fast path (beats, flashes) vs slow path (mood, recognition), so slow layers never delay a flash.
- The delay budget: about 45 ms from sound to light.
- Superposition: a missing layer counts for zero; the mic-only base show always runs.

## Who owns each block

| Block | Module | Owner |
|---|---|---|
| Audio in → features | M1 Signal Processing of Audio | Youtso |
| Look → DMX on each fixture | M2 Real-Time Adaptive Lighting Control and LED Interface | Mo |
| Onsets, tempo, beats | M3 Rhythm, Tempo and Transient Detection | Remsha |
| Blend layers, safety cap, delay | M4 Superposition of Inputs and Latency Optimization | Sathvik |
| Mood, song recognition | M5 Machine Learning: Mood and Crowd-Energy Estimation | Rohan |
