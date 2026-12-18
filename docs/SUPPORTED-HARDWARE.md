# MSFG Host - Supported Hardware

MSFG Host ships with **474 hardware maps from 124 makers**. A hardware map tells MSFG Host which controls a synth, drum machine or effect responds to over MIDI, so any of them can be driven from the modulation matrix (destination **HW Synth**).

**How to use one:** open the Menu, choose the maker and then the device under *Hardware map*, set the MIDI channel the device listens on, and pick a MIDI out port. In the matrix, set a route's destination to **HW Synth**; the device's controls are listed as *Section > Control*.

| Message type | Maps using it |
|---|---|
| CC | 432 |
| 14-bit CC | 10 |
| NRPN | 30 |
| NRPN 7-bit | 27 |
| SysEx | 25 |

"Controls" is the number of parameters MSFG Host can drive on that device. "Source" shows whether the map was converted from the [MIDI Guide](https://midi.guide) database (CC BY-SA 4.0) or built by hand from the maker's own MIDI documentation ("Maker docs").

A machine-readable copy of this list is in [`supported-hardware.csv`](supported-hardware.csv).

## Makers

[1010music](#1010music) · [Abildgard](#abildgard) · [Access](#access) · [Akai](#akai) · [Alesis](#alesis) · [Animal Factory Amplification](#animal-factory-amplification) · [Antonus](#antonus) · [Arturia](#arturia) · [ASM](#asm) · [Audiothingies](#audiothingies) · [Bastl Instruments](#bastl-instruments) · [Beetlecrab.audio](#beetlecrabaudio) · [Behringer](#behringer) · [Black Corporation](#black-corporation) · [BOSS](#boss) · [Bradshaw Instruments](#bradshaw-instruments) · [Buchla](#buchla) · [Chase Bliss](#chase-bliss) · [Cheetah](#cheetah) · [Clavia](#clavia) · [Conductive Labs](#conductive-labs) · [Critter & Guitari](#critter--guitari) · [Cyma](#cyma) · [Darkglass](#darkglass) · [Dave Smith Instruments](#dave-smith-instruments) · [discoDSP](#discodsp) · [Dreadbox](#dreadbox) · [E-MU](#e-mu) · [Elektron](#elektron) · [Empress](#empress) · [Endorphin.es](#endorphines) · [Enjoy Electronics](#enjoy-electronics) · [Ensoniq](#ensoniq) · [Eowave](#eowave) · [Erica Synths](#erica-synths) · [Eventide](#eventide) · [Expert Sleepers](#expert-sleepers) · [Expressive E](#expressive-e) · [Flame](#flame) · [Fred's Lab](#freds-lab) · [GEM](#gem) · [GFI System](#gfi-system) · [Gotharman](#gotharman) · [Groove Synthesis](#groove-synthesis) · [Grp Synthesizer](#grp-synthesizer) · [GS Music](#gs-music) · [Haken Audio](#haken-audio) · [HeadRush](#headrush) · [Hologram](#hologram) · [IK Multimedia](#ik-multimedia) · [Jomox](#jomox) · [Kawai](#kawai) · [Kemper](#kemper) · [Kinotone](#kinotone) · [Knobula](#knobula) · [Kodamo](#kodamo) · [Korg](#korg) · [Kurzweil](#kurzweil) · [L.L. Electronics](#ll-electronics) · [Line 6](#line-6) · [LPZW](#lpzw) · [LZX Industries](#lzx-industries) · [M-VAVE](#m-vave) · [Manikin Electronic](#manikin-electronic) · [MeeBlip](#meeblip) · [Melbourne Instruments](#melbourne-instruments) · [Meris](#meris) · [MFB](#mfb) · [MIDI Association](#midi-association) · [Modal Electronics](#modal-electronics) · [Modbap](#modbap) · [Modor](#modor) · [Mooer](#mooer) · [Moog](#moog) · [Morphor](#morphor) · [Mutable Instruments](#mutable-instruments) · [Neural DSP](#neural-dsp) · [Neuzeit Instruments](#neuzeit-instruments) · [Nonlinear Labs](#nonlinear-labs) · [Norand](#norand) · [Novation](#novation) · [NUX](#nux) · [Oberheim](#oberheim) · [OTO Machines FX](#oto-machines-fx) · [OXI](#oxi) · [Pioneer DJ](#pioneer-dj) · [Plinky](#plinky) · [Polyend](#polyend) · [PreenFM](#preenfm) · [PWM](#pwm) · [Red Panda](#red-panda) · [RED Sound](#red-sound) · [Reliq Instruments](#reliq-instruments) · [Roland](#roland) · [Schmidt](#schmidt) · [Sequential](#sequential) · [Sherman](#sherman) · [SIEL](#siel) · [Sleepy Circuits](#sleepy-circuits) · [Sonicware](#sonicware) · [Squarp Instruments](#squarp-instruments) · [Strymon](#strymon) · [Studio Electronics](#studio-electronics) · [Studiologic](#studiologic) · [Suonobuono](#suonobuono) · [Supercritical](#supercritical) · [Syntecno](#syntecno) · [Synthstrom](#synthstrom) · [Tasty Chips](#tasty-chips) · [TC Electronic](#tc-electronic) · [TC Helicon](#tc-helicon) · [Teenage Engineering](#teenage-engineering) · [Torso Electronics](#torso-electronics) · [Tubbutec](#tubbutec) · [Twisted Electrons](#twisted-electrons) · [uCApps](#ucapps) · [UDO Audio](#udo-audio) · [Underscores](#underscores) · [Universal Audio](#universal-audio) · [Vermona](#vermona) · [VONGON](#vongon) · [Waldorf](#waldorf) · [Yamaha](#yamaha) · [Zoom](#zoom)


## 1010music

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| bento | 206 | CC | 1 | MIDI Guide |
| nanobox tangerine | 72 | CC | 1 | MIDI Guide |

## Abildgard

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Droid-3 | 31 | CC | 1 | MIDI Guide |

## Access

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Virus A / B / C | 90 | CC | 1 | MIDI Guide |
| Virus TI | 99 | CC | 1 | MIDI Guide |

## Akai

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| S2000 | 30 | SysEx | 1 | Maker docs |

## Alesis

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Andromeda A6 | 106 | SysEx | 1 | Maker docs |
| QuadraSynth | 148 | SysEx | 1 | Maker docs |

## Animal Factory Amplification

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Dirty Mirror | 10 | CC | 1 | MIDI Guide |
| Godeater+ | 7 | CC | 1 | MIDI Guide |

## Antonus

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| 2600 Original Size | 17 | CC | 1 | MIDI Guide |

## Arturia

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| MatrixBrute | 77 | CC | 1 | MIDI Guide |
| MicroFreak | 21 | CC | 1 | MIDI Guide |
| MiniFreak | 40 | CC | 1 | Maker docs |
| PolyBrute | 66 | CC | 1 | MIDI Guide |
| PolyBrute 12 | 74 | CC | 1 | MIDI Guide |

## ASM

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Hydrasynth | 107 | CC | 1 | MIDI Guide |
| Leviasynth | 107 | CC | 1 | MIDI Guide |

## Audiothingies

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Doctor A | 20 | CC | 1 | MIDI Guide |
| Micromonsta | 76 | CC | 1 | MIDI Guide |
| Micromonsta 2 | 62 | CC | 1 | MIDI Guide |

## Bastl Instruments

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Kastle 2 Alchemist | 20 | CC | 1 | MIDI Guide |
| Kastle 2 FX Wizard | 16 | CC | 1 | MIDI Guide |
| Kastle 2 Wave Bard | 19 | CC | 1 | MIDI Guide |
| Thyme+ | 91 | CC | 1 | MIDI Guide |

## Beetlecrab.audio

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Tempera | 102 | CC | 1 | MIDI Guide |
| Vector | 47 | CC | 1 | MIDI Guide |

## Behringer

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| DeepMind 12 | 93 | NRPN | 1 | Maker docs |
| JT-4000M Micro | 31 | CC | 1 | MIDI Guide |
| LM Drum (LinnDrum clone) | 17 | CC | 10 | MIDI Guide |
| Pro VS Mini (Prophet VS clone) | 35 | CC | 1 | MIDI Guide |
| Pro-800 (Prophet-600 clone) | 62 | CC | 1 | MIDI Guide |
| TD-3 / TD-3-MO (TB-303 clone) | 2 | CC | 1 | MIDI Guide |
| UB-Xa (OB-Xa clone) | 29 | NRPN | 1 | Maker docs |

## Black Corporation

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Deckard's Dream | 78 | CC | 1 | MIDI Guide |
| Deckard's Dream MK2 | 78 | CC | 1 | MIDI Guide |

## BOSS

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| GM-800 | 19 | CC | 1 | MIDI Guide |
| KATANA-Artist MkII | 11 | CC | 1 | MIDI Guide |
| KATANA-Artist MkII Head | 11 | CC | 1 | MIDI Guide |
| KATANA-Head MkII | 11 | CC | 1 | MIDI Guide |

## Bradshaw Instruments

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Drumkid | 16 | CC | 1 | MIDI Guide |

## Buchla

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| 208C / 208MIDI - Ch 1 Keyboard | 6 | CC | 1 | Maker docs |
| 208C / 208MIDI - Ch 10 Bus C Pressure + Pulser | 1 | CC | 10 | Maker docs |
| 208C / 208MIDI - Ch 2 Complex Osc | 6 | CC | 2 | Maker docs |
| 208C / 208MIDI - Ch 3 Modulation Osc | 4 | CC | 3 | Maker docs |
| 208C / 208MIDI - Ch 6 Complex Osc + EG | 5 | CC | 6 | Maker docs |
| 208C / 208MIDI - Ch 7 Modulation Osc + Pulser | 3 | CC | 7 | Maker docs |
| 208C / 208MIDI - Ch 8 Complex Osc + Pulser | 6 | CC | 8 | Maker docs |
| 208C / 208MIDI - Ch 9 Modulation Osc + EG | 2 | CC | 9 | Maker docs |

## Chase Bliss

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Billy Strings Wombtone | 12 | CC | 1 | MIDI Guide |
| Bliss Factory | 12 | CC | 1 | MIDI Guide |
| blooper | 26 | CC | 1 | MIDI Guide |
| Brothers | 12 | CC | 1 | MIDI Guide |
| Brothers AM | 29 | CC | 1 | MIDI Guide |
| CHOMPI TAPE | 8 | CC | 1 | MIDI Guide |
| CHOMPI TEMPO | 8 | CC | 1 | MIDI Guide |
| Clean | 41 | CC | 1 | MIDI Guide |
| Condor | 12 | CC | 1 | MIDI Guide |
| CXM 1978 | 17 | CC | 1 | MIDI Guide |
| Dark World | 12 | CC | 1 | MIDI Guide |
| Generation Loss | 13 | CC | 1 | MIDI Guide |
| Generation Loss MKII | 40 | CC | 1 | MIDI Guide |
| Gravitas | 12 | CC | 1 | MIDI Guide |
| Habit | 17 | CC | 1 | MIDI Guide |
| Lossy | 41 | CC | 1 | MIDI Guide |
| Lost and Found | 49 | CC | 1 | MIDI Guide |
| MOOD | 12 | CC | 1 | MIDI Guide |
| MOOD MKII | 46 | CC | 1 | MIDI Guide |
| Onward | 49 | CC | 1 | MIDI Guide |
| Preamp MKII | 13 | CC | 1 | MIDI Guide |
| Reverse Mode C | 41 | CC | 1 | MIDI Guide |
| Spectre | 12 | CC | 1 | MIDI Guide |
| Thermae | 16 | CC | 1 | MIDI Guide |
| Tonal Recall | 12 | CC | 1 | MIDI Guide |
| Wombtone MKII | 12 | CC | 1 | MIDI Guide |

## Cheetah

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| MS6 | 60 | CC | 1 | Maker docs |

## Clavia

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Drum 2 | 35 | CC | 1 | MIDI Guide |
| Drum 3P | 34 | CC | 1 | MIDI Guide |
| Lead (Rack) 2X | 42 | CC | 1 | MIDI Guide |
| Lead 4 (Lead 4R) | 90 | CC | 1 | MIDI Guide |
| Lead A1 | 57 | CC | 1 | MIDI Guide |
| Nord Lead | 41 | CC | 1 | MIDI Guide |
| Piano 5 | 65 | CC | 1 | MIDI Guide |
| Stage 3 | 109 | CC | 1 | MIDI Guide |
| Stage 4 | 143 | CC, NRPN 7-bit | 1 | MIDI Guide |
| Wave 2 | 83 | CC | 1 | MIDI Guide |

## Conductive Labs

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| The NDLR | 41 | CC | 1 | MIDI Guide |

## Critter & Guitari

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Organelle M | 7 | CC | 1 | MIDI Guide |
| Organelle S2 | 7 | CC | 1 | MIDI Guide |

## Cyma

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| ALT | 5 | CC | 1 | MIDI Guide |

## Darkglass

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Anagram | 28 | CC | 1 | MIDI Guide |

## Dave Smith Instruments

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Evolver (desktop) | 99 | SysEx | 1 | Maker docs |
| Mono Evolver (keyboard) | 99 | SysEx | 1 | Maker docs |
| Mopho x4 | 43 | CC | 1 | MIDI Guide |
| Poly Evolver | 99 | SysEx | 1 | Maker docs |
| Pro 2 | 214 | NRPN | 1 | Maker docs |
| Prophet X (Prophet XL) | 86 | CC | 1 | MIDI Guide |
| Tetra | 87 | NRPN | 1 | Maker docs |

## discoDSP

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Corona | 88 | CC | 1 | MIDI Guide |
| Discovery | 55 | CC | 1 | MIDI Guide |
| Discovery Pro | 82 | CC | 1 | MIDI Guide |
| OB-Xd 2 | 74 | CC | 1 | MIDI Guide |
| OB-Xd 3 | 81 | CC | 1 | MIDI Guide |

## Dreadbox

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Artemis | 83 | CC | 1 | MIDI Guide |
| Murmux V3 Adept Edition | 51 | CC | 1 | MIDI Guide |
| Nymphes | 82 | CC | 1 | MIDI Guide |
| Telepathy | 49 | CC | 1 | MIDI Guide |
| Typhon | 98 | CC | 1 | MIDI Guide |

## E-MU

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| MP-7 Command Station | 22 | CC | 1 | MIDI Guide |

## Elektron

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Analog Four (MKI) | 32 | CC | 1 | MIDI Guide |
| Analog Four MKII / Analog Keys | 160 | NRPN, NRPN 7-bit | 1 | MIDI Guide |
| Analog Heat (MKI) | 42 | NRPN | 1 | MIDI Guide |
| Analog Heat MKII / +FX | 109 | NRPN, NRPN 7-bit | 1 | MIDI Guide |
| Analog Rytm MKII | 99 | NRPN 7-bit | 1 | MIDI Guide |
| Digitakt | 56 | CC, NRPN 7-bit | 1 | MIDI Guide |
| Digitakt II | 123 | CC, NRPN, NRPN 7-bit | 1 | MIDI Guide |
| Digitone | 99 | NRPN 7-bit | 1 | MIDI Guide |
| Digitone II | 235 | CC, NRPN, NRPN 7-bit | 1 | MIDI Guide |
| Machinedrum | 416 | CC | 1 | MIDI Guide |
| Model:Cycles | 30 | CC | 1 | MIDI Guide |
| Model:Samples | 29 | CC | 1 | MIDI Guide |
| Monomachine | 60 | CC | 1 | MIDI Guide |
| Octatrack MKI / MKII | 41 | CC | 1 | MIDI Guide |
| Syntakt | 97 | CC, NRPN, NRPN 7-bit | 1 | MIDI Guide |
| Tonverk | 96 | CC, NRPN | 1 | MIDI Guide |

## Empress

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Echosystem | 30 | CC | 1 | MIDI Guide |
| Reverb | 14 | CC | 1 | MIDI Guide |

## Endorphin.es

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Evil Pet | 39 | CC | 1 | MIDI Guide |

## Enjoy Electronics

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| The GodFather | 66 | CC | 1 | MIDI Guide |

## Ensoniq

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| ASR-X Pro | 16 | CC | 1 | MIDI Guide |

## Eowave

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Quadrantid Swarm | 7 | CC | 1 | MIDI Guide |

## Erica Synths

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Echolocator | 13 | CC | 1 | MIDI Guide |
| LXR-02 | 121 | CC | 1 | MIDI Guide |
| Nightverb | 10 | CC | 1 | MIDI Guide |
| PĒRKONS HD-01 | 44 | CC | 1 | MIDI Guide |

## Eventide

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Blackhole | 15 | CC | 1 | Maker docs |
| MicroPitch Delay | 16 | CC | 1 | Maker docs |
| Riptide | 14 | CC | 1 | Maker docs |
| TriceraChorus | 5 | CC | 1 | Maker docs |
| UltraTap | 15 | CC | 1 | Maker docs |

## Expert Sleepers

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| FH-2 | 112 | CC | 1 | MIDI Guide |

## Expressive E

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Osmose | 20 | CC | 1 | MIDI Guide |

## Flame

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Curves | 27 | CC | 1 | MIDI Guide |
| Mäander | 33 | CC | 1 | MIDI Guide |

## Fred's Lab

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Buzzzy! | 28 | CC | 1 | MIDI Guide |
| Manatee | 87 | CC | 1 | MIDI Guide |
| Tooro | 79 | CC | 1 | MIDI Guide |

## GEM

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| rp-x | 20 | CC | 1 | MIDI Guide |

## GFI System

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Specular Tempus | 12 | CC | 15 | Maker docs |

## Gotharman

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Spazedrum Black | 67 | CC | 1 | MIDI Guide |

## Groove Synthesis

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| 3rd Wave 24K | 101 | CC | 1 | MIDI Guide |
| 3rd Wave 24M | 85 | CC | 1 | MIDI Guide |
| 3rd Wave 8M | 47 | CC | 1 | MIDI Guide |

## Grp Synthesizer

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Vintage Genesi | 7 | CC | 1 | MIDI Guide |

## GS Music

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Bree6 | 46 | CC | 1 | MIDI Guide |
| e7 | 88 | CC | 1 | MIDI Guide |

## Haken Audio

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Slim Continuum | 30 | CC | 1 | MIDI Guide |

## HeadRush

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Gigboard | 26 | CC | 1 | MIDI Guide |
| MX5 | 25 | CC | 1 | MIDI Guide |
| Pedalboard | 34 | CC | 1 | MIDI Guide |
| Prime | 37 | CC | 1 | MIDI Guide |

## Hologram

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Chroma Console | 32 | CC | 1 | MIDI Guide |
| Microcosm | 33 | CC | 1 | MIDI Guide |

## IK Multimedia

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| ToneX One+ | 91 | CC | 1 | MIDI Guide |
| ToneX Pedal | 38 | CC | 1 | MIDI Guide |
| UNO Drum | 69 | CC | 1 | MIDI Guide |
| UNO Synth | 67 | CC | 1 | MIDI Guide |
| UNO Synth PRO X | 104 | CC | 1 | MIDI Guide |

## Jomox

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Airbase 99 | 57 | CC | 1 | MIDI Guide |
| Alpha Base | 145 | CC | 1 | MIDI Guide |
| MBase 11 | 16 | CC | 1 | MIDI Guide |

## Kawai

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| K5000S & K5000R | 29 | CC, NRPN | 1 | MIDI Guide |

## Kemper

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| PROFILER Player | 77 | CC, NRPN | 1 | MIDI Guide |
| PROFILER PowerHead | 77 | CC, NRPN | 1 | MIDI Guide |
| PROFILER PowerRack | 77 | CC, NRPN | 1 | MIDI Guide |
| PROFILER Stage | 77 | CC, NRPN | 1 | MIDI Guide |

## Kinotone

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Ghosts | 24 | CC | 1 | MIDI Guide |
| Ribbons | 47 | CC | 1 | MIDI Guide |
| Sparks | 54 | CC | 1 | MIDI Guide |

## Knobula

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Pianophonic | 10 | CC | 1 | MIDI Guide |

## Kodamo

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| EssenceFM | 25 | CC | 1 | MIDI Guide |
| MASK1EX | 75 | CC | 1 | MIDI Guide |

## Korg

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| drumlogue | 66 | CC, 14-bit CC | 1 | MIDI Guide |
| electribe 2 (EMX 2) | 18 | CC | 1 | MIDI Guide |
| Electribe ER-1 | 17 | NRPN 7-bit | 1 | MIDI Guide |
| Electribe ES-1 | 98 | NRPN 7-bit | 1 | MIDI Guide |
| EMX-1 | 180 | CC, NRPN, NRPN 7-bit | 1 | MIDI Guide |
| M3 | 72 | CC | 1 | MIDI Guide |
| microKORG | 40 | CC | 1 | MIDI Guide |
| microKORG2 | 73 | CC | 1 | MIDI Guide |
| minilogue | 39 | CC | 1 | MIDI Guide |
| minilogue xd | 48 | CC | 1 | Maker docs |
| monologue | 22 | CC | 1 | MIDI Guide |
| MS2000 | 41 | CC | 1 | MIDI Guide |
| multi-poly | 9 | CC | 1 | MIDI Guide |
| NTS-1 | 29 | CC | 1 | MIDI Guide |
| NTS-3 kaoss pad | 35 | CC | 1 | MIDI Guide |
| opsix | 39 | CC | 1 | MIDI Guide |
| phase8 | 22 | CC | 1 | MIDI Guide |
| prologue | 52 | CC | 1 | MIDI Guide |
| R3 | 124 | CC, NRPN 7-bit | 1 | MIDI Guide |
| RADIAS | 171 | CC, NRPN 7-bit | 1 | MIDI Guide |
| TRITON | 50 | CC, NRPN 7-bit | 1 | MIDI Guide |
| volca bass | 12 | CC | 1 | MIDI Guide |
| volca beats | 20 | CC | 10 | MIDI Guide |
| volca drum | 31 | CC | 1 | MIDI Guide |
| volca fm | 11 | CC | 1 | MIDI Guide |
| volca keys | 16 | CC | 1 | MIDI Guide |
| volca kick | 10 | CC | 1 | MIDI Guide |
| volca nubass | 11 | CC | 1 | MIDI Guide |
| volca sample | 11 | CC | 1 | MIDI Guide |
| Wavestate | 9 | CC | 1 | MIDI Guide |
| Wavestate SE | 50 | CC | 1 | MIDI Guide |
| Wavestation | 37 | SysEx | 1 | Maker docs |

## Kurzweil

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| K2000 V3 | 87 | CC | 1 | MIDI Guide |
| K2661 | 25 | CC | 1 | MIDI Guide |

## L.L. Electronics

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| RozzBox One V2 | 75 | CC | 1 | MIDI Guide |

## Line 6

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| DL4 MkII Delay Modeler | 22 | CC | 1 | MIDI Guide |
| Helix Floor | 33 | CC | 1 | MIDI Guide |
| Helix LT | 33 | CC | 1 | MIDI Guide |
| Helix Rack | 33 | CC | 1 | MIDI Guide |
| HX Effects | 25 | CC | 1 | MIDI Guide |
| HX Stomp | 24 | CC | 1 | MIDI Guide |
| HX Stomp XL | 27 | CC | 1 | MIDI Guide |
| POD Go | 19 | CC | 1 | MIDI Guide |

## LPZW

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Tram8 | 8 | CC | 1 | MIDI Guide |

## LZX Industries

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Videomancer | 12 | CC | 1 | MIDI Guide |

## M-VAVE

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| FM1 Community | 13 | CC | 1 | MIDI Guide |

## Manikin Electronic

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Memotron m2d | 6 | CC | 1 | MIDI Guide |
| Memotron m2k | 6 | CC | 1 | MIDI Guide |

## MeeBlip

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| geode | 17 | CC | 1 | MIDI Guide |
| triode | 21 | CC | 1 | MIDI Guide |

## Melbourne Instruments

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Delia | 61 | CC | 1 | MIDI Guide |
| Nina | 35 | CC | 1 | MIDI Guide |

## Meris

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| LVX | 106 | CC | 1 | MIDI Guide |
| Mercury7 | 16 | CC | 1 | MIDI Guide |
| Ottobit Jr | 18 | CC | 1 | MIDI Guide |
| Polymoon | 20 | CC | 1 | MIDI Guide |

## MFB

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Synth II | 34 | CC | 1 | MIDI Guide |
| Tanzbar 1 | 63 | CC | 1 | MIDI Guide |
| Tanzbar 2 | 30 | CC | 1 | MIDI Guide |
| Tanzbar Lite | 25 | CC | 1 | MIDI Guide |
| Tanzmaus | 33 | CC | 1 | MIDI Guide |

## MIDI Association

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Generic MIDI 1.0 | 40 | CC, 14-bit CC | 1 | MIDI Guide |

## Modal Electronics

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| ARGON8M | 104 | CC | 1 | MIDI Guide |
| CARBON8 | 107 | CC | 1 | MIDI Guide |
| COBALT5S | 95 | CC | 1 | MIDI Guide |
| COBALT8 | 104 | CC | 1 | MIDI Guide |
| Craft | 47 | CC | 1 | MIDI Guide |
| CRAFTsynth 2.0 | 69 | CC | 1 | MIDI Guide |
| Skulpt | 95 | CC | 1 | MIDI Guide |

## Modbap

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Trinity | 14 | CC | 1 | MIDI Guide |

## Modor

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| NF-1 | 104 | CC | 1 | MIDI Guide |

## Mooer

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| GE300 | 7 | CC | 1 | MIDI Guide |
| GE300 Lite | 7 | CC | 1 | MIDI Guide |

## Moog

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Grandmother | 22 | CC | 1 | MIDI Guide |
| Matriarch | 34 | CC | 1 | MIDI Guide |
| Messenger | 53 | CC, 14-bit CC | 1 | MIDI Guide |
| Minimoog Voyager | 46 | CC, 14-bit CC | 1 | MIDI Guide |
| Minitaur | 40 | CC, 14-bit CC | 1 | MIDI Guide |
| Mother-32 | 7 | CC | 1 | MIDI Guide |
| Muse | 102 | CC | 1 | MIDI Guide |
| One | 329 | NRPN | 1 | MIDI Guide |
| Sirin | 37 | CC | 1 | MIDI Guide |
| Sub Phatty | 70 | CC | 1 | MIDI Guide |
| Subharmonicon | 11 | CC, 14-bit CC | 1 | MIDI Guide |
| Subsequent 25 | 59 | CC, 14-bit CC | 1 | MIDI Guide |
| Subsequent 37 / Sub 37 | 69 | CC, 14-bit CC | 1 | Maker docs |

## Morphor

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| ECHON 6 | 91 | CC | 1 | MIDI Guide |

## Mutable Instruments

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Ambika | 60 | CC | 1 | MIDI Guide |
| Shruthi | 37 | CC | 1 | MIDI Guide |
| Yarns | 33 | CC | 1 | MIDI Guide |
| Yarns Loom | 65 | CC | 1 | MIDI Guide |

## Neural DSP

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Nano Cortex | 11 | CC | 1 | MIDI Guide |
| Quad Cortex | 29 | CC | 1 | MIDI Guide |

## Neuzeit Instruments

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Drop | 54 | CC | 1 | MIDI Guide |
| Warp | 115 | CC | 1 | MIDI Guide |

## Nonlinear Labs

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| C15 | 7 | CC | 1 | MIDI Guide |

## Norand

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Mono | 29 | CC | 1 | MIDI Guide |

## Novation

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Bass Station II | 77 | CC, 14-bit CC, NRPN 7-bit | 1 | Maker docs |
| Bass Station Rack | 16 | CC | 1 | MIDI Guide |
| Circuit | 298 | CC, NRPN 7-bit | 1 | MIDI Guide |
| Circuit Mono Station | 74 | CC | 1 | MIDI Guide |
| Circuit Rhythm | 50 | CC | 1 | MIDI Guide |
| MiniNova | 124 | CC, NRPN 7-bit | 1 | MIDI Guide |
| Nova | 110 | CC | 1 | MIDI Guide |
| Peak | 74 | CC | 1 | MIDI Guide |
| Summit | 74 | CC | 1 | MIDI Guide |
| UltraNova | 124 | CC, NRPN 7-bit | 1 | Maker docs |

## NUX

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Tape Echo NDD-7 | 16 | CC | 1 | MIDI Guide |

## Oberheim

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Matrix-1000 | 67 | SysEx | 1 | Maker docs |
| Matrix-12 | 186 | CC, SysEx | 1 | Maker docs |
| OB-6 | 81 | NRPN | 1 | Maker docs |
| OB-X8 | 78 | CC | 1 | MIDI Guide |
| TEO-5 | 79 | CC | 1 | MIDI Guide |
| Xpander | 186 | CC, SysEx | 1 | Maker docs |

## OTO Machines FX

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| BAM | 12 | CC | 1 | MIDI Guide |
| BIM | 20 | CC | 1 | MIDI Guide |
| BISCUIT | 25 | CC | 1 | MIDI Guide |
| BOUM | 13 | CC | 1 | MIDI Guide |

## OXI

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Coral | 27 | CC | 1 | MIDI Guide |

## Pioneer DJ

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Toraiz AS-1 | 90 | NRPN | 1 | Maker docs |
| Toraiz SP-16 | 33 | CC | 1 | Maker docs |

## Plinky

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Plinky | 65 | CC | 1 | MIDI Guide |
| Plinky 12 | 70 | CC | 1 | MIDI Guide |

## Polyend

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Synth | 101 | CC | 1 | MIDI Guide |
| Tracker | 32 | CC | 1 | MIDI Guide |
| Tracker Mini | 78 | CC | 1 | MIDI Guide |

## PreenFM

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| PreenFM2 (PreenFM3) | 77 | CC, NRPN, NRPN 7-bit | 1 | MIDI Guide |

## PWM

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Mantis | 87 | CC, NRPN 7-bit | 1 | MIDI Guide |

## Red Panda

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Particle | 33 | CC | 1 | MIDI Guide |
| Raster | 17 | CC | 1 | MIDI Guide |

## RED Sound

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| eleVAta | 51 | CC | 1 | MIDI Guide |

## Reliq Instruments

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Reliq | 47 | CC | 1 | MIDI Guide |

## Roland

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Alpha Juno / MKS-50 | 36 | SysEx | 1 | Maker docs |
| D-50 / D-550 | 204 | SysEx | 1 | Maker docs |
| JD-08 (Boutique) | 75 | CC | 1 | MIDI Guide |
| JD-800 | 190 | SysEx | 1 | Maker docs |
| JD-990 | 220 | SysEx | 1 | Maker docs |
| JD-XA | 78 | CC, NRPN | 1 | MIDI Guide |
| JD-Xi | 266 | CC, NRPN 7-bit | 1 | MIDI Guide |
| JP-08 (Boutique) | 46 | CC | 1 | MIDI Guide |
| JP-8000 / JP-8080 | 23 | CC | 1 | Maker docs |
| JU-06 (Boutique) | 33 | CC | 1 | MIDI Guide |
| JU-06A (Boutique) | 38 | CC | 1 | MIDI Guide |
| Juno-106 | 16 | SysEx | 1 | Maker docs |
| Jupiter-6 Tauntek Upgrade | 63 | CC | 1 | MIDI Guide |
| Jupiter-X (Jupiter-Xm) | 21 | CC | 1 | MIDI Guide |
| JV-1010 | 24 | CC | 1 | MIDI Guide |
| JV-1080 | 194 | SysEx | 1 | Maker docs |
| JX-03 (Boutique) | 41 | CC | 1 | MIDI Guide |
| JX-08 (Boutique) | 46 | CC | 1 | MIDI Guide |
| JX-8P | 44 | SysEx | 1 | Maker docs |
| MC-101 | 25 | CC | 1 | MIDI Guide |
| MC-2oh2 | 43 | CC | 1 | MIDI Guide |
| MC-303 | 14 | CC, NRPN 7-bit | 1 | Maker docs |
| MC-505 | 14 | CC | 1 | Maker docs |
| MC-707 GROOVEBOX | 25 | CC | 1 | Maker docs |
| MC-808 | 42 | CC | 1 | MIDI Guide |
| MC-909 | 50 | CC | 1 | MIDI Guide |
| MKS-80 Super Jupiter | 96 | SysEx | 1 | Maker docs |
| MX-1 | 55 | CC | 1 | MIDI Guide |
| P-6 | 40 | CC | 1 | MIDI Guide |
| S-1 Tweak Synth | 53 | CC | 1 | Maker docs |
| SE-02 | 58 | CC | 1 | Maker docs |
| SH-01A (Boutique) | 41 | CC | 1 | MIDI Guide |
| SH-4d | 32 | CC | 1 | Maker docs |
| Sound Canvas SD-50 | 28 | CC | 1 | MIDI Guide |
| SP-404MKII | 17 | CC | 1 | MIDI Guide |
| System-1 (System-1M) | 56 | CC | 1 | MIDI Guide |
| SYSTEM-8 | 75 | CC | 1 | MIDI Guide |
| TB-03 (Boutique) | 10 | CC | 1 | MIDI Guide |
| TB-3 | 13 | CC | 1 | MIDI Guide |
| TR-06 (Boutique) | 43 | CC | 10 | MIDI Guide |
| TR-08 (Boutique) | 38 | CC | 10 | MIDI Guide |
| TR-09 (Boutique) | 39 | CC | 10 | MIDI Guide |
| TR-1000 | 66 | CC | 1 | Maker docs |
| TR-6S | 34 | CC | 1 | MIDI Guide |
| TR-8 | 50 | CC | 1 | MIDI Guide |
| TR-8S | 55 | CC | 1 | MIDI Guide |
| VERSELAB MV-1 | 25 | CC | 1 | MIDI Guide |
| VP-03 (Boutique) | 30 | CC | 1 | MIDI Guide |
| XV-5050 | 33 | CC | 1 | MIDI Guide |

## Schmidt

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Synthesizer | 168 | CC, NRPN, NRPN 7-bit | 1 | MIDI Guide |

## Sequential

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Fourm | 73 | CC | 1 | MIDI Guide |
| Pro 3 | 87 | CC | 1 | MIDI Guide |
| Prophet '08 | 83 | NRPN | 1 | Maker docs |
| Prophet 12 | 192 | NRPN | 1 | Maker docs |
| Prophet Rev2 | 63 | CC | 1 | MIDI Guide |
| Prophet-5 (Rev 4) | 54 | NRPN | 1 | Maker docs |
| Prophet-6 | 80 | NRPN | 1 | Maker docs |
| Take 5 | 75 | CC | 1 | MIDI Guide |
| Trigon-6 | 84 | NRPN | 1 | Maker docs |

## Sherman

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Filterbank | 10 | CC | 1 | MIDI Guide |

## SIEL

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| DK 80 | 47 | CC | 1 | MIDI Guide |

## Sleepy Circuits

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Hypno | 49 | CC | 1 | MIDI Guide |

## Sonicware

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| CyDrums | 121 | CC | 1 | MIDI Guide |
| deconstruct MINIMAL | 46 | CC | 1 | MIDI Guide |
| ELZ_1 play V2 | 140 | CC | 1 | MIDI Guide |
| LIVEN 8bit warps | 37 | CC | 1 | MIDI Guide |
| LIVEN Ambient Ø | 45 | CC | 1 | MIDI Guide |
| LIVEN BASS&BEAT | 47 | CC | 1 | MIDI Guide |
| LIVEN Evoke | 61 | CC | 1 | MIDI Guide |
| LIVEN Lofi-12 | 43 | CC | 1 | MIDI Guide |
| LIVEN Lofi-6 | 43 | CC | 1 | MIDI Guide |
| LIVEN MEGA SYNTHESIS | 26 | CC | 1 | MIDI Guide |
| LIVEN XFM | 43 | CC | 1 | MIDI Guide |
| Lofi-12 XT | 100 | CC | 1 | MIDI Guide |
| SmplTrek | 33 | CC | 1 | MIDI Guide |

## Squarp Instruments

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Rample | 72 | CC | 1 | MIDI Guide |

## Strymon

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| BigSky | 60 | CC | 1 | MIDI Guide |
| BigSky MX | 116 | CC | 1 | Maker docs |
| blueSky V2 | 12 | CC | 1 | Maker docs |
| Brigadier | 12 | CC | 1 | Maker docs |
| Cloudburst | 13 | CC | 1 | Maker docs |
| Compadre | 9 | CC | 1 | Maker docs |
| Deco | 21 | CC | 1 | MIDI Guide |
| DIG V2 | 19 | CC | 1 | Maker docs |
| El Capistan V2 | 21 | CC | 1 | Maker docs |
| Flint V2 | 21 | CC | 1 | Maker docs |
| Iridium | 17 | CC | 1 | Maker docs |
| Lex V2 | 18 | CC | 1 | Maker docs |
| Mobius | 70 | CC | 1 | Maker docs |
| NightSky | 49 | CC | 1 | MIDI Guide |
| Riverside | 15 | CC | 1 | Maker docs |
| Sunset | 17 | CC | 1 | Maker docs |
| TimeLine | 60 | CC | 1 | MIDI Guide |
| Ultraviolet | 10 | CC | 1 | Maker docs |
| Volante | 52 | CC | 1 | MIDI Guide |
| Zelzah | 20 | CC | 1 | Maker docs |

## Studio Electronics

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| ATC-1 | 34 | CC | 1 | MIDI Guide |
| SE-1X | 50 | CC | 1 | MIDI Guide |

## Studiologic

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Sledge | 66 | CC | 1 | MIDI Guide |

## Suonobuono

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Polyvera | 117 | CC, 14-bit CC, NRPN 7-bit | 1 | Maker docs |

## Supercritical

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Redshift 6 | 108 | CC, NRPN, NRPN 7-bit | 1 | MIDI Guide |

## Syntecno

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| TeeBee Mark 1 | 5 | CC | 1 | MIDI Guide |

## Synthstrom

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Deluge | 90 | CC | 1 | MIDI Guide |

## Tasty Chips

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| GR-1 | 36 | CC | 1 | MIDI Guide |
| GR-Mega | 119 | CC, NRPN | 1 | MIDI Guide |

## TC Electronic

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| D-TWO | 43 | CC | 1 | MIDI Guide |

## TC Helicon

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| VoiceLive 3 | 26 | CC | 1 | MIDI Guide |
| VoiceLive Touch 2 | 71 | CC | 1 | MIDI Guide |

## Teenage Engineering

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| EP-133 K.O. II | 4 | CC | 1 | MIDI Guide |
| OP-1 | 4 | CC | 1 | Maker docs |
| OP-1 field | 33 | CC | 1 | MIDI Guide |
| OP-XY | 36 | CC | 1 | MIDI Guide |
| OP-Z | 28 | CC | 1 | MIDI Guide |
| TP-7 | 6 | CC | 1 | Maker docs |
| TX-6 | 30 | CC | 1 | Maker docs |

## Torso Electronics

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| S4 | 128 | CC | 1 | MIDI Guide |
| T1 | 14 | CC | 1 | MIDI Guide |

## Tubbutec

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Juno-66 | 25 | CC | 1 | MIDI Guide |

## Twisted Electrons

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| MEGAfm | 41 | CC | 1 | MIDI Guide |
| TherapSID | 58 | CC | 1 | MIDI Guide |
| TWISTfm | 80 | CC | 1 | MIDI Guide |

## uCApps

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| MIDIbox SID v2.0 | 81 | CC | 1 | MIDI Guide |

## UDO Audio

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Super 6 | 68 | CC | 1 | MIDI Guide |
| Super Gemini / Super 8 | 82 | CC | 1 | MIDI Guide |

## Underscores

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| _recurBOY_ | 24 | CC | 1 | MIDI Guide |

## Universal Audio

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| ANTI 1992 | 30 | CC | 1 | MIDI Guide |
| Dream '65 | 18 | CC | 1 | MIDI Guide |
| Ruby '63 | 18 | CC | 1 | MIDI Guide |
| Woodrow '55 | 14 | CC | 1 | MIDI Guide |

## Vermona

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| meloDICER | 29 | CC | 1 | MIDI Guide |

## VONGON

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Polyphrase | 15 | CC | 1 | MIDI Guide |
| replay | 32 | CC | 1 | MIDI Guide |

## Waldorf

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| Blofeld | 111 | CC | 1 | MIDI Guide |
| Iridium | 115 | CC | 1 | MIDI Guide |
| M | 46 | CC | 1 | MIDI Guide |
| Micro Q | 110 | CC | 1 | MIDI Guide |
| Microwave (original) | 50 | SysEx | 1 | Maker docs |
| Microwave II / XT / XTk | 76 | CC | 1 | Maker docs |
| Pulse 1 | 61 | CC | 1 | MIDI Guide |
| Pulse 2 | 90 | CC | 1 | MIDI Guide |
| Q / Q Rack | 106 | CC | 1 | MIDI Guide |
| Rocket | 23 | CC | 1 | MIDI Guide |
| Streichfett | 19 | CC | 1 | MIDI Guide |

## Yamaha

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| AN1x | 73 | CC | 1 | MIDI Guide |
| DX7 | 109 | SysEx | 1 | Maker docs |
| FB-01 | 7 | SysEx | 1 | Maker docs |
| NSX-1 | 22 | CC | 1 | MIDI Guide |
| reface CP | 12 | CC | 1 | MIDI Guide |
| reface CS | 17 | CC | 1 | MIDI Guide |
| reface DX | 25 | CC | 1 | MIDI Guide |
| reface YC | 18 | CC | 1 | MIDI Guide |
| RM1x | 28 | CC, NRPN 7-bit | 1 | MIDI Guide |
| SEQTRAK | 40 | CC | 1 | MIDI Guide |
| SY77 / TG77 | 287 | SysEx | 1 | Maker docs |
| TX802 | 109 | SysEx | 1 | Maker docs |
| TX816 | 109 | SysEx | 1 | Maker docs |
| TX81Z | 61 | SysEx | 1 | Maker docs |

## Zoom

| Device | Controls | Messages | Default ch. | Source |
|---|---:|---|---:|---|
| LiveTrak L6 | 65 | CC | 1 | MIDI Guide |
| LiveTrak L6max | 94 | CC | 1 | MIDI Guide |
| MultiStomp MIDISTOMP | 63 | CC | 1 | MIDI Guide |

---
No affiliation with or endorsement by any maker named here is implied. Product names are trademarks of their respective owners.
