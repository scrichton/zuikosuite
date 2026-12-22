# Zuiko Suite

**MSFG Host · Too-Five-Nine · The Blue Box**

2 West Coast inspired MPE compatible virtual instruments and a complex sequencer host with built in audio processing, drum machine and external hardware control by ZuikoMedia, for macOS, Windows and Linux, with the two instruments also available for Akai MPC.

A standalone playground for virtual complex synthesis methodologies based on modular principles.

![MSFG Host, Too-Five-Nine and The Blue Box](screenshots/zuiko-suite-lead-v2.png)

| | What it is | Formats |
|---|---|---|
| [**MSFG Host**](#msfg-host) | Two 16-stage function-generator sequencers that play any plug-in instrument, with LFOs, envelopes, a modulation matrix, drum synths and hardware-synth control | Standalone app (plus the MSFG-Midi plug-in) |
| [**Too-Five-Nine**](#too-five-nine) | A well known WestCoast complex oscillator voice with wavefolder, low pass gate, binaural panner and spring reverb | AU, VST3, standalone, MPC |
| [**The Blue Box**](#the-blue-box) | A polyphonic formant synthesizer with a three-band filter, low pass gate, pitch-shifting echo and FDN reverb | AU, VST3, standalone, MPC (plus LV2 on Linux) |

---

## Download

| Platform | File | Contents |
|---|---|---|
| **macOS** | [ZuikoPlugs-Suite-v1-Mac.zip](https://github.com/scrichton/zuikosuite/raw/main/releases/ZuikoPlugs-Suite-v1-Mac.zip) (47.6 MB) | `ZuikoPlugs Installer.pkg` and install instructions. Installs all three apps, the AU and VST3 plug-ins, the MSFG-Midi plug-ins, and the manuals |
| **Windows (64-bit)** | [ZuikoPlugs-Suite-v1-Win.zip](https://github.com/scrichton/zuikosuite/raw/main/releases/ZuikoPlugs-Suite-v1-Win.zip) (35.1 MB) | A folder per product: MSFG Host (`.exe` + MSFG-Midi VST3), Too-Five-Nine (`.exe` + VST3), The Blue Box (`.exe` + VST3), with manuals and licence notices |
| **Linux (64-bit, x86_64)** | [ZuikoPlugs-Suite-v1-Linux.zip](https://github.com/scrichton/zuikosuite/raw/main/releases/ZuikoPlugs-Suite-v1-Linux.zip) (36.2 MB) | A folder per product: MSFG Host (app + MSFG-Midi VST3), Too-Five-Nine (app + VST3), The Blue Box (app + VST3 + LV2), with manuals and licence notices |
| **Akai MPC** | [ZuikoPlugs-Suite-v1-MPC.zip](https://github.com/scrichton/zuikosuite/raw/main/releases/ZuikoPlugs-Suite-v1-MPC.zip) (1.0 MB) | Too-Five-Nine and The Blue Box as MPC plug-ins, built for both 32-bit (Gen 1) and 64-bit MPC hardware. See [MPC versions](#mpc-versions) |

The files are also in the [`releases/`](releases) folder.

### Installing

**macOS**: unzip and run `ZuikoPlugs Installer.pkg`. Apps go to `/Applications`, plug-ins to `~/Library/Audio/Plug-Ins/Components` (AU) and `~/Library/Audio/Plug-Ins/VST3`, and manuals to `~/Documents/ZuikoPlugs`. The software isn't code-signed. The installer clears the quarantine flag for you, but if macOS still blocks an app, run `after-install.command` from `~/Documents/ZuikoPlugs`.

**Windows**: unzip anywhere and run the `.exe` files. Copy each `.vst3` into `C:\Program Files\Common Files\VST3`. The apps aren't signed, so the first time you run one SmartScreen may show a warning: click **More info**, then **Run anyway**.

**Linux**: unzip anywhere and run the apps from their folders (for example `./Too-Five-Nine`). Copy each `.vst3` folder to `~/.vst3` (just for you) or `/usr/lib/vst3` (all users), and The Blue Box's `.lv2` folder to `~/.lv2`, then rescan plug-ins in your host. In each standalone app, choose your audio device (ALSA or JACK) and MIDI input under **Options > Audio/MIDI Settings**. The builds need an X11 or XWayland desktop and were built on Ubuntu 22.04, so they run on Ubuntu 22.04, Debian 12 and newer.

### MPC versions

Too-Five-Nine and The Blue Box are available as plug-ins for Akai MPC hardware. There is no MPC version of MSFG Host: the MPC is a much better sequencer in this context, and every function of the plug-ins can be automated within the MPC.

**Installing on MPC**

These steps follow the OpenMPC [Getting Started guide](https://github.com/open-mpc/mpc-vst-plugins/blob/main/docs/GETTING_STARTED.md), which has more detail.

1. **Check your MPC.** It needs MPC OS 3.10.1 or later (see Preferences > Info). Gen 1 (Live, Live II, One, X, Key, Force) and Gen 2 (Live III, One G2, Key G2, XL) models are supported.
2. **Turn on external plug-ins.** On the MPC, go to Preferences > Enhancements and switch on **Enable Enhancements**, then **External Plugin Support**. Wait a few seconds so the setting saves before you restart.
3. **Make the plug-in folder.** At the top level of a drive the MPC uses (the internal drive, an SD card or a USB drive), create a folder named exactly `VST2 Plugins`.
4. **Copy the plug-ins.** Unzip `ZuikoPlugs-Suite-v1-MPC.zip` and copy both folders, `ZuikoPlugs - VST - Too-Five-Nine` and `ZuikoPlugs - VST - The Blue Box`, into `VST2 Plugins`. Keep the folder names as they are.
5. **Restart the MPC.** The plug-ins appear in the plug-in browser under **External VST Plugins**. The browser only updates at startup, so restart whenever you add or remove a plug-in.

External plug-ins run inside MPC OS as community-supported software, so save your projects often. Plug-ins installed under an MPC OS older than 3.10.1 need moving into `VST2 Plugins` before they show up; the guide explains how.

The MPC plug-ins differ from the desktop versions in a few ways:

- **Voices:** both plug-ins run a limited number of voices on Gen 1 MPC systems.
- **Effects removed:** the effects are removed from both plug-ins on MPC. That means no Head panner or Trampoline spring on Too-Five-Nine, and no Phon echo or FDN reverb on The Blue Box. The MPC has its own effects, which can be more efficient and easier to control.
- **Oversampling:** oversampling was reduced so the plug-ins fit within the MPC's CPU, so extreme frequency modulation may not sound the same as on the desktop.
- **Modulation:** each MPC plug-in has 8 modulation slots instead of the desktop's full pin matrix.

## Manuals

| | |
|---|---|
| MSFG Host | [MSFG-Host-User-Manual.pdf](manuals/MSFG-Host-User-Manual.pdf) |
| Too-Five-Nine | [Too-Five-Nine-User-Manual.pdf](manuals/Too-Five-Nine-User-Manual.pdf) |
| The Blue Box | [The-Blue-Box-User-Manual.pdf](manuals/The-Blue-Box-User-Manual.pdf) |

**[Supported hardware for MSFG Host →](docs/SUPPORTED-HARDWARE.md)** (474 hardware maps from 124 makers)

---

## MSFG Host

**Multi Stage Function Generator Host.** A standalone app that plays one plug-in instrument (Audio Unit on macOS, VST3 on Windows and Linux), or processes live audio, from two 16-stage sequencers inspired by the Buchla 248 Multiple Arbitrary Function Generator and the RYK 185.

**Signal flow:** Sequencers 1 and 2 → notes, MIDI and matrix → instrument (or audio input) → channel strip FX 1 → 2 → 3 → mix (+ Boom-Tic drums through their own FX) → output and recorder.

### Sequencers

<img src="screenshots/msfghost/04-sequencer-2.png" width="720" alt="Sequencer 2">

- **Two 16-stage sequencers.** Each loops between a First stage and a Last stage, in one of four directions: Forward, Backward, Ping-pong or Random.
- **Per-stage controls:**
  - **Level A / B**: two voltages, 0 to 1. Level A also plays the note.
  - **Slope (A / B)**: glide to the level instead of stepping.
  - **Quantise (A / B)**: snap to 12 steps per octave.
  - **Time**, with five ranges: .03 s, .3 s, 3 s, 30 s or 3 min. Hold Shift to snap to clock divisions.
  - **Prob**: the chance the stage fires.
  - **Ratchet**: 1–4 repeats within the stage.
  - **Repeat**: play the stage 1–8 times.
  - **Pulse 1 / Pulse 2** outputs.
  - **Cycle F / L** loop markers.
- **Stage commands, after the Buchla 248:**
  - **Stop**: halt after this stage.
  - **Sust**: hold while the Start gate is held.
  - **Enbl**: run only while the gate is held.
- **Outputs:** Voltage A, Voltage B, stage ramp, stage index, stage time, all pulses, Pulse 1, Pulse 2 and Running.
- **SEQ Mode:**
  - **Alone**: Sequencer 1 only.
  - **Apart**: the two sequencers run independently.
  - **Siamese**: Sequencer 2 is added to or subtracted from Sequencer 1.
  - **Shadow**: as Siamese, but Sequencer 2 steps once each time Sequencer 1 completes a loop.
- **Editing:**
  - Right-click a stage to copy it, paste it, or paste it to every stage in the loop.
  - The dice randomises Voltages A and B. Shift-click to randomise the stage times too.
  - Keyboard shortcuts: Space starts and stops. Hold A, B or T and scroll to change Voltage A, Voltage B or Time. There are also step, jump and freeze keys.

### Transport and clock
- Start, Stop, Advance and Reset. Holding Start acts as the gate for Sust and Enbl stages.
- **Tempo**: drag it, or double-click to type a value. Stage times are set at 120 BPM and scale with the tempo.
- **Stage Sync**: measure stage times against 1/8, 1/16 or 1/32, including triplets.
- **MIDI keys:**
  - **Thru only**: keys go to the instrument only.
  - **Gate + retrigger**: held keys are the gate, and each new note restarts the sequencer.
  - **Gate only**: held keys are the gate.
  - **Advance (ext clock)**: each note steps the sequencer one stage.
- **MIDI clock:** always sends 24 ppqn clock and Start/Stop to the instrument. Can follow incoming MIDI clock.

### Notes and scales

<img src="screenshots/msfghost/02-sequencer-1-notes-and-scales.png" width="720" alt="Notes and Scales">

- Voltage A plays melodies over five octaves from a base note. You can set the gate length, MIDI channel and trigger source (Pulse 1, Pulse 2 or every stage).
- **14 scales:** Chromatic, Major, Minor, Dorian, Phrygian, Lydian, Mixolydian, Locrian, Harmonic minor, Melodic minor, Major pentatonic, Minor pentatonic, Blues and Whole tone.
- **Velocity from Voltage B.**
- **Ratchet Arp:** `xN Oct` plays each repeat an octave higher; `xN Scale` steps each repeat up the scale.

### Modulation matrix

<img src="screenshots/msfghost/01-sequencer-1-modulation-matrix.png" width="720" alt="Modulation matrix">

- **16 routes per sequencer.**
- **Sources:** the sequencer outputs, LFO 1–4 and Env 1–4.
- **Destinations:**
  - a MIDI channel: CC, 14-bit CC, NRPN or 7-bit NRPN
  - the instrument's parameters, at full resolution
  - the parameters of channel strip FX 1–3
  - **HW Synth**, through a hardware map
- **Per-route controls:** On, Amount (negative values invert), Offset, Smooth (slew), and a live Value display.
- Several routes to the same target are summed. Hardware routes are thinned to the MIDI port's speed so they never delay notes.

### Generators (4 LFOs)

<img src="screenshots/msfghost/05-generators.png" width="720" alt="Generators">

- **25 waveforms:** Sine, Triangle, Ramp Up/Down, Square, Pulse 25% and 12%, Trapezoid, Exp and Log Rise/Fall, Half Sine, Bell, Shark Fin, Double Sine, Bounce, Steps 4 and 8, Stair Triangle, Sample & Hold, Smooth Random, Random Walk, Chaos and Noise.
- **Sync:**
  - **Free**: a rate in Hz.
  - **Clock**: note values, including dotted and triplet.
  - **Sequencer pulse**: restarts on each pulse.
- Phase, Delay and Fade (after a pulse), One shot, and Bipolar.

### Aux Envelopes (4 × DAHDSR)

<img src="screenshots/msfghost/06-aux-envelopes.png" width="720" alt="Aux Envelopes">

- **Triggers:** Free (per second), Clock, a sequencer pulse (every Nth pulse or several per pulse), or MIDI note.
- **Controls:** Delay, Attack, Hold, Decay, Sustain and Release, plus Gate length and Curve (from linear to exponential).
- **Reset:** restart from zero or from the current level.
- **Invert.**

### Boom-Tic drums

<img src="screenshots/msfghost/07-boom-tic.png" width="720" alt="Boom-Tic">

- **Four drum synths**, synthesised live with no samples. They play even when no instrument is loaded, and the recorder captures them.
- **25 sound models:**

  | Group | Models |
  |---|---|
  | Analogue, 808/909 style | Kick, Snare, Tom, Rim, Clap, Closed hat, Open hat, Cowbell |
  | Two-operator FM | Kick, Snare, Tom, Hat, Bell |
  | Physical models | Kick, Snare, Tom, Wood, Metal |
  | Percussion | Conga, Bongo, Claves, Maracas, LPG Bongo (Buchla 292-style), Shaker, Tambourine (PhISEM) |

- **Per-drum controls:** On, Hit, Tune, Decay, Tone, Snap, Level, Pan and Accent.
- **Triggers:** None, Clock, Sequence, a sequencer pulse, or MIDI note. Division, Offset and Length (1–16) apply to Clock and Sequence.
- **Pattern:** a 16-step pattern per drum, with accents. Click to cycle a step through off, on and accent, or drag across steps.
- **Drum FX:** three effect slots and a Mix control. Effect tails ring on for up to 10 s.

### Instrument, channel strip and recording
- Hosts Audio Units (AUv2 and AUv3) on macOS, and VST3 on Windows and Linux (from `~/.vst3`, `/usr/lib/vst3` and `/usr/local/lib/vst3`). Scan for installed plug-ins, then open the instrument's own editor.
- **Audio input pass-through** when no instrument is loaded. A mono input is copied to every output.
- **Channel strip:** three effect slots, each with an editor button, bypass and chooser. The matrix can drive their parameters.
- **Recorder:** writes the final output, drums included, to a 24-bit WAV in `Documents/MSFG Host/Recordings`.

### MIDI out and hardware maps

<img src="screenshots/msfghost/08-menu.png" width="720" alt="Menu">

- **MIDI out port:**
  - **Send**: Everything, Notes + CCs, or Clock only.
  - Turn clock and transport out on or off separately.
  - **Speed**: 5-pin DIN or USB.
  - MIDI thru.
- **474 hardware maps from 124 makers**, including SysEx-controlled synths such as the Oberheim Matrix-1000, Matrix-12 and Xpander. See **[Supported hardware](docs/SUPPORTED-HARDWARE.md)**.
- **Sessions** (`.msfghost`) save both sequencers, the matrices, LFOs, envelopes, drums, instrument, effects and all settings. **Init** resets everything except the loaded instrument.
- **Panic** sends all notes off and resets controllers on all 16 channels.
- **Realtime Output** tab: live meters for every output, LFO and envelope.
- Drawing can use the CPU or GPU (OpenGL). The window can be resized freely.

<img src="screenshots/msfghost/03-sequencer-1-realtime-output.png" width="720" alt="Realtime Output">

---

## Too-Five-Nine

**A well known WestCoast complex oscillator voice, played from a keyboard.** Built around a model of the Buchla Model 259 Programmable Complex Waveform Generator, with oscillator waves and low pass gate response matched to recordings of a Buchla Music Easel.

![Too-Five-Nine](screenshots/too-five-nine/panel.png)

**Signal flow (per voice, 1–8× oversampled):** Wobble Voice → Deformation bus → Singing Voice → Inner Reflections wavefolder → LPG inputs → Limbo & Growl LPG + drive → Head binaural panner → Level → Trampoline spring (shared) → stereo out.

### Modules

| Module | Functions |
|---|---|
| **Discombobulator - Rand** (after the Buchla 266) | White, pink and blue noise; Fluct 1 and 2 (smooth random); Quant N+1 and Quant 2N (stepped random); Stored and Stored Dist (sample & hold); Integrator (slewed); Pulse. Controls: Rate 1 and 2, Slew, Rate, States N (1–6), Dist, Pulse source (Clock, Keys or Sync) and Division |
| **Quad Lob - Env/LFO** (after the Buchla 281) | Four attack/decay generators, A–D, one set per voice. Modes: Transient, Sustained or Cyclic (LFO). Triggers: MIDI Gate, Rand Pulse or tempo Sync. Quadrature linking for A-B and C-D gives the Quad A+B and Quad C+D outputs |
| **Wobble Voice - Osc** | Modulation oscillator: saw, square or triangle. Range High is 32 Hz–8.2 kHz; Range Low is 0.2–80 Hz (LFO). Optional keyboard tracking |
| **Deformation - Bus** | FM Index (linear, through-zero, up to 4× deviation), AM Index, Timbre Mod and Phase Lock (hard sync) |
| **Singing Voice - Osc** | Principal oscillator with Easel-sampled sine, square and spike wavetables (C1–C6). Pitch ±3 octaves, Fine ±100 cents, and Glide up to 2 s |
| **Inner Reflections - Fold** | The 259's five-cell wavefolder (DAFx-17 model, polyBLAMP band-limited). Controls: Timbre, Symmetry, Order (fold or shape crossfade) and the LPF |
| **Limbo & Growl - LPG** | Plaits low pass gate fitted to the Easel's gate. Controls: Decay, Colour and Velocity. Response: VCA, Ping, Gate, Env or Env VCA. TL072 Drive, 0–26 dB. Input 1: Final, PO Sine, Square, Triangle, Spike or Wobble. Input 2: noise or four TAB101 ring-modulator modes |
| **Head - Binaural Panner** | A Doppler binaural panner on every voice (from Parasites/Warps). Controls: Orbit, Rate, X, Y and Room (Off, Tiny, Small, Medium or Huge) |
| **Trampoline - Reverb** | Zero-latency convolution of a 208C spring tank. Controls: Mix, HPF, Tone, Length, and four spring IRs (Low, Mid, High and Low Long) |

### Performance and playing
- **Vintage:** turns from Precise to Vintage, adding per-note tuning offsets, timbre variation and slow drift.
- **Note Priority:** Low, High or Last (mono).
- **Glide Mode:** Linear, Exp, or Auto (SH-101 behaviour in mono, Juno-106 in poly).
- **Voices:** mono, or 2–6 voices. Each voice has its own oscillators, folder, gate, drive, Quad Lob and panner. Rendering can be multicore.
- **MPE:** per-note bend (±48 semitones), pressure and slide (CC74). Lower and upper zones both work.
- Pitch bend range is adjustable. The mod wheel adds up to +50 % Timbre. Velocity and aftertouch are per voice.
- **Tempo sync:** follows the host transport, or incoming MIDI clock in the standalone app.

### Modulation matrix (21 × 12)

![Too-Five-Nine with the matrix hidden](screenshots/too-five-nine/panel_collapsed.png)

- **Sources:** White, Pink and Blue Noise; Fluct 1 and 2; Quant N+1 and 2N; Stored; Stored Dist; Integrator; Pulse; Env A–D; Velocity; Aftertouch; Quad A+B; Quad C+D; Slide; Note Pitch.
- **Destinations:** Wobble Freq, FM Index, AM Index, Timbre, Pitch, Symmetry, Order, LPG Strike, LPG Decay, LPG Level, Pan X and Pan Y.
- **Pins:** each pin is a depth from −100 to +100 %. Click to patch at +50 %, Alt-click for −50 %. Every pin can be automated from the host.
- **LPG Strike:** `Pulse → LPG Strike` plays the instrument with no keys held.
- **Hide/show:** the matrix can be hidden to shorten the window.

### Settings, tuning, presets and MIDI learn

<img src="screenshots/too-five-nine/panel_settings.png" width="49%" alt="Settings"> <img src="screenshots/too-five-nine/panel_learn.png" width="49%" alt="MIDI learn">

- **Settings (CONFIG):**
  - Voices and Render (multicore or single core).
  - MPE.
  - Oversampling: 1×, 2×, 4× or 8×.
  - polyBLAMP and Pure Sine.
- **Microtonal tuning:**
  - Load Scala `.scl` scales and `.kbm` keyboard maps.
  - **Key Follow**, after the Roland D-50: micro- and macro-tonal spreads, fixed pitch, inverted keyboards and stretched octaves.
- **Presets:**
  - Six factory presets plus your own, stored in `~/Library/Audio/Presets/ZuikoPlugs/Zuiko259`.
  - The **dice** rolls a fresh, playable patch.
- **MIDI learn:** map any control to a CC by moving a hardware control or typing the CC number. Mappings are saved with the session.
- **Header:** Pan Spread, Level (−48 to +6 dB) and Zoom (50–150 %).
- **OLED display:** shows the last control you touched, the voices and cores in use, and the pulse source.

<br>

Inspired by my Buchla 208C, with all IRs directly captured from this unit's spring reverb.

<img src="screenshots/too-five-nine/buchla-208c.jpg" width="33%" alt="Buchla 208C">

---

## The Blue Box

**A polyphonic formant synthesizer in the spirit of a small modular case.** Two Bakau formant oscillators run through a three-band filter, a low pass gate with drive, a rotating-head pitch-shifting echo and an FDN reverb.

Inspired heavily by the work of Nathan Moody ([Bandcamp](https://nathanmoody.bandcamp.com/album/tudes-i-blue-box)).

![The Blue Box](screenshots/the-blue-box/panel.png)

**Signal flow (per voice, 1–8× oversampled):** Mod Bakau → Tangle bus → Bakau Primary Osc → Brothers Three filter → Limbo & Growl LPG + drive → voice pan → Level → Phon echo (shared) → FDN reverb (shared) → stereo out.

### Modules

| Module | Functions |
|---|---|
| **Discombobulator - Rand** | White, pink and blue noise; Fluct 1 and 2; Quant N+1 and Quant 2N; Stored and Stored Dist; Integrator; Pulse. Controls: Rate 1 and 2, Slew, Rate, States N, Dist, Pulse source (Clock, Keys or Sync) and Division |
| **Quad Lob - Env/LFO** | Four attack/decay generators, one set per voice. Modes: Transient, Sustained or Cyclic. Triggers: MIDI Gate, Rand Pulse or tempo Sync. Quadrature-linked pairs |
| **Root System - Mod Bakau** | Formant oscillator: a triangle core firing an impulse generator. Controls: Frequency (High or Low range, so it can act as an LFO), Keyboard tracking, Tilt (ramp, triangle or saw), Formant (with undertone division and multiphonics), Breeze (output level into a sine-shaping overdrive), Constant (Wave or Formant) and Steps |
| **Tangle - Cross-Mod Bus** | Source (Square or Formant), FM Index, FM mode (Lin or Exp), Breeze Mod (AM), Formant Mod, Tilt Mod, Brothers FM (filter), and Sync (soft sync) |
| **Bakau - Primary Osc** | The voice you hear. Pitch ±3 octaves, Fine and Glide, plus the same Tilt, Formant, Breeze, Constant and Steps controls as the Mod Bakau |
| **Brothers Three - Filter** | Three state-variable blocks: Low, Centre and High. Controls: Freq (13.75 Hz–14 kHz), Breadth, Quality (resonance up to self-oscillation, or a notch), Mode (Crossover or Formant), Input 1 and Input 2 sources with levels, Key tracking, and Output (All, Low, Centre, High or Bypass) |
| **Limbo & Growl - LPG** | Plaits low pass gate. Controls: Decay, Colour and Velocity. Response: VCA, Ping, Gate, Env or Env VCA. TL072 Drive, 0–26 dB, per voice |
| **Phon - Echo** | Rotating-head pitch-shifting echo, after the Springer Tempophon, with four tabs. **Echo:** Time (7 ms–1.7 s), Pitch, Depth (±2 octaves), Feedback (Loop 1 re-shifts, Loop 2 doesn't), Mix, Loop Tone, Tape Slew, Freeze and Tempo. **LFO 1/2:** six shapes up to 5 kHz, with sync. **Mod:** route either LFO to Pitch, Echo, Feedback, Depth or Mix. **Options:** Grain, Jitter, Smoothing, Heads, Window, Quant, 16-bit and Smooth+ splices |
| **FDN - Reverb** | Four-line feedback delay network, after Tom Erbe's Erbe-Verb paper. Controls: Size, Pre-Delay (7–500 ms), Decay (up to infinite), Absorb, Tilt, Mix, Depth (cyclic to ergodic, with shimmer), Speed, Reverse and Tempo |

### Performance and playing
- **Vintage:** per-note drift of pitch, Mod Bakau frequency, filter cutoff and Tilt.
- **Note Priority:** Low, High or Last.
- **Glide Mode:** Linear, Exp or Auto.
- **Voices:** mono, or 2–6 voices. Each voice has its own oscillators, bus, filter, gate, drive, Quad Lob and pan. Rendering can be multicore.
- **MPE:** per-note bend, pressure and slide. The mod wheel opens the filter by up to 3 octaves. Pitch bend range is adjustable.
- **Tempo sync:** one clock drives the Discombobulator, Quad Lob, the Phon echo's tempo and LFOs, and the reverb's tempo.

### Modulation matrix (21 × 18)

![The Blue Box modulation matrix](screenshots/the-blue-box/matrix.png)

- **Sources:** the same 21 as Too-Five-Nine: noise, random, Pulse, Env A–D, Velocity, Aftertouch, Quad sums, Slide and Note Pitch.
- **Destinations:** Mod Freq, FM Index, Breeze, Tilt, Formant, Pitch, Brothers Freq, Breadth, Quality, LPG Strike, LPG Decay, LPG Level, Pan, Echo Pitch, Echo Time, Echo Fdbk, Verb Size and Verb Decay.
- **Pins:** each pin is a depth from −100 to +100 % and can be automated from the host. The matrix can be hidden.

With the matrix hidden, the window ends just below the display:

![The Blue Box with the matrix hidden](screenshots/the-blue-box/panel_collapsed.png)

### Settings, tuning, presets and MIDI learn

<img src="screenshots/the-blue-box/panel_settings.png" width="24%" alt="Settings panel"> <img src="screenshots/the-blue-box/panel_learn.png" width="74%" alt="MIDI learn mode">

- **Settings:** Voices, Render, MPE and oversampling (1×, 2×, 4× or 8×).
- **Microtonal tuning:** Scala `.scl` and `.kbm` files, and Key Follow.
- **Presets:**
  - Eight factory presets: Init, Undertone Pluck, Uncertain Formants, Brothers Drone, Tangled FM, Expressive MPE, Sync Sequence and Spiral Echo.
  - User presets are `.bluebox` files.
  - The **dice** rolls a fresh, playable patch.
- **MIDI learn** for any control.
- **Header:** Pan Spread, Level and Zoom (50–150 %).
- **OLED display.**
- **Mangrover:** sessions and presets from the pre-release Mangrover builds open in The Blue Box.

---

## Credits

<img src="screenshots/too-five-nine/panel_credits.png" width="49%" alt="Too-Five-Nine credits"> <img src="screenshots/the-blue-box/panel_credits.png" width="49%" alt="The Blue Box credits">

Created, designed and developed by **ZuikoMedia** (Steven Crichton). Built with JUCE. Full credits, licences and trademark notices are in each manual and under **View Credits** in each product.

Too-Five-Nine and The Blue Box are independent products. They are not affiliated with, sponsored by or endorsed by Buchla USA, Whimsical Raps (Mannequins), Make Noise, Mutable Instruments, Roland or any other maker named here. Those names are used only to describe what inspired the products. MSFG Host's hardware maps imply no affiliation with or endorsement by the makers of the devices.
