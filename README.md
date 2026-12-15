# OptiShaders

CRT-style shader presets for **ColecoVision in RetroArch**, using the **Gearcoleco** core.

**v0.9.6 · 63 presets · 9 looks · 720p to 4K**

[**Download v0.9.6 (ZIP)**](https://github.com/OptiBunny/OptiShaders/releases/download/v0.9.6/OptiShaders-ColecoVision-Gearcoleco.zip) · [**Quick start**](#quick-start) · [**Update an existing installation**](docs/USER_GUIDE.md#update-an-existing-installation)

## Shader requirements

OptiShaders uses **CRT Guest Advanced NTSC** shaders and lookup textures from
[libretro’s Slang shader collection](https://github.com/libretro/slang-shaders).
RetroArch may already include these files. The OptiShaders ZIP supplies the
adapted presets and five shader stages. No separate RetroCrisis installation
is required.

## Quick start

You need RetroArch with a Slang-compatible video driver, the Gearcoleco core,
the ColecoVision BIOS and a game.
[Set up these prerequisites](docs/USER_GUIDE.md#prerequisites).

1. Download and extract **`OptiShaders-ColecoVision-Gearcoleco.zip`**.
   On the release page, look for that filename under **Assets**. GitHub's
   **Source code** archives and **Code → Download ZIP** contain the repository.
2. To install or update the shared shaders in RetroArch, select
   **Main Menu → Online Updater → Update Slang Shaders**.
   If the updater is unavailable, use the [manual installation steps](docs/USER_GUIDE.md#install-the-shared-shaders).
3. Copy the **`OptiShaders`** folder from the ZIP into `shaders_slang/`, alongside
   `crt/`. See [where to install it](docs/USER_GUIDE.md#install).
4. Start a ColecoVision game with Gearcoleco and apply the
   [core and display settings](docs/USER_GUIDE.md#set-up-the-core-and-display).
5. Open **Quick Menu → Shaders**, turn **Video Shaders** on, and choose
   **Load Preset**. Pick a preset from the folder matching your
   [output resolution](docs/USER_GUIDE.md#choose-a-preset).
6. Open **Manage Presets** (RetroArch 1.22.2) or **Save Preset** (1.21.0).
   Turn **Simple Presets** on and choose **Save Core Preset** to use this look
   with Gearcoleco. See [saving by core, folder or game](docs/USER_GUIDE.md#save-your-choice).

## Choose your look

Each resolution folder includes **Clean, Dirty, RGB, S-Video, Composite, RF,
Badly Adjusted, RGB 100, and Composite 100**.

Choose from **720p**, **1080p**, **1440p**, or **4K** presets, with **Flat** and
**Curved** versions at 1080p and above. Signal effects target NTSC.

[Compare all nine looks](docs/USER_GUIDE.md#choose-a-preset) in the user guide.

## Changes since v0.9.5

v0.9.6 smooths edges at high blur settings and keeps the picture steady
under slowly rolling scanlines. It also corrects row blending at half
internal resolution with scanlines off. All 63 presets keep their settings.
[See what changed](docs/USER_GUIDE.md#whats-new-in-v096).

## Credits and licenses

### Adapted from RetroCrisis

OptiBunny adapted [Retro Crisis GDV-NTSC by RetroCrisis](https://github.com/RetroCrisis/Retro-Crisis-GDV-NTSC)
for ColecoVision with Gearcoleco. The **MSX** profiles provided the starting
point for Clean, Dirty, RGB, S-Video, Composite, RF and Badly Adjusted.
**RGB 100** and **Composite 100** were adapted from the corresponding
**NES** profiles.
These profiles shaped the phosphor masks, scanlines, beam widths, gamma,
glow and bloom.

### Developed for OptiShaders

- The custom **NTSC encoder** uses the console’s video timing.
- The custom **Y/C stage** keeps brightness and colour separate for Clean
  and S-Video.
- OptiBunny tuned colour, sharpness and signal processing for ColecoVision
  across nine looks and seven display configurations.
- Changes to **three Guest shader stages** correct filtering artifacts,
  improve numerical stability and fix scanline and CRT mask rendering.

Thanks to RetroCrisis, guest(r), Dr. Venom and the Libretro shader community.

### Licensing

| Component | License |
|---|---|
| All 63 preset files | [Modified RetroCrisis presets — GPL-3.0](OptiShaders/licenses/RetroCrisis-GPL-3.0.txt) |
| Horizontal filter, scanlines and deconvergence | [Guest stages — GPL-2.0-or-later](OptiShaders/licenses/Guest-GPL-2.0.txt) |
| ColecoVision NTSC encoder and Y/C stage | [Custom signal stages — MIT](OptiShaders/licenses/Coleco-NTSC-MIT.txt) |

Each preset credits RetroCrisis and dates the modifications to **2026-12-13**.
Keep the full license texts, copyright notices and dated modification notices
with the pack.

## Download checksum

Use this SHA-256 to check the downloaded ZIP or the [tagged repository copy](https://raw.githubusercontent.com/OptiBunny/OptiShaders/v0.9.6/downloads/OptiShaders-ColecoVision-Gearcoleco.zip).

```text
1ab1a78400d6fac0458c31aa8680ee9ca7bec0f04a88724a15c3cef3edd855ea
```
