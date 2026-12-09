# Editable CAD

This folder contains five editable reference STEP solids. It does not contain
the centered split print files named in the build guide. Get those from the
**[complete RC2 Print and STEP ZIP](https://github.com/jazzcat007/drumboy-pro-ultimate-case/releases/download/v1.0.0-rc.2/DrumBoy-Pro-Ultimate-Print-and-STEP.zip)**:
`DrumBoy_Ultimate/01_Centered/Upper_Raised/` and
`DrumBoy_Ultimate/01_Centered/Lower/`.

Download the [Fusion F3D archive](https://github.com/jazzcat007/drumboy-pro-ultimate-case/releases/tag/v1.0.0-rc.2) or open the STEP solids in the print package.
The F3D contains imported solids and earlier Fusion history; it is not a
fully constrained native rebuild. Use the RC2 Print and STEP ZIP as the
manufacturing reference, especially for the ChargePad and microSD relief.
The STEP exports were made with Open CASCADE. Some dimensions and clearances
live in those solids instead of a single parameter table.

In the print ZIP, start with `DrumBoy_Ultimate/Full_Size_Unsplit/Upper_Raised_Full.step`
and `DrumBoy_Ultimate/Full_Size_Unsplit/Lower_Full.step` for edits spanning the
whole enclosure. Copies of these files are also directly in this `cad/` folder.
Use the assembly STEP files to check mating geometry and the layout-specific
STEP files to preserve an existing seam. Edit a copy and retain the cutouts,
controls, screw axes, and docking datums until you have checked your changes
against the hardware. Rebuild any affected multi-material inlays and review
the resulting toolpaths before printing.

The ChargePad upper and lower STEP solids include both RC2 extrusion changes.
