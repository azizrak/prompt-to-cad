# Prompt to CAD

A Codex skill for designing parts in local FreeCAD. Describe what has to fit, attach any references, and get an editable model, a dimensioned drawing and a part ready to slice.

[Two-page guide](Guide.pdf) · [21-second silent demo](example/Physical-Demo.mp4) · [Example prompt](example/Prompt.md) · [Inspection drawing](example/Drawings/Carrier-V3.pdf)

## Try it

1. Install FreeCAD locally and download or clone this repository. The example was checked in FreeCAD 1.1.4.
2. From the repository root, run the following in Terminal on macOS or Linux. This copies only the skill and leaves any existing copy untouched.

   ```sh
   mkdir -p "$HOME/.codex/skills/prompt-to-cad"
   cp -n SKILL.md "$HOME/.codex/skills/prompt-to-cad/SKILL.md"
   ```

3. Restart Codex and open a fresh chat in your project folder. Start with `$prompt-to-cad`, describe the part and include critical dimensions, what must stay clear, material and printer details. Add a STEP, sketch or measurements if available. Codex needs permission to run local FreeCAD.

## XIAO nRF52840 Sense example

The V3 revision replaces the lower rails with a battery bay, two retaining ledges and a spring catch. The upper grip, thumb button, necklace eyelets and 35.84 × 24.29 × 16.75 mm envelope stay the same.

**First print** — The maker reported that the tolerances worked on the first try. Later changes were cosmetic. The files capture the engineered V3 design. The [video](example/Physical-Demo.mp4) shows the prototype before the buzzer was added. Download the MP4 if GitHub shows a file page.

| Task | Files |
| --- | --- |
| Inspect the inputs | [V2 carrier](example/Input/Carrier-V2.step) and [original board](example/Input/XIAO-Sense.step) |
| Edit in FreeCAD | [Native assembly](example/CAD/Holder-V3.FCStd) |
| Use another CAD system | [Carrier](example/CAD/Carrier-V3.step) or [installed assembly](example/CAD/Assembly-V3.step) |
| Print | [Side-down carrier](example/3D-Print/Carrier-V3.stl) and [inert pack gauge](example/3D-Print/Battery-gauge.stl) |

**Rebuild without prompting** — Keep the folder structure intact. Open [Rebuild.FCMacro](example/CAD/Rebuild.FCMacro) in FreeCAD and run it in place. The macro reads the V2 STEP and writes a new carrier FCStd, STEP and STL to a timestamped folder under `example/CAD`. It rebuilds only the printed part. Edit dimensions near the top of a working copy and check all fits again after changes. A fresh design prompt can produce different geometry.

### Print and fit

- **Trial slice** — PLA, 0.4 mm nozzle, 0.10 mm layers, 0.20 mm first layer, four perimeters, six top and bottom layers, 35% gyroid and a 4 mm outer brim. Start with removable supports at 40°, three interface layers, 0.20 mm contact gap and 0.40 mm XY separation. These are starting settings from PrusaSlicer. The exact settings used for the filmed print were not recorded here.
- **Inspect** — Keep the supplied STL orientation. The bed footprint is 35.84 × 16.75 mm and the height is 24.29 mm. Clear both spring gaps. Check the board grip, USB plug and the free return of the thumb pad. The model leaves 0.20 mm above the switch at rest.
- **Dry fit** — Check the 24 × 20.2 × 3.5 mm gauge first. Ease the catch away from the deck, slide the gauge along the ledges to the fixed stop, then let the catch return. Pull the catch clear to reverse the motion. The centred gauge has 0.35 mm at each end and 0.25 mm at each side and face. Confirm the actual wrapped pack and lead exit fit freely. Keep leads clear of the latch. Stop if the pack binds.

### What was checked

The rebuilt STL matched the supplied V3 mesh byte for byte. PrusaSlicer accepted one closed part with 25,864 triangles. The STEP carrier reopened as one valid solid. The assembly contains 87 valid solids including the pack envelope. The original board STEP has a damaged substrate and a flat fragment. The assembly uses a repaired substrate and omits the fragment. Eleven overlaps are internal to the board reference. None involve the carrier or pack.

The fit and travel checks use nominal geometry. The first print is one result on one setup. Repeat the fit check on your printer. Impact retention and flexure life remain unverified.
