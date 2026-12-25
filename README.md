# ELI_LAB — Face Rig

A lightweight, reference-led 2D face puppet built as a standalone browser instrument.

## Run
Open `index.html` in a modern browser. No build step, package manager, external assets, or runtime dependencies are required.

## Current build
- SVG-based front-facing puppet with editable facial groups.
- Face proportions based on the supplied reference sheets: elongated oval, narrow lower face, defined jaw and chin, almond eyes, straight brows, restrained mouth, dark layered hair.
- Independent glasses and front-hair visibility toggles.
- Live controls for gaze, blink, brow tension, mouth opening, mouth corners, and head tilt.
- Expression presets and simple viseme controls.
- SVG export of the current puppet state.

## Scope and known limitations
- The current build is a front-view geometry prototype. The 3/4 and profile tabs are intentionally disabled until those views have separately authored, consistent geometry; they are not fake camera rotations.
- The supplied reference sheets remain the visual authority. The current SVG is a hand-built first geometry pass, not a traced or final likeness.
- Hair secondary motion, per-eye blink calibration, mouth-shape-specific viseme artwork, and a true multi-angle head model remain future work.
- Glasses are an independent SVG group; detailed Wapalette × Hatsune Miku frame geometry will be refined against a clean product reference.

## Next passes
1. Refine face silhouette and landmarks against the reference sheet.
2. Split eyes, eyelids, brows, nose, mouth, hair, ears, neck, and accessory into clean independently editable groups.
3. Author coherent 3/4 and profile geometry.
4. Add calibrated viseme shapes, blink animation, and expression presets.
5. Add rig state import/export (JSON) and parameterized SVG export.

## License
No license has been declared yet.
