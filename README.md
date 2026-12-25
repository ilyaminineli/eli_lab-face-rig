# ELI_LAB — Face Rig

A lightweight, reference-led 2D face puppet built as a standalone browser instrument.

## Run
Open `index.html` in a modern browser. No build step, package manager, external assets, or runtime dependencies are required.

## Current build
- SVG-based front-facing puppet with independently grouped facial features.
- Face proportions refined against the user's traced anatomy and character sheets: elongated oval, narrower jaw taper, defined chin, almond-shaped eyes, restrained brow weight, narrow nose and smaller mouth.
- Dark, layered shoulder-length hair and an independent glasses layer.
- Live controls for gaze, blink, brow tension, mouth opening, mouth corners, and head tilt.
- Expression presets, basic viseme controls, and SVG export.

## Reference interpretation
The supplied traced SVGs are the visual authority:
- The anatomy sheet establishes front, three-quarter and profile landmarks and separate eye, brow, nose and mouth studies.
- The full character sheet establishes the four-view silhouette, hair mass, glasses placement, expression range and overall rig presentation.

The current face update is a hand-refined geometry pass guided by those traces. It is not yet a direct extraction of the traced paths into independently editable rig layers. The original uploaded SVGs remain the source references; they are not duplicated into the repository in this build.

## Scope and known limitations
- The current build is a front-view geometry prototype. Three-quarter and profile geometry are intentionally deferred until separately authored, consistent meshes/path sets exist; they should not be faked with camera rotations.
- Facial landmarks have been adjusted, but exact contour matching and landmark calibration still need a side-by-side review.
- Glasses are independent, but the Wapalette × Hatsune Miku frame geometry and cyan details need a dedicated refinement pass.
- Eye blink currently compresses the eye groups; proper eyelid masks and individual upper/lower lid motion remain future work.
- Viseme controls currently modulate mouth opening/corners; distinct phoneme artwork is still required.

## Next passes
1. Trace and separate face contour, eyelids, iris, brows, nose, lips, ears and hair into clean SVG layers.
2. Calibrate front landmarks against the traced anatomy sheet.
3. Author coherent 3/4 and profile geometry from the supplied views.
4. Refine the Wapalette × Hatsune Miku glasses as a replaceable accessory asset.
5. Add calibrated viseme artwork, eyelid animation, expression presets and JSON rig-state import/export.

## License
No license has been declared yet.
