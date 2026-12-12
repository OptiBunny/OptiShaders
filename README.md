# OptiShaders

CRT-style shader presets for **ColecoVision in RetroArch**, using the **Gearcoleco** core.

**v0.9.4 · 63 presets · 9 looks · 720p to 4K**

[**Download v0.9.4 (ZIP)**](https://github.com/OptiBunny/OptiShaders/releases/download/v0.9.4/OptiShaders-ColecoVision-Gearcoleco.zip) · [**Quick start**](#quick-start) · [**Update an existing installation**](docs/USER_GUIDE.md#update-an-existing-installation)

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

## Changes since v0.9.3

v0.9.4 fixes a startup stall that could occur when RetroArch loaded a saved
preset before Gearcoleco reported the picture width. See the
[v0.9.4 release notes](docs/USER_GUIDE.md#whats-new-in-v094).

## Credits and licenses

Presets are adapted from
[RetroCrisis](https://github.com/RetroCrisis/Retro-Crisis-GDV-NTSC), with shared
CRT shaders by guest(r), Dr. Venom, and contributors from
[libretro's Slang collection](https://github.com/libretro/slang-shaders).

OptiShaders includes its presets and five shader stages: two custom signal
stages and modified Guest horizontal-filter, scanline and deconvergence stages.

Keep the supplied license notices with the pack:

[Custom signal stages — MIT](OptiShaders/licenses/Coleco-NTSC-MIT.txt) ·
[RetroCrisis — GPL-3.0](OptiShaders/licenses/RetroCrisis-GPL-3.0.txt) ·
[Guest stages — GPL-2.0-or-later](OptiShaders/licenses/Guest-GPL-2.0.txt)

## Download checksum

The release download and the [tagged repository copy](https://raw.githubusercontent.com/OptiBunny/OptiShaders/v0.9.4/downloads/OptiShaders-ColecoVision-Gearcoleco.zip) share this SHA-256:

```text
561e77671b2ae1584186af07c79a765ed36dfe740070520128eb09c4f085fd23
```
