---
name: arclip-scene
description: Build, change, check or publish a 3D, AR or game scene in ARClip (arclip.design) through the ARClip connector. Use it when the person asks for a 3D or AR experience, an AR clip, a product in their room, a 3D lesson, a tour, a small game or an AR print, or wants to edit, check or publish an ARClip project.
---

# Building in ARClip

An ARClip scene lives on the platform, not in local files. People may be editing the same scene in the browser while you work: your changes appear to them live.

Answer in the person's language and write on-screen text in that language.

## Start

- `get_active_project` names the project you are in. `list_projects` and `set_active_project` switch to another one; `create_project` starts a new one.
- Read before you write: `describe_scene` and `find_entities`, and the matching `describe_*_api` before a component you have not used yet (`describe_ui_api`, `describe_script_api`, `describe_events_api`, `describe_physics_api`, `describe_material_api`).
- `take_screenshot` and `measure_entities` work in the open editor tab. If they fail, give the person the editor link, `https://editor.arclip.design/project/<project-id>`, and ask them to open it.

## Find assets

For every object the person names, in this order:

1. The team library: `list_resources`, then `import_library_resource` to bring it into the project.
2. Public libraries: `search_public_library` and `search_sketchfab`. Try a couple of different words before giving up.
3. Generation: `generate_and_place_async` when the team has credits (`get_ai_balance`). `describe_ai_api` says which generation tool fits which job.
4. Only then a primitive, and say that it is a stand-in.

Primitives are for structure: floors, walls, platforms. A box is not a car.

## Build, check, look

1. Build: `apply_scene_spec` for many objects at once, `create_entity` and `update_component` for single edits, `attach_script` for logic.
2. Check: `verify_scene`. Fix every error before you go on.
3. Look: `take_screenshot` and read the image; `render_ui_design` for each screen of a UI design.
4. Report what you changed and what `verify_scene` still flags.

## Rules

- Publish only when the person asks: `publish_project` makes the scene public.
- Generation spends the team's AI credits. Check `get_ai_balance` and say what a generation costs before you start it.
- Never put the person's private files on a public host to get a link for `upload_url`.
- `export_scene` leaves scripts, interface, events and physics behind: pass its summary on.
- Name objects for people ("Front door", not "box_17").
- On the Free plan the connector can read and check projects; building, generation and publishing need a paid plan.

## Recipes

For common jobs use the matching skill: `product-in-your-room`, `lesson-3d-topic`, `place-tour`, `tabletop-mini-game`, `ar-print-comes-alive`, `quiz-checkpoints`, and `scene-polish-pass` before publishing.

More: https://docs.arclip.design/creators-engine/ai/brief-for-assistants/
