# Set up a USB flash drive for the SP-16

[Back to SP-16 Projects](README.md) · [Plug-in index](PLUGINS.md)

Use one FAT32 USB flash drive, called the stick here, to run DriftOS, DriftMix, EMBER16, freesp16, LiveSP16, SP-16
Tracker and Track16 on the Pioneer DJ TORAIZ SP-16. The start menu lets you choose between the apps on the stick. The
instrument's stock firmware stays in place.

The **start menu** is the file `autoexec.bin`. DriftOS 0.0.8, EMBER16 2.0.2, DriftMix and everything newer come with the
same one, [sp16-bootloader](https://github.com/PimpMySP16/sp16-bootloader). It says **Choose a program** at the top, and it
installs what you put in the folder `updates`.

## 1. Prepare the flash drive

Back up any projects, samples and other files on the drive first. **Formatting erases the drive.** If the stick already
starts on your SP-16, don't format it and go to step 2.

- Use a USB flash drive formatted as **FAT32** with **MBR / Master Boot Record** and **one partition**. Do not use exFAT,
  NTFS or GUID Partition Map. [How to do it on Windows, Mac and Linux](https://github.com/hdslave/DriftOS#set-up-a-new-stick)
- Open the drive on your computer. The *root* is its top-level folder, not a new folder inside it.

## 2. Install the start menu

Only one file named `autoexec.bin` should be at the root. What to do depends on your stick:

| Your stick | What to do |
| --- | --- |
| New or empty | Download the ZIP of [DriftOS](https://github.com/hdslave/DriftOS/releases/latest) or [EMBER16](https://ember16.com/), or the `with-bootloader` ZIP of [DriftMix](https://github.com/hdslave/DriftMix/releases/latest). Unpack it on the computer and copy its **contents** to the root of the stick. The start menu puts every file in its place at the first start |
| Has DriftOS 0.0.7 or earlier, EMBER16 2.0.1 or earlier, or another boot menu | Back up the stick. Make a folder `updates` at the root and put the **unopened** ZIP in it. Then unpack the ZIP on the computer too and copy only `autoexec.bin` from it to the root, over the old one. This is needed once |
| Already has the new start menu | Put the **unopened** ZIP in `updates` |
| Needs the start menu without DriftOS, EMBER16 or DriftMix | Copy `autoexec.bin` from the [latest sp16-bootloader release](https://github.com/PimpMySP16/sp16-bootloader/releases/latest) to the root |

More help: [DriftOS](https://github.com/hdslave/DriftOS#move-a-stick-to-the-new-launcher) ·
[DriftMix](https://github.com/hdslave/DriftMix#choose-your-download) · [EMBER16](https://ember16.com/install/)

**SP16:LIVE v3** uses a separate Linux 6.12 boot package. Follow the
[SP16:LIVE v3 pre-release instructions](https://github.com/labestiaroot/sp16live/releases/tag/v0.1.0-hil.1).

## 3. Add the apps you want

Download the SP-16 hardware build for each app, not the Linux desktop build or the source archive. Verify release
checksums where the project supplies them.

**These come as a ZIP for the folder `updates`.** Leave the ZIP unopened. If Safari has unpacked it, put the folder that it
made in `updates`. The start menu gives each app its own folder in `apps/`.

| App | Download | File |
| --- | --- | --- |
| DriftMix | [Latest release](https://github.com/hdslave/DriftMix/releases/latest) · [Install guide](https://github.com/hdslave/DriftMix#run-on-the-sp-16) | `driftmix-<version>-with-bootloader.zip`, which also brings the start menu up to date |
| DriftOS | [Latest release](https://github.com/hdslave/DriftOS/releases/latest) · [Install guide](https://github.com/hdslave/DriftOS#run-on-the-sp-16) | `driftos-<version>.zip` |
| EMBER16 | [Website and downloads](https://ember16.com/) · [Install guide](https://ember16.com/install/) | The ZIP of 2.0.2 or later |

**These are a single file each.** If the download is an archive, extract the executable first. Put it at the root, next to
`autoexec.bin`.

| App | Download | File at the root of the drive |
| --- | --- | --- |
| freesp16 | [Latest release](https://github.com/freesp16/freesp16/releases/latest) · [Install guide](https://freesp16.github.io/install/hardware/) | `freesp16` |
| LiveSP16 | [Releases (including nightly builds)](https://github.com/labestiaroot/livesp16/releases) · [Install guide](https://github.com/labestiaroot/livesp16#install-on-the-instrument) | `livesp16` |
| SP-16 Tracker | [Latest release](https://github.com/adamcathersides/sp16-tracker/releases/latest) · [Install guide](https://github.com/adamcathersides/sp16-tracker#install-on-the-sp-16) | `sp16-tracker` |
| Track16 | [Latest release](https://github.com/oldwired/track16/releases/latest) · [Stick layout](https://github.com/oldwired/track16#the-stick) | `track16` |

A stick with all of them can look like this. Install only the apps you use.

```text
USB flash drive (FAT32)/
├── autoexec.bin                 the start menu, required
├── freesp16                     optional app
├── livesp16                     optional app
├── sp16-tracker                 optional app
├── track16                      optional app
├── apps/
│   ├── driftmix/                optional app
│   ├── driftos/                 optional app
│   └── ember16/                 optional app
├── data/                        settings, one folder for each app. Updates never touch them
├── kernel/                      Linux 6.12, which comes with EMBER16
├── Plugins/                     SP-16 plug-ins, shared by the apps that use them
├── updates/                     put new ZIPs here
├── Tracks/                      optional songs for DriftMix
├── modules/                     optional tracker modules for Track16
└── PIONEER DJ SAMPLER/          projects and samples of the stock software, DriftOS and EMBER16
```

The start menu and the apps create these folders as needed. You do not need to create any but `updates` by hand. An app
that already has a folder such as `freesp16-data/` or `livesp16-data/` at the root keeps using it. Keep existing project and
sample folders, including any `PIONEER DJ SAMPLER` folder, intact.

The [SP-16 stick layout](https://github.com/PimpMySP16/sp16plugins/blob/main/STICK.md) says where every kind of file goes.

### Plug-ins (optional)

DriftOS brings 23 instruments and effects in its ZIP. DriftMix brings Anvil, Foundry and Slink. To add or update another one
from the [plug-in index](PLUGINS.md), put its ZIP, unopened, in `updates`, or copy its `.clap` file, with its companion folder
if it has one, into `Plugins/`. Compatible hosts share that folder. See
[DriftOS plug-in installation](https://github.com/hdslave/DriftOS#install-clap-plug-ins) for the host's instructions. Use the
SP-16 builds, not macOS or Windows plug-ins.

## 4. Start the SP-16 and choose an app

1. Safely eject the drive from your computer.
2. Switch the SP-16 on **without the drive** and wait for its stock home screen.
3. Insert the drive in the top-panel USB-A port.
4. The start menu installs what is in `updates`. Then turn **SELECT** to the app you want and press it to launch it, or
   touch its row. After that the menu starts the last app by itself after 8 seconds. Turn or press any control to stop the
   countdown. **Settings** in the menu changes this.

Once the menu has opened, the stick can stay in the next time you switch the SP-16 on. If the stock home screen comes up
anyway, pull the stick, wait three seconds and insert it again.

To change apps, save your project and use the current app's exit-to-menu control. In DriftOS and DriftMix,
hold **SHIFT + BACK** for 2 seconds. In DriftOS and LiveSP16, you can also use **UTILITY → SYSTEM → EXIT TO BOOTMENU**
or hold **SHIFT + USB STOP** for 1.5 seconds.
In Track16, use **SHIFT + BACK**. In SP-16 Tracker, choose **UTILITY → SYSTEM → BOOT MENU**.
Choose the next app from the menu. If the current app has no return-to-menu
control, follow its safe shutdown instructions (for freesp16, use the rear **POWER** button), then restart and insert the stick again.

To return to the original SP-16 software, select **Pioneer DJ software** in the start menu, or shut down safely,
remove the stick with the instrument off, and start the unit again. Do not pull the stick while an app is
running or writing a project.

## 5. Update an app without losing projects

Back up the drive first. Then:

- **DriftOS, DriftMix, EMBER16 and plug-ins:** put the new ZIP, unopened, in `updates`. The start menu checks it, installs it
  beside the old version and changes over only when everything is there. Projects, samples and settings stay as they are.
- **Single-file apps:** replace only the app's executable with its newer SP-16 build. Keep its filename the same so it finds
  its existing data folder.

Do not unpack a ZIP onto a stick in use. On a Mac, Finder's **Replace** deletes the entire destination folder, including
anything of yours in it.

A stick set up with hdslaveOS-SP16 uses the older `hdslaveos-sp16` filenames. Follow the
[upgrade steps](https://github.com/hdslave/DriftOS#upgrade-an-hdslaveos-sp16-stick) so DriftOS finds your
existing projects and settings. If you are moving projects from the older hdslaveOS-16, follow the
[migration steps](https://github.com/hdslave/DriftOS#move-projects-from-hdslaveos-16) rather than replacing
your data folder blindly.

## Troubleshooting

- **No start menu:** Check that the stick is FAT32 with one partition and that `autoexec.bin` is at its root (not inside a ZIP or a
  nested folder). Wait for the stock home screen before inserting it.
- **The app is not listed:** For an app that comes as a ZIP, check that the ZIP is in `updates`. If it stays there, the menu
  says why. For a single-file app, check that its executable is extracted and is the release for SP-16 hardware.
  `data/bootmenu/log.txt` on the drive records what happened.
- **Cannot shut down or eject:** Save your work, follow the app's shutdown instructions, and make sure the start
  menu is up to date. If the unit reports a save or unmount error, resolve it before removing the drive.

For more help, see the app's own installation guide in the table above and the
[start menu's README](https://github.com/PimpMySP16/sp16-bootloader).
