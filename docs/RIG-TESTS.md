# Rig tests at Resonnce

A log of every time we plug into the venue's real lights: what we ran, what we saw, and what is
still open. Newest first. How to wire and test is in [HARDWARE.md](HARDWARE.md).

## 2026-12-01: first DMX signal (Sathvik)

**Goal:** prove the USB→DMX cable (DSD TECH SH-RS09B) can make a real light move. **Result: yes.**

### The rig that day

One of the two lighting racks had been taken down. What was left on the bar:

- **4 RGB LED pars** (assumed LPC1818, not yet checked).
- **2 blinder boxes**, one at each end of the bar. Each box holds **2 blinder lamps** (left and right).

So the rig is smaller than the 8 pars + 4 blinders in HARDWARE.md §7, and our
`lumasync/m2_lighting/patch.json` (8 pars at addresses 1–71, no blinders) does not match it.

Safety: laptop on battery while the cable was connected (the cable is not isolated; see HARDWARE.md §8).

### What we ran and what happened

| Command | What we saw | What it means |
|---|---|---|
| `tools/dmx_test.py blink` | All lights react. Pars show random colours and patterns. Blinders: **only the left lamp in each box flashes**, in both boxes. The right lamps stay dark. | Signal reaches the whole chain. The random pars are expected: `blink` sets *every* channel to 255, including each par's strobe and built-in-program channel (channel 9 on the newer LPC1818), so the pars run their own programs. The blinder result is **not** expected (see below). |
| `tools/dmx_test.py walk --start 1 --count 12` | **No light moved at all.** | Most likely the pars need their master dimmer up: `walk` turns on one channel at a time, so with the dimmer (probably channel 1) at 0, a colour channel alone shows nothing. Or no par sits at address 1 any more after the rig change. |
| `./run.sh` (demo song `demo_neon_drive.wav`, looping, laptop speakers) | App ran about 5 min, `dmx=connected`, ~43 fps. **Colours were clearly wrong. Timing felt a little off.** | **Not a clean test:** the `dmx_test.py` loop was still running in another terminal, so two programs sent DMX down the same cable at once. Their frames mix, which alone can give wrong colours and odd timing. Redo with only the app running. Even then, expect wrong colours: the par profile is a guess. Timing: see item 7 below. |

### Open troubleshooting, in order

1. **Find each light's address and mode.** Read the display on every par and both blinder boxes
   (for example `A001` = 11-channel mode, `d001` = 7-channel mode on the newer LPC1818).
   Write them down with a photo.
2. **Redo `walk` with the dimmer held up:**
   `.venv/bin/python tools/dmx_test.py walk --start 1 --count 12 --hold 1=255`
   Write down what each channel does. Use the real start address from step 1 if it is not 1.
3. **Blinder right lamps.** `blink` turns on all 512 channels, so a lamp that hears DMX should
   light. Both boxes fail the same way (right lamp dark), which points to a setting, not a broken
   lamp. Check, in order:
   - the box's DMX mode: in some modes the two lamps share one channel, in others each has its own,
     and some modes have a macro/effect channel where 255 means something other than "on";
   - `walk` across the blinder's channels (HARDWARE.md says 81, 89, 97, 105 for the old rig) to
     find which channel drives the right lamp;
   - only then suspect the lamps themselves.
4. **Write the real fixture profiles** (par and blinder) in `lumasync/m2_lighting/profiles.json`
   from steps 2–3, and mark them verified.
5. **Rewrite `patch.json`** for the rig as it is now: 4 pars + 2 blinder boxes at their real
   addresses. Keep the 8-par patch as a second file if the second rack comes back.
6. **Run `./run.sh` again** on the real patch and film it, for the Dec 10 progress report.
7. **Timing felt a little off** (but see the note above: a second program was also sending DMX,
   so redo this first). The app's own numbers were good: processing ~2 ms,
   `sound->light` under 1 ms, BPM steady at ~125. So the delay is probably outside our code.
   What the log showed:
   - **Beat confidence fell** from ~0.9 to ~0.3–0.5 after the first minute. Beats fired on a
     shaky grid → pulses can look early or late.
   - **The song match was lost** after the song looped (`song=demo_neon_drive (0.98)` at the
     start, then `song=-`, `m4=none`). The show fell back to generic pulse/chase looks.
   - Delays the app does not measure yet: laptop speaker output (macOS reported ~41 ms), the
     "dumb" cable's frame timing (HARDWARE.md §5), and each light's own LED response.
   To check: film the speaker and a light together, count the frames between a kick and the
   flash, then tune `--lead-ms` (fires beat pulses early). Test from a line-in (`--source mic`),
   not the laptop speakers. Find out why confidence drops and why the song match does not
   survive a loop (M3 / M4).
