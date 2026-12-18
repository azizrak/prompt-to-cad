---
name: prompt-to-cad
description: Create or revise physical parts in local FreeCAD from a prompt and optional CAD files, sketches, photos or measurements. Use for editable mechanical models, fitted assemblies, dimensioned drawings and print-ready parts, including FDM prototypes.
---

# Prompt to CAD

Deliver the actual model, drawing and print files. Keep the scope to the mechanical design. Respect requests for a subset of outputs.

## 1. Establish what has to fit

- Read the brief and inspect relevant files before modelling. For a revision, identify the starting design from its contents, dimensions and revision history. Preserve the originals in place and create a new output directory.
- Record the function, quantity, datums, units, critical dimensions, mating parts, load direction, motion, assembly order and manufacturing process. Default to millimetres. State assumptions that affect fit. Ask one focused question if a missing dimension or contradictory reference would make a useful result impossible.
- Measure the supplied geometry. Check scale against a known feature and confirm axes and placement. Capture each interface in a common coordinate frame. Label geometry inferred from photos or dimensions as a reference envelope. Never extract an absolute dimension from an unscaled image.
- For each fit, specify the two nominal sizes and whether the gap is total, per side, radial or diametral. Include the tolerance stack and printer variation where known. Use a fit coupon or inert gauge when physical uncertainty dominates. Never rely on compressing a pouch cell for retention.

## 2. Build locally in FreeCAD

Use a connected local FreeCAD session, or run a saved Python macro through FreeCAD. For headless work, use a FreeCAD-compatible Python environment with FreeCAD, Part and MeshPart available. Check the installed version and available modules first. If the GUI is unavailable, use shape operations and projected geometry for drawings. If FreeCAD is missing, report that dependency and preserve any useful source without claiming it ran.

1. Start a fresh document. Keep purchased parts, tool bodies, reference envelopes and printable pieces separately named. Check the solids and units of imported STEP files. Isolate broken faces or shells, document repairs in a copy and retain the original. Treat an STL as a mesh reference until a solid conversion passes checks.
2. Put fit dimensions in a spreadsheet, named constraints, properties with expressions or a saved macro parameter block. Use stable origins, datum planes and axes. Keep a recomputable feature tree using constrained sketches and pads, pockets or named Boolean tools. Avoid references to generated edge numbers where possible.
3. Preserve proven interfaces. For revisions, limit cuts and additions to the requested area and compare the unchanged region against the baseline. Model entry chamfers, reliefs, stops and accessible release paths. Add radii at flexure roots. Leave tool, connector, lead and finger access.
4. Design around the intended print direction. Check wall and spring sections against extrusion width and bending direction. Inspect bridges, layer adhesion, first-layer expansion and removal of supports from slots. Prefer positive retention with releasable features where appropriate.
5. Recompute after each major operation. Fix failed features at their source. Save the editable FCStd with only intended final objects visible. Include the macro if dimensions live in code.

## 3. Prove the geometry

- Check each printable shape for nonzero volume, the intended number of solids, closed shells and validity. Run detailed geometry checks where supported. Use precise bounds for size checks, since loose curve bounds can overestimate dimensions.
- Test for interference between installed parts. For each pair, check common volume and measure minimum clearance separately. Identify intended contact, inherited reference overlaps and any unresolved clash. A zero common volume alone cannot establish a useful clearance.
- Sweep or sample installation, removal and actuation through the full travel including end stops. Check nearby connectors, cables and the release tool. Record the limiting position, distance and any approximations. Separate geometric clearance from physical force, fatigue, retention and feel.
- Reopen the saved document and recompute. If the model is parametric, change one meaningful dimension in a disposable copy and check the dependent features. Resolve failures before export.

## 4. Draw, print and verify

- Export a STEP for each printable part and a separate installed assembly STEP where relevant. Keep reference components out of print files. Reimport into a clean document, compare dimensions, volume, solid count and placement, then visually inspect the result from several directions.
- Generate a dimensioned vector PDF from the final geometry using TechDraw or FreeCAD projections. Include useful aligned orthographic views, an isometric view and a section through hidden fits. Show datums, overall sizes, functional dimensions, hole centres, clearances and known tolerances. State units, projection convention, scale, revision and material. Label illustrative views and nominal sizes. Render the PDF to inspect leaders, text and page margins.
- Export individual STL files in millimetres or 3MF if supported. Orient the intended bed face at Z = 0. Use mesh deflection well below the smallest functional clearance. Reimport and check size, watertightness, connected components, outward normals and mesh defects. Verify that no references or tools slipped into the mesh.
- If a slicer is available, trial-slice with the intended nozzle and material. Inspect thin walls, floating regions, blocked gaps and support access. Give a starting profile with layer height, walls, infill, orientation and supports. Leave machine-specific G-code out unless requested for a known printer.
- Iterate on any failed check and regenerate affected outputs from the same revision. Return file links, key dimensions, assembly steps, checks actually performed and remaining physical checks. Identify any missing output explicitly. Never describe a CAD check or a slice as a successful print.
