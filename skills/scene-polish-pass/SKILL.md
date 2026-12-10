---
name: scene-polish-pass
description: 'Runs a final pass over a finished scene before it is published: lighting, real sizes, weight on phones, names and folders, interface and behaviour checks, ending in a short report of what was fixed and what needs a person. Use it when the person asks to polish, clean up, review, check or prepare a scene for publishing, or asks whether it is ready.'
---

# A final pass before publishing

Outcome: the scene the person built, unchanged in idea, with the silent failures removed: it is lit, sized, named, light enough for a phone and checked. You fix what is broken, you PROPOSE what changes the look, and you end with a short report.

Answer the person in the language they write in.

## Rules of the pass

- This is an EDIT. Never rebuild, never run `apply_scene_spec` or `clear_scene`, never swap an asset the person chose.
- Call `list_collaborators` first: other people may be in the scene. Do not touch what someone has selected.
- Fix without asking: errors from `verify_scene`, broken references, sizes off by an obvious unit slip, blown-out light, labels in the layers tree, files in the wrong folder.
- Ask before: deleting anything; changing a colour, material, text or camera the person set; restructuring for speed.
- Do not call `publish_project` unless the person asked to publish in this very request.

## 1. Read

`get_scene` (note the anchor type on the scene root), `get_space_settings`, `list_ui_designs` (each design asset, its screens and where it is shown: overlays and copies), `list_ui_cards` (old cards that were never moved into a design: they are not drawn, so only report them), `list_scripts`, `list_pending_generations`. A generation that is still pending is unfinished work: wait for it or tell the person.

## 2. Structure

`verify_scene`. Fix every error, then read every warning and either fix it or name it in the report. Run it again at the end.

## 3. Light

- `get_space_settings` before touching a light. One base fill (an environment map OR ambient) plus one directional key. Never ambient at its default strength plus an environment map plus a key over pale surfaces: the frame turns white.
- The key light casts a shadow and the ground receives it (`set_light`, `set_shadow`): that is what makes objects sit on the ground.
- Background, floor and the main object differ in tone. Judge from `take_screenshot` with frame "scene", and with frame "camera" when the scene has a camera of its own.
- AR scenes: the camera feed is the background, so no sky, no fog and no large floor.

## 4. Size

`measure_entities` on the main objects. A prop on a table is 0.2 to 0.5 m, a product is its real size, content on an image marker stays within the print. Fix with `fit_to_size`, not by typing a scale.

## 5. Weight on a phone

There is no frame counter here, so remove the known costs:

- More than one light casting shadows: keep the key, turn shadow casting off on the others.
- A glass-like material (physical with transmission) makes the browser draw the scene twice. Keep it only where it is the point of the object (`get_material_slots`, `describe_material_api`).
- Dozens of copies of one shape as separate entities: propose `set_instancer`. Never do it silently: the copies can no longer be moved one by one.
- An effect built out of many entities: propose `set_particles`.
- Several videos playing at once: one at a time, the rest paused until tapped.
- Hidden test objects, UI design assets nothing shows (no overlay, no copy) and unused scripts are clutter the next person has to read. List them and ask before removing. Run `trace_references` before any `delete_entity`: a delete cannot be undone from the editor.

## 6. Names and files

- Layers: sentence case with spaces ("Key light", "Left wall"). Fix names like "Box 2", "Entity" or "Chair copy" with `rename_entity`.
- BEFORE renaming, read the scripts (`get_script`): a script may find an object by its layer name, and a rename breaks it without an error.
- Move resources out of the root into folders (Models, Textures, Audio, Scripts, UI) with `move_resource`.

## 7. Interface

`get_ui_design` for every design that is shown, then `render_ui_design` for every screen of it: fix cut text, small tap targets, overlapping buttons and anything off screen. Text over the camera feed needs a backing panel. A design asset that nothing shows: say so. Old cards from `list_ui_cards`: name them in the report as still to move (`convert_ui_card`), and ask before moving one.

## 8. Behaviour

- Scripts or physics present: `playtest_scene`. Fix controls that do nothing and anything that works only from a keyboard.
- Screens that link to each other: `run_flows` along the main path with `{ press: "<design>/<screen>/<button>" }` and `expect` `{ target: <design>, screen }` after each press.
- Every button that opens a link: read the address back to the person.

## 9. Report

Three short lists: fixed; proposed and waiting for a yes; needs a person in Preview on a phone (tracking, sound, feel, real size next to a real object). Give the last `take_screenshot`. Never say "ready to publish" while `verify_scene` still reports an error.
