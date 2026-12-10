---
name: product-in-your-room
description: "Shows one product at real size in the viewer's room: placed on the floor, a table or a wall in AR, with colour or material variants and a single call-to-action button. Use it when the person asks to try a product at home, see furniture, an appliance or decor in a room, view a product in AR, or build an AR product page for a shop."
---

# A product at real size in the viewer's room

Outcome: the shopper opens a link, places the product in their room at its true size, switches variants and presses one button. On a computer the same link opens as a 3D viewer.

Answer the person in the language they write in, and write on-screen text in that language.

## What you need from the person

- The product model. Look in the project (`list_project_resources`) and the team library (`list_resources`). If it is not there, ask for it. Never present a lookalike from a public library or a generated model as the product; a stand-in is allowed only when the person agrees, and you say it is a stand-in.
- Real dimensions: width, height, depth. Never guess them: the whole point is true size.
- The variants (names and colours or materials) and the one action: the button text and the exact link.
- Name, price and claims only as given. Do not invent a price, a material or a feature.

## 1. Anchor

`describe_anchor`, then `set_ar_anchor` on the scene root: type surface, `bindingType` floor for furniture and appliances, table for small goods, wall for things that hang. Keep the default tap to place. Set `placementScale` to false so a pinch cannot change the size; leave `placementMove` and `placementRotate` on.

## 2. Real size

1. Place the model (`add_model_to_scene`), then `measure_entities`.
2. `fit_to_size` on the longest known dimension, in metres.
3. `measure_entities` again and compare all three dimensions with the real ones. More than 5 % off on any axis means the model's proportions are wrong: tell the person instead of stretching it.
4. Move it so the bottom of its box is on y = 0 and its centre is over the origin. The origin is where the shopper taps.

Both tools need the editor tab open. If they fail, stop and say the size is unverified.

## 3. Look

- No floor, walls or backdrop: the room is the scene. On a floor or a table, ground the product with one dark disc lying flat under it (basic material, black, opacity about 0.25, slightly larger than the footprint, 1 mm above y = 0). Check with a screenshot that it lies flat.
- Neutral light: `get_space_settings` first, then one fill and one soft directional key (`set_light`). No coloured light: it changes the colour the shopper is choosing.
- Do not repaint or "improve" the product's materials beyond the variants asked for.

## 4. Variants

- Up to 5. Find the part that changes with `get_material_slots`.
- Make one copy of the product per variant with `duplicate_entity`, all on the same spot, and paint the slot of each copy with `set_material`. Name them "Sofa - Graphite", "Sofa - Sand".
- Before switching the extra copies off, check each with `take_screenshot` (frame "entities"): a copy cannot be seen once it is off.
- The first variant stays on; switch the others off with `update_component` (MetaComponent, enabled false). Do NOT use `set_visibility` for this: it writes a different flag (visible), and the show/hide step will not bring that copy back.
- If a variant is a different model, the same pattern works with a different model per copy.

## 5. The UI design

One overlay design on the scene, one screen (`create_ui_design` with `place: "overlay"`, built-in `ui-design` skill):

- A row of variant buttons, each at least 44 px tall, labelled with the variant name. Each button's click rule runs `runSteps` that show its copy and hide the others (the show/hide step is in `list_event_types`).
- ONE call-to-action button in the accent colour, below the variants: the text from the person, with an `openUrl` action whose target is the link from the person. Use the address exactly as given: add nothing to it.
- The product name, and the price only if it was given. Nothing else: no second button, no form, no sign-up.
- Text sits on a dark panel so it reads over the camera feed.

On a phone the design appears once the product is placed; the player shows its own placement hints before that. Leave the scene root's own events alone.

## Before you say it is done

1. `measure_entities`: the three dimensions match the real ones within 5 %.
2. `verify_scene`: no errors, no step aimed at a missing entity.
3. `render_ui_design`: nothing cut, no small tap targets, exactly one accent button.
4. `run_flows`: for each variant button `{ press: "<design>/<screen>/<button>" }`, then `expect` `{ target: <its copy>, component: { type: "MetaComponent", path: "enabled", equals: true } }` and `equals: false` on every other copy.
5. `get_entity` on each variant before any press: the first is enabled, the rest are not, and none was hidden with the visible flag.
6. Read the link back to the person character for character.
7. Say what needs a phone in Preview: placing on a real floor, the size next to a known object (a door is about 2 m tall), each variant switch, the button opening the right page. Add that a small product looks small in the computer view, which starts about 3 m from the origin, until the viewer zooms in.
