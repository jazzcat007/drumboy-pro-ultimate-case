# Splits and editions

Pick one layout across the whole main shell. The upper finish can vary with your
printer or preferred appearance. Within a build, use matching seam geometry.

| Layout | Choose it when | What to print |
| --- | --- | --- |
| `01_Centered` | You want the preferred center seam or a two-tone split | Two uppers and two lowers. The lower seam staggers around the center bolt. |
| `00_Original_Offset` | You prefer the original asymmetry | Two uppers and two lowers. Upper seam is at −20 mm, lower at +17 mm. |
| `02_Mirrored` | You want the opposite offset | Two uppers and two lowers. Upper seam is at +20 mm, lower at −17 mm. |
| `03_Racing_Stripe` | You want a contrasting center stripe | Three upper sections and two lowers. The raised center prints as three islands. Use every island. |
| `Full_Size_Unsplit` | Your bed can fit the whole part with room for supports and any brim | One upper and one lower. The one-piece cradle is also available. Check the sliced footprint. |

| Finish | Choose it when | What changes |
| --- | --- | --- |
| Raised | You want tactile symbols and a single-filament face | Print face up with the supplied supports. |
| Paint fill | You want to hand color the recessed symbols | Use the face-down print. |
| Flush AMS | You want two colors in a smooth face | Print face down with shell and contrasting I/O colors. |
| Clear face, one layer | You want a thin clear skin | 0.20 mm transparent PLA over the face. |
| Clear face, two layers | You want the second layer to overlap the first layer's hatch | 0.40 mm total transparent PLA. Check both clear layers in Preview. |
| Glyph edition | You want the repeating key artwork | Diagonal glyph rows crop naturally around openings and leave the controls, I/O symbols, and front mark legible. One and two clear layers are available. |

For a Glyph build, the intended colors are black shell, red I/O symbols, clear
PLA over the face, and gold glyphs. Dark gray suits the lower and cartridge,
and light gray suits the cradle. Assign the real filament to each slot in your
slicer. Transparent PETG is for the separate LED inserts.

The Directional I/O package adds arrows to the relevant LINE, SYNC, and MIDI
symbols. It supplies centered and full-size alternatives with matching
lower legend files. The optional clamshell microSD key is in the separate
`DrumBoy-Pro-SD-Clamshell-Prototype.zip`; use `DrumBoy_SD_Key_Head_R2/Lower_Slot_Fit_Coupon.stl` before printing its replacement lower. Test base-shell card access separately.
