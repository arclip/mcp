---
name: place-tour
description: 'Builds a guided tour for a real place: 3 to 8 ordered stops, each with one object and a short narration screen, Next and Back between them, in a form that also works away from the place. Use it when the person asks for a tour, a route, a walk, a guide to a museum, campus, park, factory or city, an excursion or a trail with stops.'
---

# A tour of a real place

Outcome: a visitor on site opens one link, stands at each stop, sees one object in AR and reads 2 or 3 sentences about it. The same link works at home and on a computer, so the tour never dead-ends.

Answer the person in the language they write in, and write on-screen text in that language.

## What you need from the person

- The stops in order: name, where to stand, what to show, what to say. 3 to 8 stops.
- The facts. Names, dates and numbers come from the person's material. Mark anything you added yourself and ask them to confirm it. Do not invent history.

If something is missing, ask once, then build with clearly marked placeholders.

## How the tour is tied to the place

The whole tour is ONE scene with ONE surface anchor and one stop on screen at a time. At each stop the screen says where to stand ("Face the main gate from the fountain") and the visitor puts the stop's object on the ground in front of them: with the player's own control for placing again, or by dragging the object. This needs nothing installed on site and is also the version that works anywhere.

Do not plan the tour around a printed marker per stop or around GPS coordinates: this recipe keeps everything in one scene with one anchor. If the team has a scanned map of the place and wants content pinned to exact spots, the surface anchor has `vps` and `locationIds` for that, but you cannot see the place or look up a map: build this version first, and let the person position the pinned copy in the editor.

## Build

1. `describe_anchor`, then `set_ar_anchor` on the scene root: type surface, `bindingType` floor, default tap to place.
2. One empty group per stop under the scene root, named "Stop 1 - Main gate", "Stop 2 - Fountain". Every group sits on the origin, because the origin is where the visitor places the scene.
3. In each group one object by the asset ladder (built-in `assets` skill), sized with `measure_entities` and `fit_to_size` to the size it should have in the real world, usually 0.5 to 1.5 m tall, standing on y = 0. One fill and one directional key light for the whole scene (`get_space_settings` first). Check each stop now with `take_screenshot` (frame "entities"): upright, on the ground, lit. A stop cannot be seen once it is switched off.
4. Stops 2 and later start switched off: `update_component` on their group, MetaComponent, enabled false. Do NOT hide them with `set_visibility`: that tool writes a different flag (visible), and the show/hide step used below will not bring such a group back.
5. One overlay UI design on the scene: `create_ui_design` with `place: "overlay"` (built-in `ui-screens` skill). Screens:
   - "Welcome": what the tour is, how many stops, one line that it also works away from the place, one line to watch your step while walking, "Start".
   - One per stop, named like its group ("Stop 2 - Fountain"): title "2 of 5: Fountain", where to stand in one line, a narration of at most 280 characters that starts with what the visitor is looking at, "Back" and "Next".
   - "End": thanks, "Start again".
6. Each "Next", "Back" and "Start again" also switches the stops: its click rule carries a `navigate` (or `back`) action and a `runSteps` action that shows the group of the screen it leads to and hides the group of the screen it leaves. Set them with `edit_ui_design` `setRules`. The show/hide step and its inputs are in `list_event_types`. No script is needed.
7. Leave the scene root's own events alone: its tracking events are what show the scene once it is placed.

On a phone the design appears once the scene is placed; the player shows its own placement hints before that.

## Away from the place

- Nothing extra to build. On a phone anywhere the visitor places the stops on any floor; on a computer the surface scene opens as a 3D view with the same design.
- Check that every narration still makes sense without the real thing in view: name the thing instead of writing "this" or "here".

## Narration

- Text by default. Audio only when the person supplies recordings, and never on autoplay.
- One idea per stop. No more than 3 sentences.

## Before you say it is done

1. `verify_scene`: no errors, no step that targets a missing entity.
2. `render_ui_design` for every screen: nothing cut, buttons at least 44 px tall.
3. `run_flows`: `{ press: "Tour/Welcome/Start" }`, "Next" through all stops, "Back" once, and `expect` `{ target: <design>, screen: "Stop 2 - Fountain" }` the right screen each time.
4. `get_entity` on each stop group: stop 1 is enabled, every later stop is not, and none was hidden with the visible flag.
5. Report which texts are placeholders or unconfirmed facts, and what must be walked in Preview on site: that each stop shows only its own object, where it lands, and whether the screen is readable in daylight.
