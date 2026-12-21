# DRIFT
### Stereo texture / user manual

**One sound. Three spaces.**

DRIFT combines moving fragments, rhythmic echoes and atmospheric reverb in a stereo effects pedal. Each page changes what the six controls do. The sound continues while you change pages.

**Availability:** DRIFT is not currently offered as a firmware download. This manual describes the intended controls. Operation on a physical pedal has not yet been confirmed.

## 01 / start

Connect your instrument and monitoring at a low level. On start-up DRIFT is bypassed and opens on **Space**. Press the **left footswitch** once to engage the effect.

To change pages, hold the left footswitch without turning a control for at least 700 ms, then release. The LED flashes green once for Space, twice for Grain and three times for Delay.

**Pickup:** after changing pages, turn a knob through its previous setting before it takes effect. This prevents sudden changes. If a mix begins at zero, turn it down first.

## 02 / Space

![Space controls](assets/space.svg)

*Shape the atmosphere.*

| Control | Function |
|---|---|
| Top left | Decay — length of the reverb |
| Top centre | Character and Haze selection |
| Top right | Reverb mix |
| Bottom left | Tone — darker gating to the left, bass reduction to the right |
| Bottom centre | Pre-delay — up to 180 ms |
| Bottom right | Drift — tape movement |

The nine selector positions are: **1** Sunset, **2** Night, **3** Desert, **4** Ocean (all Haze off); **5–8** the same four characters with medium Haze; **9** Ocean with full Haze.

Sunset blooms softly. Night favours reverse movement. Desert preserves a close attack. Ocean emphasises stereo width.

**Haze** adds a second layer of moving fragments. At full Haze, the Grain and Delay output is replaced. Use medium or less to keep echoes audible beneath it.

**Secondary controls:** hold the left footswitch and turn a Space control. Top left = output level; top right = Haze amount; bottom left = input gain; bottom centre = reverb routing; bottom right = Hold assignment. A shifted turn does not change page.

## 03 / Grain

![Grain controls](assets/grain.svg)

*Hold a moment. Play its fragments.*

| Control | Function |
|---|---|
| Top left | Position in the recording |
| Top centre | Grain mode |
| Top right | Grain mix |
| Bottom left | Grain size |
| Bottom centre | Pitch |
| Bottom right | Density |

Modes **1–9:** Cloud, Reverse, Upward, Centred, Stutter, Extended, Scatter, Alternate, Slow.

Press the **right footswitch** to freeze or resume the shared grain recording. Hold it for at least 900 ms to clear both grain layers and resume recording.

Try a sustained chord, freeze it, then change pitch and density. At a partial mix, new playing remains audible.

## 04 / Delay

![Delay controls](assets/delay.svg)

*Make time move between the channels.*

| Control | Function |
|---|---|
| Top left | Time — 25–640 ms by knob |
| Top centre | Delay mode |
| Top right | Delay mix |
| Bottom left | Feedback |
| Bottom centre | Echo tone |
| Bottom right | Cross-feedback |

Modes **1–9:** Equal stereo, Ping-pong, Offset, Wide, Eighth, Triplet, Dark, Offset eighth, Dub.

Tap the **right footswitch twice**, 100–1800 ms apart, to set the beat. Move the Time knob through pickup to return to manual timing. Hold the right footswitch for at least 900 ms to clear the echoes and tap memory.

## 05 / performance

On Space, press both footswitches briefly to choose what the right footswitch holds. Count the red LED flashes:

| Flashes | Hold function |
|---|---|
| 1 | Reverb Freeze — keeps the tail, excludes new sound |
| 2 | Infinite — keeps the tail and allows new sound |
| 3 | Preset Morph — one-second transition |
| 4 | Granular Freeze — locks the shared grain recording |

Reverb Freeze and Infinite cannot run together. Granular Freeze can run with either.

**Save:** hold both footswitches for 1.2 to under 3 seconds, then release on green. **Release holds without saving:** hold both for at least 3 seconds and release on red. A long right press on Space restores the preceding hold state on release.

## 06 / sounds to try

**01 / shoreline.** Select Ocean on Space, set a moderate reverb mix and a little Drift. On Grain choose Cloud with a low mix. Listen for movement around a clear attack.

**02 / backwards.** Select Night, then Reverse on Grain. Lower the pitch slightly. Increase the grain mix until fragments become distinct.

**03 / alternating.** Turn Grain mix to zero. On Delay choose Ping-pong, tap a beat twice and raise feedback gently. Listen to the left and right repeats.

**04 / still water.** Play a chord, freeze Grain and return to Space. Try Reverb Freeze, then Infinite. Listen to what happens when you play new notes.

## 07 / connections and MIDI

![Stereo audio connections](assets/connections.svg)

DRIFT uses the pedal's separate left and right audio paths and USB MIDI. A USB MIDI host is required for an external MIDI expression controller; there is no dedicated expression input. Use the Galaxia's specified 9 V DC centre-negative supply; connect equipment with the power off. The hardware diagram is schematic rather than a measured enclosure drawing.

| MIDI | Function |
|---|---|
| CC 1 | Expression between captured Space heel and toe settings |
| CC 7 / 11 | Output level / input gain |
| CC 20–25 | Grain controls |
| CC 26–31 | Delay controls |
| CC 64 / 69 | Assigned Hold / grain lock |
| CC 70 / 79 | Character / Hold assignment |
| CC 73 / 74 / 75 / 77 | Pre-delay / tone / decay / drift |
| CC 80 / 91 / 94 | Engage / reverb mix / Haze |
| Program change 0 | Manual controls |
| Program change 1–127 | Recall saved sound |

## 08 / first-use checklist

Use this page when a compatible firmware release becomes available. Do not install an unlisted or incompatible file.

- [ ] Confirm the exact supported pedal model and hardware revision in the release notes.
- [ ] Follow the published installation instructions and verify the download checksum.
- [ ] Start with monitoring low. Confirm bypass and engage.
- [ ] Confirm left-only, right-only and stereo input/output.
- [ ] Visit Space, Grain and Delay; check the three LED flash counts and knob pickup.
- [ ] Check each of the nine selector positions on each page.
- [ ] Check Grain freeze, resume and clear; Delay tap and clear.
- [ ] Check the four Hold assignments, save and release gestures.
- [ ] Check MIDI controls and preset recall if you use them.
- [ ] Listen for clicks, unwanted distortion, level jumps and channel imbalance.
- [ ] Power-cycle and check that normal operation resumes.

If you hear an unexpectedly loud signal, lose audio or encounter an update error, stop and follow the instructions for that specific firmware release.

---

*DRIFT / stereo texture · User manual · Controls described for version 0.2.*  
[Back to AECOR](../../README.md) · [Firmware downloads](https://github.com/zentreq/aecor/releases)
