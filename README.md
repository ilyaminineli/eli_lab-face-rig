# ELI_LAB — Face Rig

A lightweight, reference-led 2D face puppet built as a standalone browser instrument.

## Run
Open `index.html` in a modern browser. No build step, package manager, external assets, or runtime dependencies are required.

## Reference authority
The current anatomy baseline is defined by the two supplied bald-head studies:
- **Front view:** establishes the rounded cranial vault, broad upper face, eye spacing, brow mass, nose bridge and base, cheek width, tapered jaw, chin and neck.
- **Right-facing profile:** establishes the cranial arc, forehead-to-brow transition, eye placement, nose projection, lip profile, chin projection, mandibular angle, ear placement and neck transition.

These views describe one consistent head. The profile is not a rotated front view, and the three-quarter view must not be synthesized by skewing either drawing.

## Current build
- Updated front-facing head geometry based on the supplied frontal study.
- Separate right-facing profile view with independently authored silhouette and landmarks.
- Front-view live controls for gaze, blink, brow tension, mouth opening, mouth corners and head tilt.
- Expression presets, basic viseme controls, optional glasses and SVG export.
- Bald anatomy is the base state; hair is deliberately excluded from the skull construction and should be authored later as a replaceable layer.

## Known limitations
- The profile view is currently a static anatomical construction; the live facial controls are calibrated to the front view only.
- Three-quarter geometry remains intentionally unavailable until a coherent intermediate view is authored.
- Eye blink still compresses eye groups rather than animating anatomically separate upper and lower eyelids.
- Viseme controls modulate the current mouth geometry; distinct phoneme artwork is still required.
- Glasses remain a placeholder accessory and need dedicated Wapalette × Hatsune Miku frame geometry.

## Next passes
1. Calibrate front and profile landmarks against the two supplied studies at matched scale.
2. Extract eyelids and mouth shapes into independently animated layers.
3. Make the profile rig interactive using profile-specific landmark transforms.
4. Author a true three-quarter view consistent with both anatomical references.
5. Add hair as an independent, optional asset without changing the underlying head silhouette.
6. Add JSON rig-state import/export and regression checks for view switching and SVG export.

## License
No license has been declared yet.
