# Agent Brief: How to use this video reference

## Purpose

Use this reference to support original 3D character creation and animation experiments. It is not a complete codebase and must not be presented as one.

## Useful tasks for the agent

1. **Reference breakdown:** identify the visible pipeline stages and turn them into a clear implementation plan.
2. **Procedural body setup:** design a landmark/measurement schema for a character base mesh, with validation for proportions and symmetry.
3. **Clothing generation:** plan or implement coat panels, collars, hems, and hanging cloth geometry with controllable parameters.
4. **Hair generation:** create configurable hair clumps/strands and placement controls.
5. **Toon shading:** implement a cel-shading material with tunable light thresholds and separate skin, cloth, gear, and hair palettes.
6. **Eye materials:** build iris colour layers and highlights using procedural masks.
7. **Animation:** create reusable Walk and Run_Loop presets with speed, cycle, limb swing, knee bend, lean, and head motion controls.
8. **Integration:** organize the work into modular files similar to the labels shown: base geometry, coat, hair, and toon shader.
9. **Quality checks:** render turntables and animation previews; check silhouette, intersections, deformation, lighting, and frame-to-frame continuity.
10. **Documentation:** explain parameters and provide reproducible setup/run instructions.

## Agent operating rules

- Treat `ocr-snippets.md` as noisy reference material, not executable source.
- Never claim to have recovered the original full source code from this video.
- Ask for the target engine/runtime (for example Blender Python, Three.js, or another renderer) before producing engine-specific implementation if it is not already known.
- Prefer original, maintainable implementations over copying uncertain fragments.
- Keep the character's face unobstructed in any final video; keep speech clearly louder than background music when voice is present.
- Show preview/review output and request approval before publishing or replacing final footage.
- Before a video-generation/editing run, disclose the full planned credit cost together and request one approval rather than multiple incremental confirmations.

## Suggested next deliverable

Create a small proof of concept with:
- one stylized character base,
- one coat/clothing variation,
- a toon shader,
- one Walk loop and one Run_Loop,
- a preview render and a short technical README.

Do not start a paid generation or editing job until the user has approved the full cost.
