<p align="center">
<img width="1472" height="741" alt="behind-the-mask png" src="https://github.com/user-attachments/assets/9ccef7b3-a8ae-4032-87a8-dadebf165b19" />
</p>

# Resident Evil: Gun Survivor — Behind the Mask

*Resident Evil Survivor* on the original PlayStation was my first love. When I found the rare Chinese and Taiwanese PC release, it was so broken I could barely play it. I love a good challenge, and I genuinely enjoy figuring out what went wrong and bringing this game back to life. That’s why I started **Behind the Mask** and why I’m sharing it with everyone, even the people who were involved in hacking me. Imagine.

— Jacob Qarooni, main maintainer

**Behind the Mask** is a community patch for the Windows release of *Biohazard: Gun Survivor*. You can play with the original camera and PlayStation-style movement or switch to a modern first-person or over-the-shoulder view.

The name comes from *Gun Survivor Behind the Mask*, a development title found in the game files. This patch is unrelated to the other, unreleased project of the same name.

[Download the latest stable release](https://github.com/mehrqarox/Resident-Evil-Gun-Survivor-BTM-Release/releases/latest) · [Version archive](#versions) · [Report an issue](https://github.com/mehrqarox/Resident-Evil-Gun-Survivor-BTM-Release/issues)

## Installation

You need an installed copy of the PC game. Install the Microsoft Visual C++ x86 runtime. The patch does not include the game or its executable.

1. Close the game. Back up your game folder, especially `Save` and `config.ini`.
2. Download the **Win32 ZIP** under **Assets** on the [latest release page](https://github.com/mehrqarox/Resident-Evil-Gun-Survivor-BTM-Release/releases/latest). GitHub’s **Source code** archives are not installers.
3. For manual upgrades from older builds, move your previous `FIXRES` folder outside the game directory first. Extract the complete ZIP beside `gun_bio.exe`, replacing older patch files. Check that `d3d8.dll`, `BTMUpdate.exe` and `FIXRES` are beside the executable. Restore only your own custom files into the new folders.
4. Launch `gun_bio.exe`. Hold **Shift** while launching to open the configuration window if it is hidden.

Keep the five FFmpeg DLLs beside the executable. Copying only `d3d8.dll` can prevent the game from starting.

## Features since 1.0

This is a cumulative guide through **1.2.8**, the latest public build. The [version archive](#versions) links to the original notes and downloads.

### Getting the PC version running

- Start from an installed copy without the original disc check, legacy setup dialog or a pre-existing `GBIO.CFG`. The launcher creates missing settings and can stay hidden on subsequent launches.
- Choose a custom resolution, refresh rate, frame limit, aspect ratio, windowed or borderless fullscreen mode. Center the window, keep it on top, restrict it to the primary monitor or confine the cursor.
- The Direct3D 8 to 9 wrapper improves transparency, compatibility with modern displays and ReShade support. Fixes cover graphics initialization, Alt+Tab, controller detection and closing the game.
- Use the FPS and frame-time display, diagnostic logging and startup or manual update checks. The installer verifies downloads and backs up replaced files.

### PlayStation restoration

- Restored the original gameplay cadence, walking, running, backing up, turning and stopping behavior. Door transitions no longer depend on unrestricted rendering speed.
- Restored PlayStation-style field of view, head bob, the opening wake-up sequence, bite reactions, camera jolts, death zoom, fades and Continue transitions.
- Reworked room boundaries, corners, narrow passages, ramps and character separation. An optional advanced collision mode uses level geometry. Door entry, room transitions and item interaction received additional fixes.
- Restored pursuit, obstacle navigation, attack timing, hit reactions, knockback, falls and recovery. Dogs and crows have animation and sound fixes. Hunters can vault obstacles. Mr. X has revised pursuit, footsteps, attack sounds, contact timing, knockdowns and item drops.
- Improved blood effects and pools, selectable blood color, item glints, translucent shadows, dynamic model shadows and lighting in the library corridor. The optional shooting flash recreates the PlayStation effect.

### Cameras, controls and combat

- Choose the original camera, modern first person or third person. Adjust the field of view per view, aim over Ark’s shoulder, strafe while aiming and use camera collision in tight spaces.
- Remap keyboard and controller actions. XInput and DualShock 4 support includes analog movement, aim sensitivity and inversion, vibration and optional controller speaker audio. Mouse fixes improve response, sensitivity and aim alignment after switching windows.
- Select a crosshair preset or load a custom image, adjust its size and choose a laser color. The optional weapon-mounted laser traces the shot to its impact point.
- Ark has weapon-specific poses, movement, recoil, reloads, damage and grab reactions. The shotgun and grenade launcher have revised models, hand placement and aiming. Grenade impacts have revised blast effects and lighting.

### Models, inventory and artwork

- Set **Model Detail** independently of **UI Detail**. SD, HQ and HD models use lower-detail fallbacks where needed. Ark’s gameplay and cutscene appearances share model assets. Updated skeletal weights improve his jacket and Mr. X’s coat.
- HD UI covers warning and title artwork, Save/Load backgrounds, inventory panels, selection highlights, scroll controls, weapon and ammunition frames and the health monitor.
- Optional real-time 3D previews rotate items during examination and keep equipped weapons in a fixed profile. Shared weapon models carry through gameplay, the inventory, examination and the HUD.
- Experimental graphics options include depth of field, motion blur, anti-aliasing and bloom. Each can be switched off separately.

### Languages, movies and audio

- Choose Arabic, Dutch, English, French, German, Hebrew, Italian, Japanese, Persian, Portuguese, Simplified Chinese or Spanish. The interface supports right-to-left layouts, improved text wrapping and localized prompts.
- Editable language packs cover menus, warnings, save slots, inventory names and descriptions, files, pickup messages and cutscene subtitles. Modern packs live in `FIXRES/TEXT/<language>`. Translation coverage varies by language and build.
- FFmpeg handles AVI and MPEG playback with corrected framing and synchronized sound. Skip individual movies with **Enter** or **Space**, or enable automatic skipping. Adjust music and effects volume separately.

### Saves, extras and modding

- Use 15 save slots, quick save and quick load, autosaves and **Continue**. In-game Options include sound, graphics, controls, gameplay, language and a System tab for resetting or quitting.
- Earn points from defeated enemies and spend them in **Extras → Bonus**. Optional seasonal rewards include Santa hats for Ark and Mr. X.
- The optional debug menu includes room selection, actor and item spawning, free camera, player skin testing, unlimited ammunition and invincibility. Free camera supports keyboard and controller input.
- Replace artwork, audio, text and models in their resource folders. The custom NAB format can bundle skin weights and material maps with a model.

### In development · 1.2.9

These changes are **not included in the 1.2.8 download**:

- **Gallery:** Browse concept art, seven backgrounds and nineteen movies from the game.
- **Dodge:** Hold a movement direction and tap the remappable Dodge action in modern first or third person.
- **Localization:** Translated movie cards and a consolidated text folder for language resources.
- **Interaction:** Corrected the projector’s 35 mm film interaction.

> **Photosensitivity warning:** The optional **PS1 Shooting Flash** setting produces a full-screen white flash with each shot. It is off by default.

## Default shortcuts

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
| [1.2.8](https://github.com/mehrqarox/Resident-Evil-Gun-Survivor-BTM-Release/releases/tag/v1.2.8) | HD inventory, HUD, weapon previews and aiming improvements |
| [1.2.5](https://github.com/mehrqarox/Resident-Evil-Gun-Survivor-BTM-Release/releases/tag/v1.2.5) | X-Mas update: camera modes, character models and rewards |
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

Behind the Mask is free. If you enjoy the project, you can [make a donation](https://www.paypal.com/ncp/payment/42LSXP22Z6YCQ) to support my work.

## Disclaimer

Behind the Mask is an independent, noncommercial fan project. It is not affiliated with or endorsed by Capcom. The original game and its trademarks belong to their respective owners. See the license and third-party notices included with the patch.
