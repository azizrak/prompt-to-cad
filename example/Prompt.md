# Build the XIAO holder

Open a working copy of this example in Codex. The short version includes the pack dimensions that the original request took from earlier conversations. It assumes the V2 carrier and the board are available in [Input](Input/). For the exact V3 geometry, run [Rebuild.FCMacro](CAD/Rebuild.FCMacro) in FreeCAD.

## Prompt to try

> $prompt-to-cad
>
> Modify Input/Carrier-V2.step for the board in Input/XIAO-Sense.step. Add a removable battery bay under the deck for one wrapped pack measuring 24 × 20.2 × 3.5 mm. Keep the upper board grip, thumb button, USB-C access, wire path and both necklace eyelets. Preserve the outside dimensions if possible.
>
> Make the carrier a single PLA part for a 0.4 mm nozzle. Use a catch and ledges that hold the pack without squeezing it. Start with 0.35 mm clearance at each end and 0.25 mm on each side and face. Inspect the board STEP for invalid geometry. Use the installed board position in CAD/Holder-V3.FCStd as a reference if needed.
>
> Check insertion, removal, button travel and fit. Save a new revision with an editable FreeCAD model, separate carrier and assembly STEPs, a dimensioned drawing, a print-oriented STL and a rigid pack gauge. Reopen the exports, inspect them and summarize the checks. Leave the inputs unchanged.

<details>
<summary>Original V3 request, with the project context assumed</summary>

Modify the existing Smart Link XIAO nRF52840 Sense prototype STEP file to integrate an additional battery holder into the existing 3D-printed carrier.

Use the latest version of the prototype as the starting point.

I suggest placing the battery holder on the existing flat surface underneath the button. However, evaluate the geometry first and determine whether this is the optimal location.

Before modifying anything:

- Review the existing CAD files, assembly, dimensions and previous design decisions.
- Identify the latest prototype revision.
- Use the actual battery dimensions from the existing project context.
- Understand how the XIAO, battery, button mechanism and other components are currently retained.

Design requirements:

- Integrate the holder directly into the existing printed body.
- Keep the entire carrier printable as a single piece.
- Minimize additional volume, thickness and weight.
- Preserve the existing button mechanism, travel, flexibility and tactile response.
- Preserve access to USB-C, GPIO pads and soldered connections.
- Preserve the necklace attachment points.
- Provide sufficient clearance and routing for battery wires.
- Allow straightforward battery installation and removal.
- Prevent the battery from falling out during walking, running, jumping, shaking and deliberate tapping.
- Avoid concentrated pressure, sharp edges or excessive compression on the battery.
- Prefer mechanical retention without screws or adhesive where practical.

Manufacturing:

- Material: PLA
- Manufacturing method: FDM 3D printing
- Nozzle diameter: 0.4 mm
- Account for realistic printing tolerances.
- Avoid unnecessarily thin walls, fragile clips and inaccessible supports.
- Optimize printing orientation.

Validation:

- Check for interference between all components.
- Verify the battery insertion and removal path.
- Verify the full button actuation path.
- Check that the modification does not interfere with the existing PCB retention mechanism.
- Compare the overall dimensions before and after modification.
- Verify that the exported geometry is a valid, watertight solid.
- Reimport and visually inspect the final STEP file.

Deliverables:

1. Updated STEP file of the printable carrier.
2. Updated STL file ready for slicing.
3. Updated assembly STEP file with all components installed.
4. Editable source CAD file.
5. Isometric, top, side, bottom and exploded assembly views.
6. Brief installation instructions and a summary of design changes.

Preserve the original files and save everything as a new revision named:

Smart Link POC V3

Keep the existing design as unchanged as possible outside the area being modified.

Use your engineering judgment to improve my proposed placement if necessary. Prioritize compactness, mechanical reliability, ease of assembly and printability.

Do not just describe the proposed design. Actually modify the CAD geometry, export the files, inspect them and iterate until the design is ready for prototyping.

</details>
