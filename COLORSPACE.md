# Color spaces

## What the tools measure

All three tools convert the incoming pixel to an **analysis value**: a display-referred (gamma-encoded) code value in the range 0 to 1. Everything is measured on that value:

- **Luma (Y')** is a weighted sum of the encoded R'G'B', using Rec.709 weights by default (0.2126, 0.7152, 0.0722).
- **IRE** is Y' x 100, full range. 0.0 is 0 IRE and 1.0 is 100 IRE. Legal-range (16-235) offsets are not applied.
- **Cb / Cr** are the usual color-difference signals, scaled to roughly +/-0.5. The vectorscope angle is measured counter-clockwise from +Cb with +Cr up. On Rec.709, red sits near 103 degrees and yellow near 175 degrees.
- **Saturation** is `max(R',G',B') - min(R',G',B')`. This equals the pixel's distance to the outer rim of the vectorscope hexagon in the same direction, so 1.0 means on the rim and 0.75 means 75 percent of the way there.

## Input Encoding menu

| Option | Analysis | Output |
|---|---|---|
| Display referred as is | Input values used directly | Same encoding as input |
| Scene linear to Rec709 OETF | Rec.709 OETF applied | Inverse applied, so output matches input |
| Scene linear to sRGB OETF | sRGB OETF applied | Inverse applied |

For display-referred input, Rec.709 and sRGB give identical results because only code values are used.

## Unsupported input

Log encodings (DaVinci Intermediate, LogC, S-Log3, V-Log, ACEScct), ACEScg, PQ and HLG are analysed as if they were display code values. Every IRE band, clip threshold, skin angle and saturation limit is then meaningless. Put a Color Space Transform to Rec.709 / Gamma 2.4 before the node and back after it.

## Other primaries

Set `MN_PRIMARIES` in the `MN COLOR MODULE` block to `MN_PRIMARIES_P3D65` or `MN_PRIMARIES_2020` so luma and Cb/Cr use the right weights. The 123 degree skin line is a Rec.709 vectorscope convention; with other primaries it is no longer the physical skin line, so adjust with Hue Angle.

## Editing the color module

The block between the two `MN COLOR MODULE` markers is identical in all three files. Change it in all three together. Every other function calls into it, so a different working space only needs changes there.

## Out-of-range values

Values below 0 or above 1 are passed through where possible. Scope tools clamp to 0..1 for display but test clipping on the unclamped value.
