---
name: tabletop-mini-game
description: 'Builds a small game that plays on a table in AR or in a browser: one mechanic, a score, a 30 to 60 second round, a clear win or lose, a restart, touch first. Use it when the person asks for a mini game, a quick challenge, something playable on a desk or at an event stand, or a game to go with a lesson.'
---

# A tabletop mini game

Outcome: a round a stranger understands in 5 seconds and finishes in under a minute, on a phone over a real table or in a browser tab. Read the built-in `game-loop` skill first: it explains the loop, feedback and where state lives. This skill fixes the size, the scope and the order of work for the tabletop case.

Answer the person in the language they write in, and write on-screen text in that language.

## Scope: decide before any call

- ONE mechanic, picked from: tap the targets as they pop up; collect the right ones and avoid the wrong ones; sort items into two bins by tapping; knock things over with physics. If the request needs two, build the first and offer the second.
- One round: 45 seconds unless told otherwise (30 to 60). It ends on time, and may end early on 3 misses.
- One number: the score. One ramp: targets come faster or stay for less time as the score grows.
- Write the five lines of `game-loop` (goal, action, feedback, stakes, ramp) in your reply before building.

## 1. Anchor and board

- `describe_anchor`, then `set_ar_anchor`: type surface, `bindingType` table, default tap to place. On a computer the same scene opens as a 3D view, so the game must not depend on the phone.
- A board marks the play area on the real table: a box 0.5 x 0.5 m and 0.02 m thick with its top at y = 0, matte and darker than the pieces. Everything stays inside it. If bodies fall or roll, read `describe_physics_api` and follow what `verify_scene` says about the floor under them.
- No walls, no sky, no room. One fill and one directional key with shadows (`get_space_settings` first).

## 2. Pieces

- Real assets by the ladder (built-in `assets` skill); primitives only for the board and the bins.
- Anything the player must tap is at least 0.06 m across with 0.05 m between neighbours: smaller is a missed tap on a phone held half a metre away. Size with `measure_entities` and `fit_to_size`.
- At most 12 pieces on the board at once.

## 3. Logic

- Start from the script templates in `describe_script_api`, not from an empty file: "hud-controller" on the scene root owns score, time and state and writes them into project variables (`ctx.setGlobal`) that the UI design shows; "target-item" on each tappable piece reports the hit; "spawner" when pieces appear over time (built-in `scripting` skill).
- Three states: ready, playing, over. Nothing scores unless the state is playing.
- The round starts from a Start button of the design: its click rule `emit`s an output the controller hears with `ctx.ui.design(name).on('play', …)`. Never start it on the placement trigger: on a computer nothing is ever placed and the game would never begin.
- Restart resets EVERYTHING the round touched: score, time, miss count, every flag, every piece back at its start position and visible. A restart that leaves one flag set gives a round in which nothing moves.
- Touch first: every action is a tap on a piece or on a design button. No keyboard-only control, no hover, no double tap. Avoid drag as a control: in AR a drag moves the placed scene, on a computer it turns the view. If stray drags spoil the round, switch off `placementMove`, `placementRotate` and `placementScale` on the anchor.
- Every tap gets an answer within 100 ms: a pop (`add_animation_template`) or a colour flash for a hit, a different one for a miss.
- Sound only from real audio assets, and never before the Start tap.

## 4. The UI design

One overlay design named "Game" (the controller's `hud` prop names the same) with three screens (`create_ui_design` with `place: "overlay"`, built-in `ui-screens` skill): "Start" (the goal in 8 words and a "Play" button), "Play" (score and time at the top, shown from the project variables the controller writes with `textFrom`; nothing in the middle of the screen), "Result" (the score, one line, "Play again"). "Play" and "Play again" have a click rule with an `emit` output `play` for the controller and a `navigate` to "Play"; the controller opens "Result" when the round ends with `ctx.ui.design(name).go("Result")`. Buttons sit in the lower third and are at least 44 px tall. On a phone the design appears once the board is placed; the player shows its own placement hints before that.

## Before you say it is done

1. `verify_scene`: no errors.
2. `playtest_scene`: every control changes something, nothing falls through the board, no control is keyboard-only, answers arrive within 100 ms.
3. `render_ui_design` for the three screens.
4. `run_flows`: `{ press: "Game/Start/Play" }`, `{ tap: "<a piece>" }`, wait out the round and `expect` `{ target: <design>, screen: "Result" }`, then `{ press: "Game/Result/Play again" }` and `expect` screen "Play": no crash at any step. A round that ends early on 3 misses is a second flow.
5. `take_screenshot` with frame "scene": the board, the pieces and their shadows read clearly.
6. Say what only a person can check in Preview on a phone: placing on a real table, the reach of the taps, the sound. Add that on a computer the view starts about 3 m back, so the player zooms in first.
