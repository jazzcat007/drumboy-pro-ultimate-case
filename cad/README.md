# Editable CAD

Download the Fusion F3D archive or open the STEP solids in the print package.
The F3D includes the current main shell, dock, and cradle with Fusion history.
Its fitted geometry includes imported solids. Some device dimensions and
clearances live in those solids instead of a single parameter table.

Start with `Full_Size_Unsplit/Upper_Raised_Full.step` and
`Full_Size_Unsplit/Lower_Full.step` for edits spanning the whole enclosure.
Use the assembly STEP files to check mating geometry and the layout-specific
STEP files to preserve an existing seam. Edit a copy and retain the cutouts,
controls, screw axes, and docking datums until you have checked your changes
against the hardware. Rebuild any affected multi-material inlays and review
the resulting toolpaths before printing.

The ChargePad upper and lower STEP solids include both RC2 extrusion changes.
