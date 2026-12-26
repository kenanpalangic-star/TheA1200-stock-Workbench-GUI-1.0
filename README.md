[README.md](https://github.com/user-attachments/files/36868475/README.md)
# TheA1200-stock-Workbench-GUI-1.0
This mod will allow users access to TheA1200's stock Workbench GUI.
# THEA1200 Stock Workbench GUI v1.0

**Unlock the native Amiberry GUI and save states in THEA1200's stock Workbench mode.**

An independent, lightweight community modification for Retro Games Ltd's THEA1200. It uses the emulator already installed on the console rather than launching a separate version of Amiberry.

Previously, the stock Workbench experience did not expose the emulator's full configuration interface through the normal controls. This modification makes that interface accessible at startup and during emulation.

## Features

- Native Amiberry GUI on entering stock Workbench mode.
- Press **F9** to return to the emulator GUI while Workbench or a game is running.
- Access to Amiberry's save-state and load-state functions, including slots and file-based states.
- Access to native CPU, memory, chipset, display, sound, input and other emulator settings.
- Dedicated USB folders for configurations, save states and screenshots.
- Retains the stock emulator and normal Workbench disk images, rather than installing a replacement emulator.
- Compact 168 KiB activation runtime; no full Pandory services, diagnostic capture or rearming marker required.
- No firmware update or permanent firmware modification intended. Activation is temporary and must be repeated after a cold boot.

## Compatibility

Developed and tested on **THEA1200 firmware 1.0.5** with its stock Workbench environment. The original-loader minimal-runtime test was confirmed on physical hardware, including GUI startup and the F9 hotkey; save states and USB output paths were successfully tested during development.

The final v1.0 runtime retains the same native helper binaries and launcher files. The cleanup of test-marker and USB-report handling was verified using host-side tests and independent image readback. A separate physical-hardware smoke test of that exact cleaned image has not been recorded. Other firmware versions and other RGL consoles are not confirmed.

## Requirements

- THEA1200 with a working, initialized stock Workbench installation.
- FAT32-formatted USB drive containing the usual stock Workbench configuration and virtual hard disks.
- The release ZIP.

**Back up your USB drive first**, particularly the Workbench virtual hard disks and configuration files. If the USB drive already has a full Pandory installation, use a separate USB drive or back up its original runtime before proceeding. This release occupies the same runtime filename and is not designed to coexist with the full Pandory runtime.

No separately installed Pandory package is required.

## Installation

1. Confirm that your normal stock Workbench installation boots successfully.
2. Shut the console down normally. Once disk activity has stopped, remove the USB drive and connect it to your computer.
3. Extract the **installation ZIP** directly to the USB drive's root. Merge the folders, keeping existing saved configurations, save states and screenshots. Do not remove your system files or virtual hard disks.
4. Check the layout (other existing files may also be present):

   ```text
   USB root/
   ├── Activate Pandory Services.cfg
   ├── Activate Pandory Services.hdf
   ├── Pandory/
   │   └── .fs/
   │       └── pandory.sqxz
   ├── WB_GUI/
   │   ├── Configurations/
   │   ├── Savestates/
   │   ├── Screenshots/
   │   ├── LICENSES/
   │   ├── README.txt
   │   └── SHA256SUMS.txt
   ├── thea1200_system.uae       (existing)
   ├── thea1200_system.vhd       (existing)
   └── thea1200_work.vhd         (existing)
   ```

5. Safely eject the USB drive and return it to THEA1200.

Keep the original launcher filenames and the `Pandory/.fs/` directory structure intact. These are required by the original launcher.

## Activation and use

1. Start THEA1200 and enter the stock Carousel/USB browser.
2. Select **Activate Pandory Services** from the USB drive.
3. Wait for the short original Pandory loading screen and the return to the stock menu.
4. Select **Switch to Workbench**.
5. The native Amiberry GUI should appear. Click **Start** to boot your usual Workbench installation.
6. Press **F9** to open the GUI again at any time during emulation. Use **Resume** to return.

Run the activation once following each cold boot or full power cycle. There is no need to run Pandory Amiberry Lite or Full first. The blue Pandory loading screen/name are retained because the original launcher is reused unchanged.

### Save states

Press F9, open **Savestates**, and use **Save to Slot** / **Load from Slot** or the file-based save/load buttons. Resume emulation as appropriate.

Save states capture emulator state; they are not backups of your virtual hard disks. Some software and configurations may not restore perfectly, especially if disk contents or attached media have changed since the state was saved. Keep normal game saves and backups as well.

### Custom configurations

The default USB locations are:

| Content | Location |
| --- | --- |
| Amiberry configurations | `WB_GUI/Configurations/` |
| Save states | `WB_GUI/Savestates/` |
| Screenshots | `WB_GUI/Screenshots/` |

Keep all three directories present. If an older custom configuration overrides the GUI hotkey, test with the default profile first, then save a new configuration with F9 retained. Avoid changing the hotkey through the GUI's key-capture control: this caused a return to the stock menu during development.

This mod does not impose a new CPU, FPU, RTG, audio or graphics performance preset; it uses the existing stock launch configuration. Use appropriate hardware settings for your software.

## How it works

The unchanged Team Pandory HDF/CFG provides a temporary launcher. Our minimal runtime stages a small static ARM installer and launch wrapper in RAM. The installer preserves the stock emulator executable and its access permissions, then uses temporary bind mounts to interpose the wrapper. The wrapper recognizes the expected stock Workbench launch, enables the existing GUI, sets F9, and supplies the USB output paths when available. Other launch arguments are preserved; unrecognized launch routes are passed through to the stock emulator.

There is no replacement Amiberry binary, Kickstart ROM, Workbench system image or game in this package. The original launcher may create a temporary RAM log, but our release does not create USB activation logs or run continuous background recording.

## Removing the modification / troubleshooting

- To return to unmodified behavior, shut down normally, disconnect power, and then cold-boot without running the activator.
- To uninstall, remove the two launcher files and the supplied minimal `Pandory/.fs/pandory.sqxz` from the USB drive while the console is off. Keep the WB_GUI folder if it contains your saved data. If a full Pandory runtime was present before installation, restore its backup and any original launcher files.
- If the GUI fails to appear, check the firmware version, all file paths and that the stock Workbench launches normally before activation. Test with the default system configuration.
- Do not overwrite or delete the original Workbench VHDs or its system configuration.
- If you encounter USB corruption, stop testing, back up recoverable data, and check the drive before retrying.

This is an unofficial modification. Back up your data and use at your own risk; support for future firmware or every guest program is not guaranteed.

## Source and credits

The source archive includes our activation scripts, C sources for both ARM helpers, Makefiles, host tests, image-building and verification tools, and the exact prebuilt helper binaries used in this release. The original Team Pandory launcher is not our source code and is distributed in the installation archive separately under the applicable third-party terms.

- **Retro Games Ltd (RGL)** — THEA1200 and the stock firmware/Workbench integration: https://retrogames.biz/support/thea1200/
- **Amiberry and its contributors** — the emulator and its native configuration and save-state functionality: https://github.com/BlitterStudio/amiberry
- **Team Pandory** — the original, unchanged *Activate Pandory Services* HDF and CFG and activation mechanism: https://teampandory.itch.io/pandory1200
- **THEA1200 GUI modification contributors** — minimal activation runtime, native helpers, configuration-path integration, and testing.

Our own code is distributed under the MIT license. The original Pandory launcher is **not** MIT-licensed by this project. The project maintainer has confirmed Team Pandory's permission to redistribute the original HDF and CFG, including the contents of the HDF, in this package. The launcher files remain unchanged, with the original name and branding. Treat these files as third-party material, subject to Team Pandory's applicable terms (see [Pandory1200](https://teampandory.itch.io/pandory1200) and [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/)). The permission confirmed for this release does not imply permission to modify or rename the launcher, commercially redistribute it, or redistribute the full Pandory package. Additional static runtime license notices are included.

This project is independent and is not an official release of RGL, Amiberry or Team Pandory.

This release is provided "as is". Use at your own risk.
