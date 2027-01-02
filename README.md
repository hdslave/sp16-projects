# SP-16 Projects

A directory of software for the Pioneer DJ TORAIZ SP-16. Find apps that run on the unit, tools that work with it from a computer, and [plug-ins](PLUGINS.md).

**[Set up a USB flash drive for the SP-16](USB-SETUP.md)** — a step-by-step guide to putting the start menu, community apps and compatible plug-ins on one FAT32 stick.

## Apps for the SP-16

These apps run from a USB stick and leave the unit's own software in place. [DriftOS](https://github.com/hdslave/DriftOS), [EMBER16](https://github.com/spember16/ember16) (2.0.2 and later) and [DriftMix](https://github.com/hdslave/DriftMix) share one start menu, [sp16-bootloader](https://github.com/PimpMySP16/sp16-bootloader), so they can sit on the same stick. It lists other apps too, in place of the archived [community boot menu](https://github.com/freesp16/bootmenu). SP16:LIVE v3 uses a Linux 6.12 boot package of its own.

| Project | What it does | Get it |
| --- | --- | --- |
| [DriftMix](https://github.com/hdslave/DriftMix) | hdslave's four-deck DJ app, branched from DriftOS, with channel EQ, effects, loops and slip, instruments to play along, Ableton Link and DriftNet. It shares the stick's start menu and `Plugins` folder with DriftOS. | [Releases](https://github.com/hdslave/DriftMix/releases) · [Install guide](https://github.com/hdslave/DriftMix#run-on-the-sp-16) · [Manual](https://github.com/hdslave/DriftMix/blob/main/docs/manual/Manual.md) |
| [DriftOS](https://github.com/hdslave/DriftOS) | hdslave's standalone sampler and groovebox with a draggable device rack, CLAP instruments and effects, and plug-in freeze. Its ZIP includes the start menu and 23 plug-ins. | [Releases](https://github.com/hdslave/DriftOS/releases) · [Install guide](https://github.com/hdslave/DriftOS#run-on-the-sp-16) |
| [EMBER16](https://github.com/spember16/ember16) | An independent app that keeps the stock 1.60 look, workflow and project files, and adds a third effect slot on every track, MIDI effects, chords on the pads, longer patterns, granular playback, motion recording and network audio. Version 2 runs on its own Linux 6.12, which it starts from the stick. Since 2.0.2 it comes with the same start menu as DriftOS and DriftMix. | [Website and downloads](https://ember16.com/) · [Install guide](https://ember16.com/install/) · [Manual](https://ember16.com/manual/) |
| [freesp16](https://github.com/freesp16/freesp16) | The open-source sampler and groovebox that LiveSP16 and DriftOS build on. It has 16 tracks, sampling, a step sequencer with parameter locks, and a song arranger. freesp16 archived its repositories (read-only) in December 2026; 0.5.0 is the last release. | [Releases](https://github.com/freesp16/freesp16/releases) · [User guide](https://freesp16.github.io/) |
| [freesp16-128](https://github.com/jimisantana87/freesp16-128) | A copy of freesp16 0.5.0 that adds 128-step (eight-bar) patterns. SHIFT + PATTERN sets the length. Exports to the stock format keep steps 1–64. Its SP-16 build is named `freesp16` and replaces freesp16 on the stick. | [Pre-release builds](https://github.com/jimisantana87/freesp16-128/releases) |
| [LiveSP16](https://github.com/labestiaroot/livesp16) | Live Sixteen is a freesp16 v2 fork with retro capture, synced overdub, auto-slicing, an on-device WAV editor, stem rendering, and CLAP plug-in tracks and effects. The `two-layer` nightly adds 16 racks of 16 instruments under one clock. | [Releases](https://github.com/labestiaroot/livesp16/releases) · [Install guide](https://github.com/labestiaroot/livesp16#install-on-the-instrument) · [Two-layer nightly](https://github.com/labestiaroot/livesp16/releases/tag/nightly-twl) |
| [SP16:LIVE v3](https://github.com/labestiaroot/sp16live) | Rust groovebox from the LiveSP16 developer with 16 concurrent racks. The hardware bring-up build needs the project's Linux 6.12 boot package and uses hard-float ARM (`armhf`) CLAP plug-ins. | [Hardware pre-release](https://github.com/labestiaroot/sp16live/releases/tag/v0.1.0-hil.1) |
| [SP-16 Tracker](https://github.com/adamcathersides/sp16-tracker) | Experimental freesp16 fork for composing in a tracker, with 16 tracks, patterns of up to 256 rows, and a shared pool of sample and CLAP instruments. It also runs on Linux. | [SP-16 and Linux builds](https://github.com/adamcathersides/sp16-tracker/releases/latest) · [Manual](https://adamcathersides.github.io/sp16-tracker/) |
| [Track16](https://github.com/oldwired/track16) | A tracker-style performance app for MOD, S3M, XM, IT, and other tracker modules. Follow the scrolling pattern rows, jump between patterns in time, and use the pads to mute channels or play the module's instruments. | [Releases](https://github.com/oldwired/track16/releases) · [Control map](https://oldwired.github.io/track16/) |

## Plug-ins for the SP-16

These CLAP instruments and effects run inside compatible SP-16 host apps. Use the SP-16 build and follow its release instructions for placing the plug-in in `Plugins/`. [Host support](https://github.com/PimpMySP16/sp16plugins/blob/main/docs/hosts.md) · [Plug-in index with exact versions](PLUGINS.md)

| Plug-in | By | What it does | Get it |
| --- | --- | --- | --- |
| [Anvil](https://github.com/hdslave/hdslave-Anvil-Synth) | hdslave | Analog-style percussion synth with an eight-step sequencer. | [SP-16 release](https://github.com/hdslave/hdslave-Anvil-Synth/releases/tag/sp16-v0.11.12) |
| [Cirrus](https://github.com/hdslave/Cirrus) | hdslave | Granular processor for live audio, with freeze, loops, and modes playable from the pads in DriftOS. | [SP-16 release](https://github.com/hdslave/Cirrus/releases/tag/v0.1.0) |
| [Cortex Filter](https://github.com/hdslave/hdslave-Cortex-Filter) | hdslave | Stereo filter effect that morphs between the corners of a three-dimensional filter cube. | [SP-16 release](https://github.com/hdslave/hdslave-Cortex-Filter/releases/tag/sp16-v0.5.1) |
| [Echelon](https://github.com/hdslave/hdslave-Echelon-Synth) | hdslave | Eight-oscillator paraphonic synth for chords, oscillator stacks and drones, with two filters and spring reverb. | [SP-16 release](https://github.com/hdslave/hdslave-Echelon-Synth/releases/tag/sp16-v0.4.14) |
| [Fonic](https://github.com/hdslave/Fonic) | Nicolas Kaniak, fork by hdslave | Minitonic fork with a second oscillator, FM, expression controls and extra presets for DriftOS. | [SP-16 release](https://github.com/hdslave/Fonic/releases/tag/v0.2.2) |
| [Foundry](https://github.com/hdslave/hdslave-Foundry-Drum-Machine) | hdslave | Sixteen-voice drum machine with 808-, 909- and 606-style models and per-voice shaping. | [SP-16 release](https://github.com/hdslave/hdslave-Foundry-Drum-Machine/releases/tag/sp16-v0.8.0-sp16.5) |
| [Kerf](https://github.com/hdslave/kerf) | hdslave | Monophonic subtractive synth with two oscillators that stack up to eight stereo voices each, a sub-oscillator, noise and two filters. | [SP-16 release](https://github.com/hdslave/kerf/releases/tag/v0.7.0) |
| [Late Night FM](https://github.com/hdslave/LateNightFM) | hdslave | Eight-voice, four-operator FM synth with poly, mono and legato modes and morphing between sounds. | [SP-16 release](https://github.com/hdslave/LateNightFM/releases/tag/v0.2.4) |
| [Machine](https://github.com/hdslave/hdslave-Machine) | hdslave | Multi-engine synth and drum machine with four-operator FM, several drum models and an eight-slot kit. | [SP-16 release](https://github.com/hdslave/hdslave-Machine/releases/tag/sp16-v0.2.18-sp16.1) |
| [Macro Osc](https://github.com/nachtaktiv303/macro-osc) | nachtaktiv | Polyphonic macro oscillator — all 24 Mutable Instruments Plaits engines — with a Timbre/Morph touch screen and two envelope attenuverters. | [Releases](https://github.com/nachtaktiv303/macro-osc/releases) |
| [Minitonic](https://github.com/nicokaniak/Minitonic) | Nicolas Kaniak | Microtonic-style monophonic drum synth with a pitched oscillator, filtered noise and 430 factory presets. | Source only · [Build guide](https://github.com/nicokaniak/Minitonic/blob/main/clap/README.md) |
| [Mist](https://github.com/hdslave/hdslave-Mist-Synth) | hdslave | Eight-voice supersaw synth with chord pads, a tempo-synced gate and XY oscillator shaping. Earlier builds are named Riptide. | [SP-16 release](https://github.com/hdslave/hdslave-Mist-Synth/releases/tag/sp16-v0.7.0) |
| [MoonBass](https://github.com/hdslave/hdslave-MoonBass-Synth) | hdslave | Kick drum synth with pitch envelopes, harmonic shaping and noise. | [SP-16 release](https://github.com/hdslave/hdslave-MoonBass-Synth/releases/tag/sp16-v0.2.4-sp16.2) |
| [Mystik](https://github.com/hdslave/hdslave-Mystik-Synth) | hdslave | Modeled hand drum with a wavefolding oscillator, low-pass gate and a rhythm sequencer. | [SP-16 release](https://github.com/hdslave/hdslave-Mystik-Synth/releases/tag/sp16-v0.4.3-sp16.1) |
| [Necronomicon](https://github.com/hdslave/hdslave-Necronomicon-Synth) | hdslave | Polyrhythmic synth with two oscillators, four subharmonics and two four-step sequencers. | [SP-16 release](https://github.com/hdslave/hdslave-Necronomicon-Synth/releases/tag/sp16-v0.3.3-sp16.8) |
| [Nexus](https://github.com/hdslave/hdslave-Nexus-Synth) | hdslave | Polyphonic synth with the 24 Plaits oscillator models, unison, a low-pass gate and two modulation matrices. | [SP-16 release](https://github.com/hdslave/hdslave-Nexus-Synth/releases/tag/sp16-v0.1.12-sp16.2) |
| [Palette](https://github.com/hdslave/Palette) | hdslave | SF2 and SFZ instrument player with six built-in sounds and paints that change how each step plays. | [SP-16 release](https://github.com/hdslave/Palette/releases/tag/v0.1.1) |
| [PRO1](https://github.com/hdslave/PRO8-SP16) | mtzvfilm, SP-16 port by hdslave | Two-oscillator synth based on PRO8, with mono legato, up to four voices, and an arpeggiator. | [SP-16 release](https://github.com/hdslave/PRO8-SP16/releases/tag/v1.3.0) |
| [Psychic](https://github.com/hdslave/hdslave-Psychic-Synth) | hdslave | Generative synth with two eight-step sequencers that can link into a 16-step loop. | [SP-16 release](https://github.com/hdslave/hdslave-Psychic-Synth/releases/tag/sp16-v0.3.5-sp16.2) |
| [re:encode](https://github.com/hdslave/hdslave-re-encode) | hdslave | Programmable effect that cuts sound into eight steps to repeat, swap, reverse or scratch, with thirty programs and clear or 12-bit memory. | [SP-16 release](https://github.com/hdslave/hdslave-re-encode/releases/tag/v0.2.0) |
| [Reverie](https://github.com/hdslave/hdslave-Reverie-Synth) | hdslave | Wavetable pad and chord synth with an X/Y motion path. | [SP-16 release](https://github.com/hdslave/hdslave-Reverie-Synth/releases/tag/sp16-v0.4.4-sp16.37) |
| [SAKURA](https://github.com/vermillionCloak/SAKURA) | vcloak | Sega Saturn sound-chip-inspired reverb, echo and chorus with nine programs and its own DriftOS touchscreen page. | [SP-16 release](https://github.com/vermillionCloak/SAKURA/releases/tag/v1.1.2) |
| [SH-1](https://github.com/freesp16/plugin-sh1) | freesp16 | Subtractive synth with one oscillator, sub-oscillator and noise, a four-pole low-pass filter, one envelope and one LFO, played as one voice or four. Archived (read-only) with the other freesp16 repositories. | [Releases](https://github.com/freesp16/plugin-sh1/releases) |
| [Slink](https://github.com/hdslave/hdslave-Slink-Synth) | hdslave | Acid bass synth with a TB-3PO pattern generator, step edits saved by seed and two performance XY pads. | [SP-16 release](https://github.com/hdslave/hdslave-Slink-Synth/releases/tag/sp16-v0.9.34) |
| [Smooth Drive](https://github.com/hdslave/SmoothDrive) | hdslave | Stereo saturation effect with tube and tape modes and a dry/wet mix. | [SP-16 release](https://github.com/hdslave/SmoothDrive/releases/tag/v0.1.2) |
| [Spirals](https://github.com/hdslave/Spirals) | hdslave | Delay with a frequency shifter in the feedback loop, so successive echoes rise or fall in pitch. | [SP-16 release](https://github.com/hdslave/Spirals/releases/tag/v0.2.1) |
| [Tajfun](https://github.com/crisp909/plugin-tajfun) | crisp909 | Monophonic analog-style synth with two oscillators, a ladder filter, three modulators and three effect slots. | No release yet; build from source |
| [Vibe Verb](https://github.com/nachtaktiv303/vibe-verb) | nachtaktiv | Stereo FDN hall reverb effect (the reverb from Mutable Vibe / Vibe FX) with a decay-tail screen. | [Releases](https://github.com/nachtaktiv303/vibe-verb/releases) |
| [Zilla](https://github.com/hdslave/Zilla) | hdslave | Four-mode vocoder with a playable harmony mode and carrier routing. Earlier builds are named Syllable. | [SP-16 release](https://github.com/hdslave/Zilla/releases/tag/v0.4.7) |

## Project tools and emulators

| Project | What it does |
| --- | --- |
| [Deckbench](https://github.com/commit-collective/deckbench) | Pro DJ Link test bench with simulated decks and a mixer. Use it to test SP-16 tempo sync with virtual CDJs and run repeatable scenarios. |
| [DJS-1000 emulator](https://github.com/commit-collective/djs1000-emulator) | Runs the stock DJS-1000 and TORAIZ SP-16 applications with a virtual panel and scripted testing. The Linux backend runs natively on Linux, in WSL2 on Windows, or in a Lima VM on Apple Silicon. |
| [DJS-TSP Project Creator](https://www.pioneerdj.com/en/product/software-interfaces/djs-tsp-project-creator/) | Pioneer DJ's Mac and Windows editor for SP-16 and DJS-1000 projects and scenes. |
| [DriftNet](https://github.com/hdslave/DriftNet) | Apple silicon preview that receives DriftOS, DriftMix or VBAN audio over Ethernet and routes it to a DAW through a CoreAudio device. [Mac download](https://github.com/hdslave/DriftNet/releases/latest) · [Protocol and receiver](https://github.com/hdslave/DriftNet-protocol) |
| [EMBERLINE Bridge](https://github.com/spember16/ember16-bridge) | Mac and Windows receiver for EMBER16 network audio. Routes streams to a playback device and records aligned multitrack WAV files. [Downloads](https://github.com/spember16/ember16-bridge/releases) |
| [SP16 Emulator](https://github.com/noturderek/sp16-emulator) | Emulates the SP-16 on Apple silicon Macs and runs the stock software. |
| [Strands](https://github.com/ezoray/Strands) | Turns a song or its stems into a `.tpkg` project for the SP-16 and DJS-1000. |

## Developer tools

- **App template.** A starting point for your own SP-16 app on freesp16 v2's architecture. It drives the pads, keys, encoders, touch strip, screen, LEDs, audio outputs, DIN and USB MIDI, and the GPU. Archived (read-only). [Repository](https://github.com/freesp16/app-template) · [Releases](https://github.com/freesp16/app-template/releases)
- **Community boot menu.** The earlier launcher for community apps and the stock software on the SP-16 and DJS-1000. Archived (read-only) in December 2026; 1.3.0 is the last release. [Repository](https://github.com/freesp16/bootmenu) · [Releases](https://github.com/freesp16/bootmenu/releases)
- **deck.** The hardware, board and OS layer of the SP-16 apps as one CMake package, for the SP-16, the Linux desktop, headless tests and Raspberry Pi 5. Archived (read-only). [Repository](https://github.com/freesp16/deck)
- **newkernel.** A RAM-bootable Linux 6.12 port for the SP-16, used by the SP16:LIVE v3 hardware bring-up build. [Repository](https://github.com/PimpMySP16/newkernel)
- **sp16-bootloader.** The start menu (`autoexec.bin`) that DriftOS, EMBER16 and DriftMix share on the SP-16. It lists every app on the stick and installs new versions, plug-ins and samples from the folder `updates`. Any other app can use it. [Repository](https://github.com/PimpMySP16/sp16-bootloader) · [Releases](https://github.com/PimpMySP16/sp16-bootloader/releases) · [Make your app start from it](https://github.com/PimpMySP16/sp16-bootloader#a-program-for-this-launcher)
- **sp16plugins.** An app-neutral CLAP specification, starter plug-in, and conformance kit for the SP-16. [Repository](https://github.com/PimpMySP16/sp16plugins)

## Add a project

Open an issue or send a pull request with the project's public link, what it does, and where it runs. For a plug-in, include the format and the SP-16 host or desktop DAW it uses, plus a release or build link. [Open an issue](https://github.com/PimpMySP16/sp16-projects/issues/new) · [Plug-in index](PLUGINS.md)
