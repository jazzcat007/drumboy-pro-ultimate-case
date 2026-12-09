# DrumBoy Pro — Ultimate magnetic case

## Which files to use

Download the **Print and STEP ZIP** from the latest release and open its
`DrumBoy_Ultimate` folder. The repository's `cad/` folder contains five
reference STEP masters, not the full printable set. The Fusion F3D is a
separate release download. For printing, use the STL or 3MF files in the ZIP;
STEP files are editable solids and assembly views are for inspection.

For a centered raised build, the actual four shell files are:

| Part | X1 Carbon project in the print ZIP |
| --- | --- |
| Upper left | `01_Centered/Upper_Raised/Upper_Left_X1C.3mf` |
| Upper right | `01_Centered/Upper_Raised/Upper_Right_X1C.3mf` |
| Lower left | `01_Centered/Lower/Lower_Left_X1C.3mf` |
| Lower right | `01_Centered/Lower/Lower_Right_X1C.3mf` |

Those upper STEP solids live in `01_Centered/STEP_Parts/`; the lower STEP
solids live beside the lower print files. Other upper finishes are alternative
prints of the same upper shell. Do not print every finish. `Glyph_Edition` is
a separate top-level folder in `DrumBoy_Ultimate`, not inside `01_Centered`.

Use `01_Centered` for the preferred middle split. Print both lower halves and both upper halves from ONE finish folder. The staggered lower seam keeps the center bolt hole intact. The magnetic connection, straight rear lip and fitted internal dimensions reflect the current RC2 CAD; physical validation of the latest changes is still underway.

## Choose the layout

| Folder | Layout |
| --- | --- |
| `01_Centered` | Stepped middle upper joint and staggered lower joint |
| `00_Original_Offset` | Upper split −20 mm, lower +17 mm |
| `02_Mirrored` | Upper split +20 mm, lower −17 mm |
| `03_Racing_Stripe` | Three upper sections and two lower halves |

The racing stripe center has three separate islands around the controls. Print every center island for the raised edition. Other finishes contain the islands together in one multipart project. Keep their relative placement when assembling.

Optional registration: `01_Centered/Optional_Registration/Diamond_Keys_Print_4.stl` contains FOUR keys. Two are needed; two are spares. Leave sockets empty if the fit binds. Align the dry seam before gluing.

## Choose the finish

| Folder | Finish and orientation |
| --- | --- |
| `Upper_Raised` | Raised I/O symbols, face up, normal snug supports |
| `Upper_Paint_Face_Down` | Recessed symbols for paint filling, face down |
| `Upper_Flush_AMS` | Two-color flush face, face down |
| `Upper_One_Layer_Clear` | One 0.20 mm transparent face layer |
| `Upper_Two_Layer_Clear` | Two 0.20 mm transparent face layers |
| `Glyph_Edition/<layout>/Clear_1_Layer` | Separate decorative edition, one transparent layer |
| `Glyph_Edition/<layout>/Clear_2_Layer` | Separate decorative edition, two transparent layers |

The decorative edition uses a fixed 30° diagonal grid of the manufacturer's key glyphs. The repeat is cropped at openings and masked around I/O symbols and the front rabbit mark. It does not represent current menu functions.

AMS assignments: **1 shell PLA, 2 contrasting I/O PLA, 3 transparent PLA, 4 decorative glyph PLA** (slot 4 only for the decorative edition). Assign the actual materials and build plate before slicing. The white preview color for slot 3 represents transparent filament. Keep 0.20 mm layers and the provided face-down placement. Optical clarity depends on filament and plate; renders show an ideal clear skin. TPU and PETG are not substituted for this clear PLA face in the supplied profiles.

The **lower** STL/`_X1C.3mf` versions have a shallow 0.4 mm recessed rear I/O legend and DrumBoy Pro wordmark. Use `Lower_*_Legend_AMS.3mf` for a flush contrasting inlay instead. Choose either plain or inlaid lower for each half. The shallow engraving itself requires no added support; the lower's existing pockets still use the supplied supports.

## Print and assemble

One large shell part per X1 Carbon plate. Profiles use a 0.4 mm nozzle, 0.20 mm layers and three walls. Review Preview after changing filament assignments. Raised shells use normal snug support; face-down shell projects use build-plate-only supports for local geometry. Three plain lower-left profiles use normal snug supports with support on the model allowed to reach the local overhang; retain the supplied profile. Do not assume every internal feature is support-free.

Retain the main device's acrylic, PCB stack, standoffs and rubber risers. The planned main case fasteners are nine M3 × 20 mm cylindrical socket-head screws from the top, with matching hex nuts in the lower wells. Dry-fit every location and check engagement before final tightening; the CAD models the holes and wells, not the supplied hardware. Fit the slider and check full travel before tightening. New chamfered shoulders protect its outer thumb pad while leaving finger access. A small `Fit_First/Switch_Guard` set allows this change to be tested separately. `Fit_First/CODE_Backplane_Coupon.3mf` tests the corrected CODE opening and its neighboring jack. The older magnetic dock gauge only tests the docking region.

The CODE connector opening is aligned with J3 (X = −59.5 mm). Check the actual plug with the CODE fit coupon and again with the ChargePad docked; the usable opening varies where it meets the dock-pocket wall. The main underside stays flat. Each of its four adhesive-foot recesses is Ø13 mm and 1.6 mm deep. Rear decoration is recessed or flush. The original magnetic dock and tight upper lip are retained. Clear the nut wells and magnet pockets before assembly.

## Accessories

- `ChargePad`: the angled upper and magnetic lower. The rear acrylic and feet are removed; retain the PCB stack/posts and original lower screws. Battery stays exposed. RC2 adds material to the upper and lower cartridge shells at their end regions; the new fit has CAD checks but still needs a physical print check. Dry-fit both printed halves, then check the side-wall openings, magnetic docking, USB-C seating, switch access, and cradle storage.
- `Magnetic_USB_C_Cover`: the approved sculpted cover with tapered ends, flared USB-C opening and grip grooves, using the same magnetic attachment.
- `Desk_Cradle_Contoured_12deg`: the contoured drop-in cradle with a larger storage bay and optional ChargePad tray. See [contoured cradle printing and assembly](CONTOURED-CRADLE.md).
- `Desk_Cradle_12deg` (flush deck option): print left and right for the X1 Carbon. The doorless storage pocket fits a removable ChargePad insert. The perimeter is smooth. Four recessed foot wells, two optional inboard locators and flush plugs are included. See [cradle printing and assembly](FLUSH-CRADLE.md).
- `Full_Size_Unsplit`: one-piece upper, lower and cradle, including raised, paint-fill, AMS and clearcoat options. See [larger-bed printing](LARGE-BED.md).
- `Accessories/LED_Light_Pipes`: transparent PETG, extended robust inserts, 10 mm overall with light press-fit ribs. The design clears the LEDs; do not force an insert against electronics.
- `Accessories/Optional_Port_Braces`: one-piece support or curved pair plus USB-C brace. Follow the included installation notes.
- `Accessories/Optional_Knob_Caps`: existing facet/flute options and fit trials.

Magnet pockets are Ø6.30 × 3.05 mm for the supplied nominal Ø6 mm discs just under 3 mm thick. Two magnets in the main case, two in the ChargePad and two in the optional cover. Check polarity against the actual host before fixing them, and keep faces flush.

`Assembly` STEP files are for inspection, not plate-sized print jobs. Fusion imports preserve the earlier project history; this is not yet a fully constrained native parametric rebuild. Manufacturing clearances still require a physical print check with the chosen filament.

The December SD relief passed CAD and mesh checks. Base-shell card access and any optional locator still need physical validation. Historical baseline checks, where included, are labeled separately.

## Final microSD check

First check card access on the assembled base shell. The optional clamshell key is in the **separate release ZIP** `DrumBoy-Pro-SD-Clamshell-Prototype.zip`; use `DrumBoy_SD_Key_Head_R2/Lower_Slot_Fit_Coupon.stl` to assess the replacement lower's slot before printing that lower, and read its `START_HERE.md` for the key and lid fit sequence. For the glue-in L bezel on an already printed case, use `DrumBoy-Pro-SD-L-Bezel.zip` → `outputs/DrumBoy_SD_Bezel/Retrofit_Fit_Check/SD_Card_L_Insert_Nominal.stl` (or its extra-clearance variant). These are alternatives, not required parts for the base shell.

With the unit off, cycle a spare card through the base shell's socket several times. Confirm that it clicks in, ejects freely, and can be pinched at the widened side; the CAD opening alone does not establish finger clearance. Confirm it cannot drop into the enclosure. If using an optional locator, repeat the test and check that the card follows it. Try this before gluing an insert or printing an entire replacement shell. Record the part variant, card, material, and result. The optional clamshell key requires a separate check of grip and click travel.
