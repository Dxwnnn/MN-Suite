# MN Suite

Utility tools for DaVinci Resolve, written as DCTL kernels: skin tone balance, clipping detection and RGB min/max scopes that draw directly over your image.

> Independent project. Not affiliated with or endorsed by any other DCTL author or vendor.

| Tool | File | What it does |
|---|---|---|
| Balance | `MN_Balance.dctl` | Shows whether skin tones sit on the skin tone line, how exposure and saturation are distributed, and which areas are neutral. Split views compare against the original. |
| Clipping | `MN_Clipping.dctl` | Marks highlight clipping, shadow clipping and areas reaching full saturation. The background can be darkened. |
| RGB MinMax | `MN_RGB_MinMax.dctl` | RGB and luma parade / waveform over the image, with min/max traces and clipping markers. |

## Install

1. Copy the `.dctl` files into the Resolve LUT folder:
   - Windows: `%AppData%\Blackmagic Design\DaVinci Resolve\Support\LUT`
   - macOS: `~/Library/Application Support/Blackmagic Design/DaVinci Resolve/LUT`
   - Linux: `~/.local/share/DaVinciResolve/LUT`
2. In Resolve, restart or refresh the LUT list.
3. In the Color page, add the **DCTL** OpenFX plugin to a node and pick the tool from its list.

Use these tools on a dedicated node (or a separate node tree) so the overlays never reach your deliverable.

## Read this first: input color space

These tools measure **encoded, display-referred code values**, like a hardware waveform. They cannot detect your color space. Each tool has an **Input Encoding** menu:

| Setting | Use when |
|---|---|
| Display referred as is | The node sees Rec.709 / Gamma 2.4 / Gamma 2.2 / sRGB with Rec.709 primaries, full range. |
| Scene linear to Rec709 OETF | The node sees linear light. Analysis uses the Rec.709 OETF; output is converted back. |
| Scene linear to sRGB OETF | Same, using the sRGB OETF. |

Log (DaVinci Intermediate, LogC, S-Log3, V-Log, ACEScct), ACEScg, PQ and HLG are **not supported**. Add a Color Space Transform to Rec.709 / Gamma 2.4 before the node and back after it. IRE heatmaps and clip thresholds are only meaningful on a display-referred signal. Details: [docs/COLOR_SPACES.md](docs/COLOR_SPACES.md).

## Controls

Full behavior and tunable constants: [docs/TOOLS.md](docs/TOOLS.md).

### Balance
Sliders: Skin Tone Range (0-1, default 0.5), Deviations (0-2, default 1), Hue Angle (-180 to 180, default 0), Split Position (0-1, default 0.5).
Checkboxes: Skin Tone Indicator (on by default), Exposure Heatmap, Saturation Heatmap, Gray Out Non-Skin Areas, Split Horizontally, Split Vertically, Split 4-Way, Highlight Neutrals, Monochrome.

### Clipping
Sliders: White Threshold (default 0.99), Black Threshold (default 0.01), Darken Background (default 0).
Checkboxes: White and Black (on by default), Enhanced Clipping, 4-Way Split, Sat 100% + 75%, Sat 100, Sat Enhanced Clipping, Sat Side-by-Side.

### RGB MinMax
Sliders: Trace Thickness (default 0.05), RGB Opacity (default 0.85), Luma Opacity (default 0.6), Guides Line Opacity (default 0.2), Darken BG (default 0.8).
Checkboxes: RGB Parade (on by default), RGB Parade Clipping, RGB Waveform, RGB Waveform Clipping, RGB Max, Luma Max, Luma Min, Luma Area.

With every checkbox of a tool off (Clipping: White, Black and all Sat options), the node passes the image through unchanged.

## Performance (RGB MinMax)

DCTL pixels cannot share data, so every output pixel scans its source column(s). With the default strides of 1 the result is exact but heavy: fine at HD, slow at UHD. Raise `MN_SAMPLE_STRIDE_Y` (and `MN_SAMPLE_STRIDE_X`) at the top of `MN_RGB_MinMax.dctl` for speed. Strides above 1 can miss a single clipped pixel, so keep them at 1 when verifying clipping.

## Configuration

Constants live at the top of each file as `#define`s: skin line angle, clip modes, saturation thresholds, sampling strides, colors. After editing a DCTL, reload it in Resolve (for example by toggling the node or refreshing the LUT list).

## Known limitations

- Tested against a stub of the DCTL environment; test results from real Resolve versions and GPUs are listed in [CHANGELOG.md](CHANGELOG.md). Untested combinations should be assumed untested.
- `MN_Y_ORIGIN_BOTTOM` assumes pixel row 0 is the bottom row. If scopes or splits are upside-down, set it to 0 in all three files.
- The skin tone line (123 degrees) is defined for Rec.709 Y'CbCr. With other primaries use Hue Angle to compensate.
- Parameter labels containing `%`, `+` or `-` depend on Resolve's label parser.

## License

MIT. See `LICENSE`.
