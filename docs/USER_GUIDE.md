# OptiShaders user guide

CRT-style shader presets for **ColecoVision in RetroArch**, using the **Gearcoleco** core.

**v0.9.7 · 49 presets · 7 looks · 720p to 4K**

**Unreleased preview** · The [published v0.9.6 guide](https://github.com/OptiBunny/OptiShaders/blob/v0.9.6/docs/USER_GUIDE.md) covers the nine-look pack.

[Download the current release (v0.9.6)](https://github.com/OptiBunny/OptiShaders/releases/download/v0.9.6/OptiShaders-ColecoVision-Gearcoleco.zip)
· [First-time setup](#prerequisites)
· [Choose a preset](#choose-a-preset)
· [Update an existing installation](#update-an-existing-installation)
· [Troubleshooting](#troubleshooting)
· [What's new in v0.9.7](#whats-new-in-v097)

## Prerequisites

- **RetroArch** with a video driver that supports Slang shaders, such as **vulkan** or **glcore**.
- The **Gearcoleco** core, the **ColecoVision BIOS**, and a game.
- The **Slang shader collection**, installed through RetroArch's shader updater
  or downloaded manually.

OptiShaders includes the adapted RetroCrisis presets and five shader stages.
The Slang collection supplies the remaining shaders and lookup images. You can
skip a separate RetroCrisis installation.

### Set the video driver

Open **Settings → Drivers → Video** and select a Slang-compatible driver. Fully
restart RetroArch after changing it so you can see and load `.slangp` presets.

### Set up Gearcoleco

1. Install **Gearcoleco** through **Main Menu → Online Updater → Core Downloader**,
   or your platform's core-installation method.
2. Put **`colecovision.rom`** in the folder shown under
   **Settings → Directory → System/BIOS**. See the
   [Gearcoleco BIOS instructions](https://docs.libretro.com/library/gearcoleco/#bios).
3. Load a ColecoVision game with Gearcoleco and confirm it runs with shaders disabled.

### Install the shared shaders

Run **Main Menu → Online Updater → Update Slang Shaders** and let it finish.
This installs the shared Guest shaders and lookup images used by OptiShaders.

If the updater is unavailable, download the
[official Slang collection](https://github.com/libretro/slang-shaders) using
**Code → Download ZIP**. In RetroArch, open **Settings → Directory → Video Shader**
to find your shader directory. Extract the collection into `shaders_slang/` there.
If the configured directory is already `shaders_slang/`, extract directly into it.
Check that `shaders_slang/crt/` exists after extraction. An extra
`slang-shaders-master/` folder between them breaks the preset paths.

For more about RetroArch's shader setup, see the
[RetroArch shader guide](https://docs.libretro.com/guides/shaders/).

## Install

For a first installation, complete the [prerequisites](#prerequisites) before copying the pack.

1. Extract the preset pack for the version you are installing.
   On the release page, choose **`OptiShaders-ColecoVision-Gearcoleco.zip`**
   under **Assets**. GitHub's **Source code** archives contain a snapshot of
   the repository. The **Code → Download ZIP** step above applies only to
   the separate Slang collection.
2. Find your shader location under **Settings → Directory → Video Shader**.
   Open the Slang collection folder containing `crt/`, usually named `shaders_slang/`.
3. Copy the **`OptiShaders`** folder from the ZIP into that folder, alongside `crt/`.
   Keep all its subfolders together.

The installed layout should look like this:

```text
shaders_slang/
├── crt/                  # from the Slang shader collection
└── OptiShaders/           # copied from the OptiShaders ZIP
    ├── 720p Steam Deck/
    ├── 1080p Flat/
    ├── 1080p Curved/
    ├── 1440p Flat/
    ├── 1440p Curved/
    ├── 4K Flat/
    ├── 4K Curved/
    ├── shaders/
    ├── licenses/
    └── README.md
```

Use the **folder inside the download ZIP**. An extra level such as
`shaders_slang/OptiShaders/OptiShaders/` will break the shader paths.

## Set up the core and display

These settings target standard NTSC ColecoVision video in Gearcoleco. Start a
game and open **Quick Menu → Core Options** for the Gearcoleco settings below;
some core versions group them under **System** and **Video**.

Open **Settings → Video → Scaling** for RetroArch's aspect ratio and integer
scaling. **Black Frame Insertion** and **Shader Sub-frames** are under
**Settings → Video → Synchronization**.

| Setting | Value |
| --- | --- |
| Gearcoleco: Refresh Rate (restart) | **NTSC (60 Hz)** |
| Gearcoleco: Video Chip (restart), if available | **TMS9918A** |
| Gearcoleco: Overscan | **Top+Bottom** |
| Gearcoleco: Aspect Ratio | **4:3 DAR** |
| RetroArch: Aspect Ratio | **Core Provided** |
| RetroArch: Integer Scale | **On** |
| RetroArch: Integer Scale Axis | **Y (vertical)** |
| RetroArch: Integer Scale Scaling | **Underscale** |
| Black Frame Insertion (BFI) | **Off** |
| Shader Sub-frames | **Off** |

Close and reload the game after changing a setting marked **(restart)**.
For games that require PAL timing or F18A, keep the settings they need; the
240-line setup below describes Gearcoleco's NTSC/TMS output.

Use the core's native output without an additional software video filter. If one
is selected, choose **Settings → Video → Remove Video Filter**.

With NTSC timing, the **TMS9918A** core option, and **Top+Bottom** overscan,
Gearcoleco outputs 240 lines. **Underscale** fits whole multiples of those lines
inside the display without cropping. At 1080p,
this gives a **1280 × 960** game viewport, so borders are expected. Use the
**1080p** preset folder even though the game viewport is 960 pixels high.

## Choose a preset

Choose the folder matching **RetroArch's output resolution**, then **Flat** or
**Curved** where available. The output resolution can differ from your display's
native resolution.

With the 240-line setup above, expect these 4:3 game viewports at each output size:

| Output | Folder names | Game viewport |
| --- | --- | --- |
| 720p | `720p Steam Deck` | 960 × 720 |
| 1080p | `1080p Flat` · `1080p Curved` | 1280 × 960 |
| 1440p | `1440p Flat` · `1440p Curved` | 1920 × 1440 |
| 4K (2160p) | `4K Flat` · `4K Curved` | 2880 × 2160 |

On Steam Deck's built-in **1280 × 800** screen, use **`720p Steam Deck`**.
With the core and display settings above, the game viewport is **960 × 720**,
so borders are expected.

Each folder contains the same seven looks.

| Look | What to expect |
| --- | --- |
| **Clean** | Light filtering with clear detail and separated colour edges. |
| **Dirty** | More analogue texture and colour fringing than Clean. |
| **RGB** | Sharp colour boundaries and CRT scanlines. Bypasses NTSC filtering. |
| **S-Video** | Separates brightness and colour, with softer colour detail than RGB. |
| **Composite** | Softer edges and colour bleed, with the same bloom settings as RGB. |
| **RF** | Extra filtering and delay, with subtle signal noise. |
| **Badly Adjusted** | Stronger colour artifacts, a warmer picture, and slight static skew. |

Open **Quick Menu → Shaders**, turn **Video Shaders** on, and choose
**Load Preset**. For example, the 1080p Flat Composite preset is:

```text
OptiShaders/1080p Flat/OptiShaders - ColecoVision - Composite.slangp
```

Signal effects target NTSC. Appearance and performance vary with the graphics
backend, display, and hardware. Keep SDR/HDR mode and display settings consistent
when comparing looks.

## Save your choice

With the game running and your preset loaded, open **Quick Menu → Shaders**.

1. Make any changes under **Shader Parameters**.
2. Open **Manage Presets** in RetroArch 1.22.2 or **Save Preset** in 1.21.0.
   Turn **Simple Presets** on.
3. Choose where RetroArch should load this look automatically.
   - **Save Core Preset** applies it to every game using Gearcoleco.
   - **Save Content Directory Preset** applies it to games in the current folder
     using Gearcoleco. For example, if you keep ColecoVision and ADAM games in
     separate folders, load a game directly from `ColecoVision/` before saving.
   - **Save Game Preset** applies it to the game you have loaded.

RetroArch identifies a content directory by its final folder name. If both
`ColecoVision/Games/` and `ADAM/Games/` contain games loaded with Gearcoleco,
both use the folder preset named `Games`. Use distinct folder names for separate
folder presets, or save a game preset for individual exceptions.

Within each preset storage location, RetroArch checks **Game**, **Content Directory**,
**Core**, then **Global**. It uses the first match. If a game keeps loading a different look, open **Manage Presets**
in 1.22.2 or **Remove Preset** in 1.21.0 while the game is running.
**Remove Game Preset** and **Remove Content Directory Preset** appear when the
corresponding override exists. Remove only the override you no longer want.

Save again after making further parameter changes.

Simple Presets keep parameter changes while referencing the supplied preset.
Changing the shader chain makes RetroArch save a full preset even when **Simple
Presets** is on. Keep that full preset separately and review its stage references
when updating; reloading a supplied preset does not retain custom chain edits.
See [RetroArch's preset guidance](https://docs.libretro.com/guides/shaders/#simple-presets-vs-full-presets).

## Adjust the shader

Open **Quick Menu → Shaders → Shader Parameters** after loading a preset.
These controls adjust the custom signal effects and persistence:

| Control | Supplied setting | Adjustment |
| --- | --- | --- |
| **Coleco experimental board response** | RF: **0.5**; other encoded looks: **0** | Controls the added RF filtering and delay. Set to **0** to disable this effect. |
| **Coleco static picture skew (native pixels)** | Badly Adjusted: **0.5** | Set to **0** for straight picture geometry. |
| **Afterglow Strength** | Depends on the preset | Set to **0** to disable persistence. |

Leave **Coleco RGB geometry pass** at its supplied value: **0** for Clean/S-Video
and **1** for Badly Adjusted. It selects the operation rather than its strength.

The shader's **Integer Scaling: Odd:Y, Even:'X'+Y** control is separate from
RetroArch's integer-scaling setting. Values **1** and **2** fit whole multiples
of the game's native height; when even one multiple is too tall, they use a
fractional fit to keep the complete picture. Values **3** and **4** keep their
overscale behavior and may crop. The supplied value of **0** disables this
additional shader scaling.

[Save your preset](#save-your-choice) to keep the changes.

## Update an existing installation

**Moving from v0.9.6 or earlier?** The supplied **RGB** and **Composite**
presets now use the former **RGB 100** and **Composite 100** profiles. Simple
presets referencing the short names will load the new looks. References to
files ending in `100.slangp` will need updating. Full presets keep their own
passes and settings.

To keep the old looks available, rename the old folder to `OptiShaders-0.9.6`
alongside `crt/` before installing the preview. Keeping it at that level
preserves the relative paths to the shared shaders. Reload any old looks
from the renamed folder and save them again at their original scope.

1. Back up edited pack files and saved OptiShaders presets. For each automatic
   preset, record its scope. For each manually named preset, record its filename
   and folder. Automatic presets normally live in RetroArch's configuration
   directory, and named presets normally use the **Video Shader** directory. See
   [RetroArch's preset storage guidance](https://docs.libretro.com/guides/shaders/#shader-presets).
2. If you haven’t renamed the old folder, move it to your backup location.
   Copy the complete new **`OptiShaders`** folder, including its licenses,
   alongside `crt/`. Merging the folders leaves old `100.slangp` files in the menu.
3. Load each look you want to update. Choose **RGB** for an old **RGB 100**
   save or **Composite** for an old **Composite 100** save.
   - If you **edited shader passes or their order**, keep the backed-up full
     preset. Load the matching updated preset and use the backup as a reference
     to rebuild your custom chain and parameters. Check the stage paths and test
     the result before replacing a saved preset.
   - If you **kept the supplied shader chain**, load the matching updated preset,
     reapply any parameter changes, and turn **Simple Presets** on.
4. Save and check each restored look the same way you used it before.
   - **Automatic preset.** In the [preset menu](#save-your-choice), save at its
     original **Global**, **Core**, **Content Directory** or **Game** scope.
     Reload an affected game and check which look loads at startup.
   - **Manually named preset.** Use **Manage Presets → Save Preset As** (1.22.2)
     or **Save Preset → Save Shader Preset As** (1.21.0) to save the restored
     preset under its original filename and path. Open **Quick Menu → Shaders →
     Load Preset** and select that file to check it.
   Keep the backup until you have verified the restored look.

**Update Slang Shaders** refreshes the shared collection. Install the full
OptiShaders ZIP to update the bundled shaders too. If you use a custom full
preset, check these three paths inside the installed `OptiShaders/` folder.

- The horizontal filter uses `shaders/optishaders-guest-ntsc-pass1.slang`.
- The scanline stage uses `shaders/optishaders-guest-ntsc-pass2.slang`.
- The CRT mask uses `shaders/optishaders-guest-deconvergence-ntsc.slang`.

Older full presets can also retain earlier NTSC stage paths or omit the field
and RF noise counter settings.

Saved presets refer to shader files by path. If you move the pack, follow steps
3–4 using the new location.

When moving or backing up RetroArch, keep the pack, shared shader collection,
and saved presets together.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| A `.slangp` preset is missing from the file picker | [Choose a Slang-compatible video driver](#set-the-video-driver), then restart RetroArch. |
| A file under `OptiShaders/shaders/` is missing | [Restore the pack](#update-an-existing-installation) from the OptiShaders ZIP. RetroArch's updater cannot replace these five files. |
| A file under `crt/` or a lookup image (LUT) is missing | [Update the shared Slang shaders](#install-the-shared-shaders) and check the [folder layout](#install). |
| Gearcoleco will not start the game | Test with shaders disabled. Check `colecovision.rom` and the configured **System/BIOS** directory. |
| A saved preset fails after an update or move | Use the [update steps](#update-an-existing-installation) for your saved look. If you edited the shader chain, keep its backed-up full preset while rebuilding it. |
| A saved preset stalls when a game starts, but loads manually | Check the [installed horizontal filter and automatic shader delay](#saved-preset-stalls-at-startup). |
| One game or folder uses the wrong look | Check its saved game or content-directory preset; either can override the core preset. See [saving and overrides](#save-your-choice). |
| The picture is stretched or sized incorrectly | Check the [core and display settings](#set-up-the-core-and-display) and choose the folder matching your output resolution. |
| There are borders above and below the image at 1080p | This is expected with the recommended **Underscale** setting: the 240-line source fits at 960 pixels high. |
| Moving objects leave an afterglow you want to turn off | Set **Afterglow Strength** to **0**, then save the preset. |

If only a saved preset fails, load the matching supplied preset directly from
`OptiShaders/` before changing any overrides. If it loads, [check the saved
preset's paths](#update-an-existing-installation). If both fail, check which
folder contains the missing file.

Shared dependencies belong under
`crt/shaders/guest/advanced/` and `crt/shaders/guest/hd/`, with lookup images in
`advanced/lut/`. The included stages are:

- `OptiShaders/shaders/optishaders-colecovision-ntsc-pass1.slang`
- `OptiShaders/shaders/optishaders-colecovision-yc-pass1.slang`
- `OptiShaders/shaders/optishaders-guest-ntsc-pass1.slang`
- `OptiShaders/shaders/optishaders-guest-ntsc-pass2.slang`
- `OptiShaders/shaders/optishaders-guest-deconvergence-ntsc.slang`

### Saved preset stalls at startup

If a preset loads manually but stalls when a game starts, first check that the
saved preset uses the pack’s current horizontal filter. See the [update steps](#update-an-existing-installation).
If you set a delay to work around this stall, you can try **0 ms** again after updating.

If you still see a stall, try the 100 ms workaround in RetroArch.

1. Start RetroArch without loading a game.
2. Enable **Settings → User Interface → Show Advanced Settings**.
3. Set **Settings → Video → Auto-Shader Delay** to **100 ms**.
4. Load the game again. Save your RetroArch configuration to keep the setting.

This can give the core time to initialize before RetroArch applies the saved shader.

## What's new in v0.9.7

- **Seven looks per folder.** The previous RGB looked too much like Clean,
  and the previous Composite looked too much like Dirty. We kept the more
  distinctive **RGB 100** and **Composite 100** profiles and shortened their
  names to **RGB** and **Composite**.
- **Less bloom on Composite.** Bright lettering and highlights now use the
  same bloom settings as RGB. Composite keeps its softer edges and colour bleed.

If you saved one of these looks in RetroArch, follow the
[update steps](#update-an-existing-installation) to load it under the new name.

## Changes in earlier releases

### What's new in v0.9.6

- **Horizontal Blur Sigma.** At high settings, a light edge could turn dark
  before getting lighter again. The filter now uses a smoother transition
  when its weights would reverse the edge.
- **Rolling Scanlines.** The brightness profile now travels with each line.
  At very slow speeds saved between slider steps, the scanlines move while
  the picture stays still.
- **Half-resolution edges.** With **Internal Resolution Y** set to **0.5** and
  **No-scanline mode** enabled, adjacent rows now blend in the correct order.
- **Preset credits.** Each preset now includes a dated modification notice
  and the path to the supplied GPLv3 license.

All 63 presets keep their settings. If you've saved a custom look, follow
the [update steps](https://github.com/OptiBunny/OptiShaders/blob/v0.9.6/docs/USER_GUIDE.md#update-an-existing-installation) before replacing any files.

To check the preset version, open a supplied `.slangp` file in a text editor.
Its first line starts with `# OptiShaders ColecoVision v0.9.6;`. The header
identifies the preset only. To check for a partial update, compare the three
[shader files listed in the update steps](https://github.com/OptiBunny/OptiShaders/blob/v0.9.6/docs/USER_GUIDE.md#update-an-existing-installation)
with the matching files from a freshly extracted ZIP.

### What's new in v0.9.5

- **Horizontal Blur Sigma.** Some settings could turn a small change in grey
  into a bright or dark stripe. The horizontal filter now keeps those
  transitions smooth when its weights nearly cancel.
- **BGR stripes.** With **CRT Mask** set to **10–14**, choosing **BGR** in
  **Mask Layout** now swaps the red and blue stripes while keeping green in
  place.
- **CRT Mask Zoom.** With **CRT Mask** set to **3**, the colour pattern now
  stays aligned across each row as you change the zoom. At **CRT Mask Size**
  **1**, a zoomed pattern may shift by one mask column to restore alignment.

### What's new in v0.9.4

- Fixed a startup stall in RetroArch 1.22.2 when **Auto-Shader Delay** is
  **0 ms** and a saved preset loads before Gearcoleco reports the picture width.
  The shader now skips horizontal filtering until the core supplies a nonzero width.

### What's new in v0.9.3

- When the slot mask is enabled, **Slot Mask Height** at **3** now spaces its
  dark rows evenly. An extra dark row could appear on some renderers.
- When the NTSC encoder is active, solid colours keep their hue with
  **Speedup w. higher Internal Res.** set to **3**.

The 63 supplied presets leave the slot mask off. Presets that use the NTSC
encoder use speedup **1**. Both fixes apply when you change those settings.

### What's new in v0.9.2

- Fixed colour bleeding from **Bloom** into **Glow** when a colour-channel offset
  is active and **Deconvergence Strength** is below **1.0**.
- Fixed a thin processed strip at the right edge at high resolutions. **Show
  Original Image** at **1.0 (100%)** now shows the original image across the full
  width. Fractional settings retain their previous split position.

### v0.9.1 and earlier

- Keeps **NTSC RF Noise** active when the frame counter becomes large. The RF
  look enables this noise by default; the same correction applies when you
  enable it in the other NTSC signal looks. **RGB** and **RGB 100** are unchanged.
- RF noise now uses a repeating **65,536-frame seed cycle**. The first 65,536
  frame seeds and the noise controls are unchanged. Reload a supplied preset
  after updating so the new setting is included.

The pack also includes these earlier fixes:

- Corrects **Rolling Scanlines** phase when the frame counter becomes large,
  preserving motion and the scanline position within each row. Both directions
  and saved fractional speeds remain supported. All supplied presets keep this
  optional effect at **0**.

- Keeps odd/even fields alternating in enabled normal **Interlace Mode** settings
  (**1–3** and **6**) when the frame counter becomes large. Supplied presets keep
  this control at **0** (off); interpolation modes **4–5** are unchanged. Reload
  a supplied preset when updating so its new field-counter setting is included.

- Keeps optional **Hum Bar** motion at the intended phase when the frame counter
  becomes large. The correction covers **Hum Bar Speed** settings from **5** to
  **200**, including saved fractional values. The intensity and direction
  controls are unchanged, and all supplied presets leave this effect at **0**.

- Prevents repeated frames in animated **Add Noise** when the frame counter
  becomes large. This affects positive noise amounts in both **Colored** and
  **Luma** modes. Negative amounts keep their fixed pattern, and all supplied
  presets still leave this optional effect at **0**.

- Keeps the mask-width table lookup in range when **CRT Mask** is disabled
  (value **-1**), including all nine supplied Steam Deck presets. The disabled
  mask control and all enabled mask selections retain their behavior.

- Keeps bloom and positive halation calculations defined at high custom
  **Bright Boost Dark Pixels** or **Bright Boost Bright Pixels** settings.
  Negative light contributions are bounded at zero before gamma conversion.
  The supplied presets and their default settings are unchanged.

- Prevents bright corner artefacts and undefined pixels when custom vertical
  shift or negative overscan settings move the picture away from the viewport
  edges. Supplied preset settings are unchanged.

- Keeps the complete image visible when shader **Integer Scaling** is **1** or
  **2** and the viewport becomes shorter than the game image. Both affected
  stages now use fractional scaling in that case, avoiding undefined sampling.
  All supplied presets use **0**, which is unchanged.

- Fixes horizontal cropping when **Speedup w. higher Internal Res.** is set to
  **2**, **3**, or **4** in the seven looks that use signal encoding. Previously,
  setting it to **2**, for example, stretched the left half across the screen.
  All supplied presets use **1**. The **RGB** and **RGB 100** looks bypass encoding.

This version includes the earlier corrections to scanline rendering and
horizontal filtering, including **Sharpness Definition** at **0**. For an
existing installation, follow the [update steps](#update-an-existing-installation).

## Credits and licenses

OptiBunny adapted
[Retro Crisis GDV-NTSC by RetroCrisis](https://github.com/RetroCrisis/Retro-Crisis-GDV-NTSC)
for ColecoVision with Gearcoleco. The RGB and Composite looks use the NES 100
profiles. The other five use the MSX profiles. All 49 modified presets
are licensed under the **GNU General Public License, version 3 (GPLv3)**.

The shared CRT shaders by guest(r), Dr. Venom and contributors come from
[libretro’s Slang collection](https://github.com/libretro/slang-shaders).

The three bundled Guest stages include OptiShaders changes for scanline
boundaries, extreme scanline settings, zero horizontal-filter weight sums,
**Sharpness Definition** set to **0**, integer scaling in small viewports,
bloom/halation power inputs at high brightness boosts, disabled-mask table
lookup bounds, and animated-noise phase precision at large frame counters.
They retain their upstream copyright notices and GPL-2.0-or-later license. The
two custom signal stages use the supplied MIT license.

Keep the supplied license notices with the pack:

[Custom signal stages — MIT](../OptiShaders/licenses/Coleco-NTSC-MIT.txt) ·
[Modified RetroCrisis presets — GPL-3.0](../OptiShaders/licenses/RetroCrisis-GPL-3.0.txt) ·
[Guest stages — GPL-2.0-or-later](../OptiShaders/licenses/Guest-GPL-2.0.txt)
