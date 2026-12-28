<p align="center">
<img width="1472" height="741" alt="behind-the-mask png" src="https://github.com/user-attachments/assets/9ccef7b3-a8ae-4032-87a8-dadebf165b19" />
</p>

# Resident Evil: Gun Survivor — Behind the Mask

**Behind the Mask** is a community patch for the Chinese and Taiwanese Windows release of *Biohazard: Gun Survivor*. It brings the PC version closer to the original PlayStation game while adding support for modern displays, controllers and video playback.

This is **Irrelevant** to the other unreleased so called "Behind The Mask" project, the name is merely derived from a development name already in the files of the game and used internally, the full title is **Gun Survivor Behind The Mask**

[Download the latest stable release](https://github.com/mehrqarox/Resident-Evil-Gun-Survivor-BTM-Release/releases/latest) · [Version archive](#versions) · [Report an issue](https://github.com/mehrqarox/Resident-Evil-Gun-Survivor-BTM-Release/issues)

## Installation

You need an installed copy of the PC game. The patch does not include the game or its executable.

1. Close the game. Back up your game folder, especially `Save` and `config.ini`.
2. Download the **Win32 ZIP** under **Assets** on the [latest release page](https://github.com/mehrqarox/Resident-Evil-Gun-Survivor-BTM-Release/releases/latest). GitHub’s **Source code** archives are not installers.
3. Extract the entire ZIP into the folder containing `gun_bio.exe`. Merge matching folders and replace the older patch files. Check that `d3d8.dll`, `BTMUpdate.exe` and the `FIXRES` folder sit beside the executable.
4. Launch `gun_bio.exe`. Hold **Shift** while launching to open the configuration window if it is hidden.

Keep the five FFmpeg DLLs beside the executable. Copying only `d3d8.dll` can prevent the game from starting.

## Playing the game

- **Display:** Choose a resolution and window mode in the launcher. Enable **Keep Aspect Ratio** to preserve the original proportions on widescreen displays.
- **Artwork:** In **Options → Graphics**, switch **UI Detail** between SD and HD for the warning, title and Save/Load screens. **Model Detail** is independent.
- **Controls:** Open **Controls** in the launcher to remap keyboard and gamepad actions. The patch supports XInput and DualShock 4 controllers, adjustable mouse sensitivity and custom crosshairs.
- **Language:** Choose a menu language in the launcher or under **Options → Language**. Translated in-game text depends on the installed language pack. Missing translations use the original artwork.

> **Photosensitivity warning:** The optional **PS1 Shooting Flash** setting produces a full-screen white flash with each shot. It is off by default.

### Default shortcuts

| Key | Action |
| --- | --- |
| F1 | Open Options |
| F5 / F6 | Open Save / Load |
| Shift + F5 / Shift + F6 | Quick save / quick load |
| F8 | Change display mode |
| F9 | Quit the game |

When transferring saves, copy the entire `Save` folder. The patch stores additional game state in `.QSV` files alongside the original `.SAV` files.

## Updates

The launcher checks for stable releases at startup. You can also select **Check for updates**. The optional updater requires .NET Framework 4.8. It asks before downloading, verifies the ZIP against GitHub’s checksum and waits for the game to close before replacing files. It keeps the previous files in a backup folder.

To change this behavior, edit the existing `[Application]` section of `config.ini`:

| Setting | Effect |
| --- | --- |
| `AutoUpdate=0` | Check for new versions without opening the installer automatically. |
| `CheckForUpdates=0` | Disable startup checks. Manual checks remain available. |

## Versions

| Version | Downloads and release notes |
| --- | --- |
| [1.2.3](https://github.com/mehrqarox/Resident-Evil-Gun-Survivor-BTM-Release/releases/tag/v1.2.3) | Stable Win32 package |
| [1.2 pre-release](https://github.com/mehrqarox/Resident-Evil-Gun-Survivor-BTM-Release/releases/tag/v1.2-pre) | Preview build and English translation package |
| [1.1](https://github.com/mehrqarox/Resident-Evil-Gun-Survivor-BTM-Release/tree/main/archive/1.1) | Archived standard and English editions |
| [1.0](https://github.com/mehrqarox/Resident-Evil-Gun-Survivor-BTM-Release/tree/main/archive/1.0) | Archived original release |

## Troubleshooting

If the launcher does not appear, hold **Shift** from before you start the game. If the game fails to start, check that the ZIP was not extracted into a second folder inside the game directory.

For a reproducible problem, enable **Logging** in the launcher, repeat the steps and review `debug.log` in the game folder. [Open an issue](https://github.com/mehrqarox/Resident-Evil-Gun-Survivor-BTM-Release/issues) with the patch version, Windows version, steps to reproduce and the relevant log excerpt. Remove personal paths and device identifiers before posting.

## Screenshots and videos

<p>
  <img width="962" height="752" alt="image" src="https://github.com/user-attachments/assets/85b15188-03e0-4c3f-bad7-ad3e86058275" />
  <img width="48%" alt="Title menu (Arabic)" src="https://github.com/user-attachments/assets/9340366c-2298-45aa-a771-f09cf7161638" />
  <img width="48%" alt="Title menu (Persian)" src="https://github.com/user-attachments/assets/c4678d44-6d47-4730-b0c8-7cc42d1f6313" />
</p>

[Development video 1](https://youtu.be/u___fNYwvH0) · [Development video 2](https://youtu.be/IuuDPHVQ1iY)

<img width="1282" height="752" alt="image" src="https://github.com/user-attachments/assets/d172540b-a41d-4cb3-a096-294f368f9ca7" />
<img width="1282" height="752" alt="image" src="https://github.com/user-attachments/assets/40b7e04a-92f2-4f54-9d79-deba3c552618" />


## Credits

- **Jacob Qarooni** — Main maintainer. PC integration, menus, save system, controller support and localization.
- **[Giuseppe Marsiglia (Trigger117)](https://github.com/Trigger117)** — Enemy behavior, collisions, player movement, camera, visual effects, input and compatibility fixes.
- **Elisha Riedlinger** — Direct3D wrapper foundation.
- **[Reikaz](https://www.legendsworld.net/webroot/phpBB3/viewtopic.php?p=86314)** — English translation.

## Support

RE:GS-BTM is free of charge, but if you'd like you can always [send a few bucks](https://www.paypal.com/ncp/payment/42LSXP22Z6YCQ) to support my work.

## Disclaimer
Gun Survivor-Behind the Mask is an independent, noncommercial fan project. It is not affiliated with or endorsed by Capcom. The original game and its trademarks belong to their respective owners. See the license and third-party notices included with the patch.
