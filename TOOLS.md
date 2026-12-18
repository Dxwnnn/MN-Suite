# Tool reference

Each tool's tunable constants are `#define`s near the top of its file.

## Balance (`MN_Balance.dctl`)

**Skin mask.** A pixel is skin when it passes three soft tests: its vectorscope angle is within a band around the skin line, its chroma radius is within a window, and its chroma is high enough for the hue to mean anything.

| Control | Behavior |
|---|---|
| Skin Tone Range | Maps 0-1 to a band half-width of 0-30 degrees (default 0.5 = +/-15). |
| Deviations | Chroma tolerance. Accepts chroma radius within 0.11 +/- Deviations x 0.05. |
| Hue Angle | Added to the 123 degree skin line. |
| Skin Tone Indicator | Overlays green on matching pixels (65 percent opacity). |
| Exposure Heatmap | False color on Y' IRE bands (below). |
| Saturation Heatmap | Ramp: deep blue (0), cyan, green, yellow, red (1). |
| Both heatmaps | 50/50 blend. |
| Gray Out Non-Skin Areas | Desaturates everything outside the mask. |
| Highlight Neutrals | Blue overlay where saturation is below 0.02. |
| Monochrome | Greys the base layer. Overlays stay colored (`MN_MONO_AFFECTS_OVERLAYS` changes this). |
| Split Horizontally / Vertically | Original on the left / top, result on the right / bottom, divided at Split Position (`MN_SPLIT_HORIZONTAL_IS_LEFT_RIGHT` swaps them). |
| Split 4-Way | Top-left original, top-right exposure heatmap, bottom-left saturation heatmap, bottom-right skin mask. Crossing at Split Position. |

Split priority: 4-Way, then left/right, then top/bottom.

Exposure bands (IRE): 0-2 purple, 2-10 blue, 10-25 cyan, 25-40 green, 40-55 grey (image luma), 55-70 pink, 70-85 yellow, 85-97 orange, 97+ red.

## Clipping (`MN_Clipping.dctl`)

**Clip definitions.** White: any channel at or above White Threshold (`MN_WHITE_MODE`). Black: all channels at or below Black Threshold (`MN_BLACK_MODE`). Modes: luma, any channel, all channels.

| Control | Behavior |
|---|---|
| White / Black | Red / blue indicators at 60 percent opacity. |
| Enhanced Clipping | Solid indicators; the rest of the image is shown in greyscale. |
| Darken Background | Dims everything that is not flagged. |
| 4-Way Split | Original, white clipping, black clipping, combined. Ignores the White/Black checkboxes. |
| Sat 100% + 75% | Magenta where saturation is at least 0.995, yellow from 0.75. |
| Sat 100 | Magenta only. |
| Sat Enhanced Clipping | Solid sat indicators on a greyscale background. |
| Sat Side-by-Side | Original on the left, saturation view on the right, each squeezed to half width. With no Sat mode ticked it shows 100% + 75%. |

Priority: Sat Side-by-Side, then 4-Way Split, then normal view. When indicators overlap, later wins: 75 percent, 100 percent, black, white.

## RGB MinMax (`MN_RGB_MinMax.dctl`)

The scope is drawn over the image; the image is darkened by Darken BG. The horizontal axis is image position, the vertical axis is value (bottom 0, top 1). Guides mark 0, 25, 50, 75 and 100 percent.

| Control | Behavior |
|---|---|
| RGB Parade | Three panels R, G, B side by side. Each scope column covers 3 source columns. Shows brightness proportional to how many pixels share that level. |
| RGB Waveform | One full-width panel; R, G and B add together. Each scope column is exactly one source column. |
| RGB Parade Clipping / Waveform Clipping | Bands at the top (highs) and bottom (lows) lit when any sampled pixel in the column reaches the limit. Color shows which channels clipped. Needs at least 2 rows. |
| RGB Max | Per-column maximum of each channel as a line. |
| Luma Max / Luma Min | Per-column maximum / minimum of Y' as lines. |
| Luma Area | Fills the band between Luma Min and Luma Max. |
| Trace Thickness | Width of the line traces as a fraction of image height (0.05 = 5 percent). Soft edged. |
| RGB / Luma Opacity | Opacity of RGB and luma elements. |

Layout priority: if RGB Parade or RGB Parade Clipping is on, the parade layout is used; otherwise the waveform layout.

Sampling constants: `MN_SAMPLE_STRIDE_Y`, `MN_SAMPLE_STRIDE_X` (1 = exact), `MN_WF_GAIN` (waveform brightness), `MN_CLIP_HI` / `MN_CLIP_LO` (clip limits), `MN_CLIP_BAND` (marker band height).
