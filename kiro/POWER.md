---
name: "arclip"
displayName: "ARClip"
description: "Build, edit and publish live 3D, AR and game scenes in ARClip: a product in your room, a 3D lesson, a tour, a small game or an AR print."
keywords: ["arclip", "3d", "ar", "augmented reality", "webxr", "scene", "game", "lesson", "tour"]
---

# ARClip

## Onboarding

ARClip is a hosted service at arclip.design; there is nothing to install. The first time the power connects, sign in to your ARClip account in the browser window that opens and allow the permissions it asks for. You can revoke access at any time under **API & MCP** in your account.

On the Free plan the power can read and check projects. Building, generation and publishing need a paid plan.

## Steering Instructions

An ARClip scene lives on the platform, not in local files. People may be editing the same scene in the browser while you work: your changes appear to them live. Answer in the person's language and write on-screen text in that language.

- `get_active_project` names the project you are in; `list_projects`, `set_active_project` and `create_project` switch or start one.
- Read before you write: `describe_scene`, `find_entities`, and the matching `describe_*_api` before a component you have not used yet.
- `take_screenshot` and `measure_entities` work in the open editor tab. If they fail, ask the person to open `https://editor.arclip.design/project/<project-id>`.

## Workflow: Find assets

For every object the person names, in this order:

1. The team library: `list_resources`, then `import_library_resource`.
2. Public libraries: `search_public_library` and `search_sketchfab`, with a couple of different words.
3. Generation: `generate_and_place_async` when the team has credits (`get_ai_balance`); `describe_ai_api` says which generation tool fits which job.
4. Only then a primitive, and say that it is a stand-in.

## Workflow: Build, check, look

1. Build: `apply_scene_spec` for many objects at once, `create_entity` and `update_component` for single edits, `attach_script` for logic.
2. Check: `verify_scene`. Fix every error before you go on.
3. Look: `take_screenshot` and read the image; `render_ui_design` for each screen of a UI design.
4. Report what you changed and what `verify_scene` still flags.

## Best Practices

- Publish only when the person asks: `publish_project` makes the scene public.
- Generation spends the team's AI credits: check `get_ai_balance` and say what it costs first.
- Never put the person's private files on a public host to get a link for `upload_url`.
- Name objects for people ("Front door", not "box_17").
- More: https://docs.arclip.design/creators-engine/ai/brief-for-assistants/
