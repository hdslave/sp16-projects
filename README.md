# SP-16 Projects

A directory of software for the Pioneer DJ TORAIZ SP-16. Find apps that run on the unit, tools that work with it from a computer, and [plug-ins](PLUGINS.md).

**[Set up a USB flash drive for the SP-16](USB-SETUP.md)** — a step-by-step guide to putting the boot menu, community apps and compatible plug-ins on one FAT32 stick.

## Apps for the SP-16

These apps launch from a USB stick through the [community boot menu](https://github.com/freesp16/bootmenu). freesp16, LiveSP16, and hdslaveOS-SP16 also run on Linux.

| Project | What it does | Get it |
| --- | --- | --- |
| [freesp16](https://github.com/freesp16/freesp16) | The open-source sampler and groovebox that LiveSP16 and hdslaveOS-SP16 build on. It has 16 tracks, sampling, a step sequencer with parameter locks, and a song arranger. | [Releases](https://github.com/freesp16/freesp16/releases) · [User guide](https://freesp16.github.io/) |
| [LiveSP16](https://github.com/labestiaroot/livesp16) | Live Sixteen is a freesp16 v2 fork that refines audio playback and capture, display rendering, MIDI handling, and touch-strip repeat on the SP-16. | [Build and install](https://github.com/labestiaroot/livesp16#install-on-the-instrument) |
| [hdslaveOS-SP16](https://github.com/hdslave/hdslaveOS-SP16) | A standalone groovebox that combines freesp16 v2 and selected LiveSP16 improvements with more insert effects and four bundled CLAP plug-ins. | [Releases](https://github.com/hdslave/hdslaveOS-SP16/releases) · [Setup](https://github.com/hdslave/hdslaveOS-SP16#run-on-the-sp-16) |
| [Track16](https://github.com/oldwired/track16) | A tracker-style performance app for MOD, S3M, XM, IT, and other tracker modules. Follow the scrolling pattern rows, jump between patterns in time, and use the pads to mute channels or play the module's instruments. | [Releases](https://github.com/oldwired/track16/releases) · [Control map](https://oldwired.github.io/track16/) |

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
- **JUCE app template.** A starter app with audio, MIDI, panel controls, and OpenGL ES rendering on the SP-16. [Repository](https://github.com/freesp16/juce-app-template)
- **sp16plugins.** An app-neutral CLAP specification, starter plug-in, and conformance kit for the SP-16. [Repository](https://github.com/hdslave/sp16plugins)

## Add a project

Open an issue or send a pull request with the project's public link, what it does, and where it runs. For a plug-in, include the format and the SP-16 host or desktop DAW it uses, plus a release or build link. [Open an issue](https://github.com/hdslave/sp16-projects/issues/new) · [Plug-in index](PLUGINS.md)
