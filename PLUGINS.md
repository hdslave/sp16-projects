# SP-16 Plug-ins

[Back to projects](README.md)

## Plug-ins that run on the SP-16

These are 32-bit ARM CLAP plug-ins. Unzip a release at the root of the USB stick so its `.clap` file lands in `Plugins/`. The DriftOS stick package already includes Anvil, Cortex Filter, Kerf, Machine, Reverie and Slink. For other hosts, check the host and release instructions for the build you use. [DriftOS plug-in setup](https://github.com/hdslave/DriftOS#install-clap-plug-ins) · [Host support for the sp16plugins standard](https://github.com/hdslave/sp16plugins/blob/main/docs/hosts.md)

| Plug-in | By | What it does | SP-16 release |
| --- | --- | --- | --- |
| [Anvil](https://github.com/hdslave/hdslave-Anvil-Synth) | hdslave | Analog-style percussion synth with an eight-step sequencer. | [0.11.5](https://github.com/hdslave/hdslave-Anvil-Synth/releases/tag/v0.11.5) |
| [Cortex Filter](https://github.com/hdslave/hdslave-Cortex-Filter) | hdslave | Stereo filter effect that morphs between the corners of a three-dimensional filter cube. | [0.4.0](https://github.com/hdslave/hdslave-Cortex-Filter/releases/tag/v0.4.0) |
| [Kerf](https://github.com/hdslave/kerf) | hdslave | Monophonic subtractive synth: two oscillators, a sub-oscillator and noise into a four-mode filter, written for the SP-16's processor. | [0.6.6 ZIP](https://github.com/hdslave/kerf/releases/download/v0.6.6/hdslave-Kerf-0.6.6-SP16.zip) · [Release notes](https://github.com/hdslave/kerf/releases/tag/v0.6.6) |
| [Machine](https://github.com/hdslave/hdslave-Machine) | hdslave | 18 synth and percussion engines, among them four-operator FM and drum machines, with 36 factory presets and an eight-slot kit. | [0.2.1-sp16.4 ZIP](https://github.com/hdslave/hdslave-Machine/releases/download/sp16-v0.2.1-sp16.4/Machine-0.2.1-sp16.4-SP-16.zip) · [Release notes](https://github.com/hdslave/hdslave-Machine/releases/tag/sp16-v0.2.1-sp16.4) |
| [Macro Osc](https://github.com/nachtaktiv303/macro-osc) | nachtaktiv | Polyphonic macro oscillator with all 24 Plaits engines, a Timbre/Morph touch screen and two envelope attenuverters, four voices. | [0.1.0 ZIP](https://github.com/nachtaktiv303/macro-osc/releases/download/v0.1.0/macro-osc-unit.zip) · [Release notes](https://github.com/nachtaktiv303/macro-osc/releases/tag/v0.1.0) |
| [PRO8](https://github.com/hdslave/PRO8-SP16) | mtzvfilm, SP-16 port by hdslave | Eight-voice analog-style polysynth with an arpeggiator, chorus, delay and reverb. | No public release yet; [build from source](https://github.com/hdslave/PRO8-SP16) |
| [Reverie](https://github.com/hdslave/hdslave-Reverie-Synth) | hdslave | Wavetable pad and chord synth with an X/Y motion path. | [0.4.4-sp16.29 ZIP](https://github.com/hdslave/hdslave-Reverie-Synth/releases/download/sp16-v0.4.4-sp16.29/Reverie-0.4.4-sp16.29-SP-16.zip) · [Release notes](https://github.com/hdslave/hdslave-Reverie-Synth/releases/tag/sp16-v0.4.4-sp16.29) |
| [SH-1](https://github.com/freesp16/plugin-sh1) | freesp16 | Subtractive synth with one oscillator, sub-oscillator and noise, a four-pole low-pass filter, one envelope and one LFO, played as one voice or four. Archived (read-only) with the other freesp16 repositories. | [0.1.0 ZIP](https://github.com/freesp16/plugin-sh1/releases/download/v0.1.0/plugin-sh1-0.1.0.zip) · [Release notes](https://github.com/freesp16/plugin-sh1/releases/tag/v0.1.0) |
| [Slink](https://github.com/hdslave/hdslave-Slink-Synth) | hdslave | Acid bass synth with a TB-3PO pattern generator, step edits saved by seed and two performance XY pads. | [0.9.28 ZIP](https://github.com/hdslave/hdslave-Slink-Synth/releases/download/v0.9.28/Slink-0.9.28-SP-16.zip) · [Release notes](https://github.com/hdslave/hdslave-Slink-Synth/releases/tag/v0.9.28) |
| [Tajfun](https://github.com/crisp909/plugin-tajfun) | crisp909 | Monophonic analog-style synth with two oscillators, a ladder filter, three modulators and three effect slots. | No release yet; [build from source](https://github.com/crisp909/plugin-tajfun) |
| [Vibe Verb](https://github.com/nachtaktiv303/vibe-verb) | nachtaktiv | Stereo FDN hall reverb (8-tap FDN with Hadamard matrix, diffusion, early reflections and damping) with a decay-tail screen. | [0.1.0 ZIP](https://github.com/nachtaktiv303/vibe-verb/releases/download/v0.1.0/vibe-verb-unit.zip) · [Release notes](https://github.com/nachtaktiv303/vibe-verb/releases/tag/v0.1.0) |

## Desktop plug-ins for controlling the SP-16

| Plug-in | Format | What it does |
| --- | --- | --- |
| [SP-16 Controller](https://github.com/SannyGrooves/PIONEER-TORIAZ-SP16-MIDI-PARAMETER-VST) | VST3 | Routes notes from a desktop DAW to the SP-16 over MIDI. The author lists it as an untested work in progress. |

## Make a plug-in

Start with the [sp16plugins getting started guide](https://github.com/hdslave/sp16plugins/blob/main/docs/getting-started.md) for the template, ARM build, and conformance checks. [SH-1's README](https://github.com/freesp16/plugin-sh1#making-your-own-instrument-from-it) walks through making your own SP-16 instrument from its source.
