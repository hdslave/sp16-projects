# SP-16 Projects

A directory of software for the Pioneer DJ TORAIZ SP-16. Find apps that run on the unit, tools that work with it from a computer, and [plug-ins](PLUGINS.md).

**[Set up a USB flash drive for the SP-16](USB-SETUP.md)** — a step-by-step guide to putting the boot menu, community apps and compatible plug-ins on one FAT32 stick.

## Apps for the SP-16

These apps launch from a USB stick through the [community boot menu](https://github.com/freesp16/bootmenu). freesp16, LiveSP16, and DriftOS also run on Linux.

| Project | What it does | Get it |
| --- | --- | --- |
| [freesp16](https://github.com/freesp16/freesp16) | The open-source sampler and groovebox that LiveSP16 and DriftOS build on. It has 16 tracks, sampling, a step sequencer with parameter locks, and a song arranger. | [Releases](https://github.com/freesp16/freesp16/releases) · [User guide](https://freesp16.github.io/) |
| [LiveSP16](https://github.com/labestiaroot/livesp16) | Live Sixteen is a freesp16 v2 fork with retro capture, synced overdub, auto-slicing, an on-device WAV editor, stem rendering, and CLAP plug-in tracks and effects. | [Releases](https://github.com/labestiaroot/livesp16/releases) · [Install guide](https://github.com/labestiaroot/livesp16#install-on-the-instrument) |
| [DriftOS](https://github.com/hdslave/DriftOS) | hdslave's standalone sampler and groovebox, combining freesp16 v2, selected LiveSP16 improvements and EMBER16 features with a draggable device rack, more insert effects, and bundled CLAP plug-ins. | [Releases](https://github.com/hdslave/DriftOS/releases) · [Setup](https://github.com/hdslave/DriftOS#run-on-the-sp-16) |
| [freesp16-128](https://github.com/jimisantana87/freesp16-128) | A copy of freesp16 0.5.0 that adds 128-step (eight-bar) patterns. SHIFT + PATTERN sets the length. Exports to the stock format keep steps 1–64. Its SP-16 build is named `freesp16` and replaces freesp16 on the stick. | [Pre-release builds](https://github.com/jimisantana87/freesp16-128/releases) |
| [Track16](https://github.com/oldwired/track16) | A tracker-style performance app for MOD, S3M, XM, IT, and other tracker modules. Follow the scrolling pattern rows, jump between patterns in time, and use the pads to mute channels or play the module's instruments. | [Releases](https://github.com/oldwired/track16/releases) · [Control map](https://oldwired.github.io/track16/) |

## Plug-ins for the SP-16

These CLAP instruments and effects run inside host apps on the unit. Unzip a plug-in's SP-16 release at the root of the USB stick so its `.clap` file lands in `Plugins/`, the folder every compatible app on the stick shares. [Which apps host which parts of the sp16plugins standard](https://github.com/hdslave/sp16plugins/blob/main/docs/hosts.md) · [Plug-in index with exact versions](PLUGINS.md)

| Plug-in | By | What it does | Get it |
| --- | --- | --- | --- |
| [Anvil](https://github.com/hdslave/hdslave-Anvil-Synth) | hdslave | Analog-style percussion synth with an eight-step sequencer. Bundled with DriftOS. | [Releases](https://github.com/hdslave/hdslave-Anvil-Synth/releases) |
| [Cortex Filter](https://github.com/hdslave/hdslave-Cortex-Filter) | hdslave | Stereo filter effect that morphs between the corners of a three-dimensional filter cube. Bundled with DriftOS. | [Releases](https://github.com/hdslave/hdslave-Cortex-Filter/releases) |
| [Macro Osc](https://github.com/nachtaktiv303/macro-osc) | nachtaktiv | Polyphonic macro oscillator — all 24 Mutable Instruments Plaits engines — with a Timbre/Morph touch screen and two envelope attenuverters. | [Releases](https://github.com/nachtaktiv303/macro-osc/releases) |
| [PRO8](https://github.com/hdslave/PRO8-SP16) | mtzvfilm, SP-16 port by hdslave | Eight-voice analog-style polysynth with an arpeggiator, chorus, delay and reverb, and a touch panel mapped to the six encoders. | [Releases](https://github.com/hdslave/PRO8-SP16/releases) |
| [Reverie](https://github.com/hdslave/hdslave-Reverie-Synth) | hdslave | Wavetable pad and chord synth with an X/Y motion path. Bundled with DriftOS. | [Releases](https://github.com/hdslave/hdslave-Reverie-Synth/releases) |
| [SH-1](https://github.com/freesp16/plugin-sh1) | freesp16 | Subtractive synth with one oscillator, sub-oscillator and noise, a four-pole low-pass filter, one envelope and one LFO, played as one voice or four. | [Releases](https://github.com/freesp16/plugin-sh1/releases) |
| [Slink](https://github.com/hdslave/hdslave-Slink-Synth) | hdslave | Acid bass synth with a TB-3PO pattern generator, step edits saved by seed and two performance XY pads. Bundled with DriftOS. | [Releases](https://github.com/hdslave/hdslave-Slink-Synth/releases) |
| [Tajfun](https://github.com/crisp909/plugin-tajfun) | crisp909 | Monophonic analog-style synth with two oscillators, a ladder filter, three modulators and three effect slots. | No release yet; build from source |
| [Vibe Verb](https://github.com/nachtaktiv303/vibe-verb) | nachtaktiv | Stereo FDN hall reverb effect (the reverb from Mutable Vibe / Vibe FX) with a decay-tail screen. | [Releases](https://github.com/nachtaktiv303/vibe-verb/releases) |

## Project tools and emulators

| Project | What it does |
| --- | --- |
| [Strands](https://github.com/ezoray/Strands) | Turns a song or its stems into a `.tpkg` project for the SP-16 and DJS-1000. |
| [DJS-TSP Project Creator](https://www.pioneerdj.com/en/product/software-interfaces/djs-tsp-project-creator/) | Pioneer DJ's Mac and Windows editor for SP-16 and DJS-1000 projects and scenes. |
| [SP16 Emulator](https://github.com/noturderek/sp16-emulator) | Emulates the SP-16 on Apple silicon Macs and runs the stock software. |
| [DJS-1000 emulator](https://github.com/commit-collective/djs1000-emulator) | Runs the stock DJS-1000 and TORAIZ SP-16 applications with a virtual panel and scripted testing. The Linux backend runs natively on Linux, in WSL2 on Windows, or in a Lima VM on Apple Silicon. |
| [Deckbench](https://github.com/commit-collective/deckbench) | Pro DJ Link test bench with simulated decks and a mixer. Use it to test SP-16 tempo sync with virtual CDJs and run repeatable scenarios. |

## Developer tools

- **Community boot menu.** The launcher for community apps and the stock software on the SP-16 and DJS-1000. [Repository](https://github.com/freesp16/bootmenu) · [Releases](https://github.com/freesp16/bootmenu/releases)
- **App template.** A starting point for your own SP-16 app on freesp16 v2's architecture. It drives the pads, keys, encoders, touch strip, screen, LEDs, audio outputs, DIN and USB MIDI, and the GPU. [Repository](https://github.com/freesp16/app-template) · [Releases](https://github.com/freesp16/app-template/releases)
- **deck.** The hardware, board and OS layer of the SP-16 apps as one CMake package, for the SP-16, the Linux desktop, headless tests and Raspberry Pi 5. [Repository](https://github.com/freesp16/deck)
- **sp16plugins.** An app-neutral CLAP specification, starter plug-in, and conformance kit for the SP-16. [Repository](https://github.com/hdslave/sp16plugins)

## Add a project

Open an issue or send a pull request with the project's public link, what it does, and where it runs. For a plug-in, include the format and the SP-16 host or desktop DAW it uses, plus a release or build link. [Open an issue](https://github.com/hdslave/sp16-projects/issues/new) · [Plug-in index](PLUGINS.md)
