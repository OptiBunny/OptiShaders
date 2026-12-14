# OptiShaders

CRT-style shader presets for **ColecoVision in RetroArch**, using the **Gearcoleco** core.

**v0.9.6 · 63 presets · 9 looks · 720p to 4K**

[**Download v0.9.6 (ZIP)**](https://github.com/OptiBunny/OptiShaders/releases/download/v0.9.6/OptiShaders-ColecoVision-Gearcoleco.zip) · [**Quick start**](#quick-start) · [**Update an existing installation**](docs/USER_GUIDE.md#update-an-existing-installation)

## Quick start

You need RetroArch with a Slang-compatible video driver, the Gearcoleco core,
the ColecoVision BIOS, a game and the Slang shader collection.
[Set up these prerequisites](docs/USER_GUIDE.md#prerequisites).

1. Download and extract **`OptiShaders-ColecoVision-Gearcoleco.zip`**.
   On the release page, look for that filename under **Assets**. GitHub's
   **Source code** archives and **Code → Download ZIP** contain the repository.
2. In RetroArch, run **Main Menu → Online Updater → Update Slang Shaders**.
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

OptiBunny adapted
[Retro Crisis GDV-NTSC by RetroCrisis](https://github.com/RetroCrisis/Retro-Crisis-GDV-NTSC)
for ColecoVision with Gearcoleco. All 63 modified presets in the **2026-12-13**
revision are licensed under the **GNU General Public License, version 3 (GPLv3)**.
The ZIP includes the full license text and a dated modification notice in
each preset.

The two custom signal stages use the MIT license. The modified Guest
horizontal filter, scanline and deconvergence stages retain GPL-2.0-or-later.
The shared CRT shaders by guest(r), Dr. Venom and contributors come from
[libretro’s Slang collection](https://github.com/libretro/slang-shaders).

Keep the supplied license notices with the pack:

[Custom signal stages — MIT](OptiShaders/licenses/Coleco-NTSC-MIT.txt) ·
[Modified RetroCrisis presets — GPL-3.0](OptiShaders/licenses/RetroCrisis-GPL-3.0.txt) ·
[Guest stages — GPL-2.0-or-later](OptiShaders/licenses/Guest-GPL-2.0.txt)

## Download checksum

Use this SHA-256 to check the downloaded ZIP or the [tagged repository copy](https://raw.githubusercontent.com/OptiBunny/OptiShaders/v0.9.6/downloads/OptiShaders-ColecoVision-Gearcoleco.zip).

```text
1ab1a78400d6fac0458c31aa8680ee9ca7bec0f04a88724a15c3cef3edd855ea
```
