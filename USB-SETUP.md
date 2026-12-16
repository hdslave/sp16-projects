# Set up a USB flash drive for the SP-16

[Back to SP-16 Projects](README.md) · [Plug-in index](PLUGINS.md)

Use one FAT32 USB flash drive to launch any of the community apps on the Pioneer DJ TORAIZ SP-16. You can keep
freesp16, LiveSP16, DriftOS and Track16 together and choose between them in the boot menu. This setup runs
from the stick; there is no step that flashes or replaces the instrument's stock firmware.

## 1. Prepare the flash drive

Back up any projects, samples and other files on the drive first. **Formatting erases the drive.**

- Use a USB flash drive formatted as **FAT32** (select **MBR / Master Boot Record** if your formatting tool offers a
  partition scheme). Do not use exFAT or NTFS.
- Open the drive on your computer. The *root* is its top-level folder, not a new folder inside it.

## 2. Install one boot menu

Choose either of these options. Only one file named `autoexec.bin` should be at the root.

- **Starting with DriftOS:** From the [latest DriftOS release](https://github.com/hdslave/DriftOS/releases/latest),
  download **DriftOS Setup** for macOS, Windows or Linux and let it prepare the drive, or download the stick ZIP
  (`driftos-<version>-stick.zip`) and extract its **contents** directly to the root of the FAT32 drive. Both give
  you the VHS boot menu, the app and the bundled plug-ins. You do not need a separate boot menu download.
- **Starting with another app:** Download `autoexec.bin` from the
  [community boot menu's latest release](https://github.com/freesp16/bootmenu/releases/latest) and copy it to
  the drive root with that exact filename. Use boot menu 1.3.0 or later for apps that support safe shutdown
  through the menu.

If you already have a working boot menu, keep it unless you intend to update it. When adding DriftOS
to an existing stick, you can copy its standalone executable instead, or skip `autoexec.bin` when extracting
the stick ZIP. See the [boot menu installation instructions](https://github.com/freesp16/bootmenu#install).

**EMBER16** comes with its own launcher, Ember16 boot, as `autoexec.bin`, so its package replaces any boot menu on
the drive. This guide has not been tested with Ember16 boot. To keep the apps below, put EMBER16 on a separate
drive and follow the [EMBER16 install guide](https://ember16.com/install/).

## 3. Add the apps you want

Download the SP-16 hardware build for each app, not the Linux desktop build or the source archive. If the
download is an archive, extract the executable before copying it. Put each executable next to `autoexec.bin`.
Verify release checksums where the project supplies them.

| App | Download | File at the root of the drive |
| --- | --- | --- |
| freesp16 | [Latest release](https://github.com/freesp16/freesp16/releases/latest) · [Install guide](https://freesp16.github.io/install/hardware/) | `freesp16` |
| LiveSP16 | [Releases (including nightly builds)](https://github.com/labestiaroot/livesp16/releases) · [Install guide](https://github.com/labestiaroot/livesp16#install-on-the-instrument) | `livesp16` |
| DriftOS | [Latest release](https://github.com/hdslave/DriftOS/releases/latest) · [Install guide](https://github.com/hdslave/DriftOS#run-on-the-sp-16) | `driftos` (already included in the stick ZIP) |
| Track16 | [Latest release](https://github.com/oldwired/track16/releases/latest) · [Stick layout](https://github.com/oldwired/track16#the-stick) | `track16` |

For example, a drive with all four apps can look like this. The apps are optional; install only the ones you use.

```text
USB flash drive (FAT32)/
├── autoexec.bin                 one boot menu, required
├── freesp16                     optional app
├── livesp16                     optional app
├── driftos                      optional app
├── track16                      optional app
├── freesp16-data/               app projects, samples and settings
├── livesp16-data/               app projects, samples and settings
├── driftos-data/
│   ├── driftos/                 app projects, samples and settings
│   └── driftos-docs/            app documentation from the stick ZIP
├── track16-data/                app data
├── Plugins/                     optional compatible SP-16 plug-ins
├── PluginDocs/                  optional plug-in documentation
├── Presets/
│   └── Plugins/                 shared plug-in user presets
└── modules/                     optional tracker modules for Track16
```

The apps create their own data folders as needed; you do not need to create them by hand.
Keep existing project and sample folders, including any stock `PIONEER DJ SAMPLER` folder, intact.

### Plug-ins (optional)

The DriftOS stick ZIP includes Anvil, Cortex Filter, Kerf, Machine, Reverie and Slink. Compatible SP-16 CLAP plug-ins
from the [plug-in index](PLUGINS.md) can also be installed individually in `Plugins/` at the drive root.
Compatible hosts share that folder and `Presets/Plugins/`. See
[DriftOS plug-in installation](https://github.com/hdslave/DriftOS#install-clap-plug-ins) for the
host's instructions. Use the SP-16 builds, not macOS or Windows plug-ins.

## 4. Start the SP-16 and choose an app

1. Safely eject the drive from your computer.
2. Switch the SP-16 on **without the drive** and wait for its stock home screen.
3. Insert the drive in the top-panel USB-A port.
4. When the boot menu appears, turn **SELECT** to the app you want, then press **SELECT** to launch it.
   The menu may remember and offer to start the last app automatically.

To change apps, save your project and use the current app's exit-to-boot-menu control. In DriftOS, hold
**SHIFT + BACK** for 2 seconds. In DriftOS and LiveSP16, you can also use **UTILITY → SYSTEM → EXIT TO BOOTMENU**
or hold **SHIFT + USB STOP** for 1.5 seconds.
In Track16, use **SHIFT + BACK**. Choose the next app from the menu. If the current app has no return-to-menu
control, follow its safe shutdown instructions (for freesp16, use the rear **POWER** button with a current boot
menu), then restart and insert the stick again.

To return to the original SP-16 software, select the official software in the boot menu, or shut down safely,
remove the stick with the instrument off, and start the unit again. Do not pull the stick while an app is
running or writing a project.

## 5. Update an app without losing projects

Back up the drive, then replace only the app's executable with its newer SP-16 build. Keep its filename the same
so it finds its existing data folder. Keep the `*-data/` folders, your samples, `Plugins/` and presets unless you
intend to update them separately. For DriftOS, the standalone `driftos` executable on the release page is intended
for app-only updates, and DriftOS Setup can update a drive that already holds your library: it previews the files
it will replace and backs them up first. On a Mac, never use Finder's **Replace** on a folder such as `driftos-data/`
or `Plugins/`: it deletes that folder on the drive and everything in it.

A stick set up with hdslaveOS-SP16 uses the older `hdslaveos-sp16` filenames. Follow the
[upgrade steps](https://github.com/hdslave/DriftOS#upgrade-an-hdslaveos-sp16-stick) so DriftOS finds your
existing projects and settings. If you are moving projects from the older hdslaveOS-16, follow the
[migration steps](https://github.com/hdslave/DriftOS#move-projects-from-hdslaveos-16) rather than replacing
your data folder blindly.

## Troubleshooting

- **No boot menu:** Check that the stick is FAT32 and that `autoexec.bin` is at its root (not inside a ZIP or a
  nested folder). Wait for the stock home screen before inserting it.
- **The app is not listed:** Check that its executable is extracted and is the release for SP-16 hardware.
  `bootmenu.log` on the drive records what the menu found and why an app could not start.
- **Cannot shut down or eject:** Save your work, follow the app's shutdown instructions, and make sure the boot
  menu is up to date. If the unit reports a save or unmount error, resolve it before removing the drive.

For more help, see the app's own installation guide in the table above and the
[community boot menu](https://github.com/freesp16/bootmenu).
