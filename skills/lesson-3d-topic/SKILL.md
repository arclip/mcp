---
name: lesson-3d-topic
description: 'Builds a 3D/AR lesson on one school topic: a single main object, 3 to 5 numbered parts with short explanations, and a 3-question check at the end. Use it when a teacher or tutor asks for a lesson, an explainer or a study model of a topic (the heart, a volcano, a plant cell, the solar system) that a class opens on a computer as plain 3D or on phones as AR on a desk.'
---

# A 3D lesson on one topic

Outcome: one scene a class opens from a link: AR on a desk on a phone, a 3D view on a computer. The student walks through 3 to 5 parts of ONE object, then answers 3 questions.

Answer the person in the language they write in, and write every on-screen text in that language.

## Before building

- Fix the scope: the topic, the age of the class (unknown: write for ages 10 to 12), the ONE object that carries it, the 3 to 5 parts. Ask at most one question; otherwise state your assumptions and go on.
- Facts come from the teacher's material or from what you are sure of. If unsure, say so and ask the teacher. Never guess a number, a date or a name.
- A scene that already has content is an edit: ask before adding a lesson to it.

## 1. Anchor first

`describe_anchor`, then `set_ar_anchor` on the scene root: type surface, `bindingType` table, default tap to place. This anchor gives both modes: a phone tracks the desk, and a computer has no surface to track, so the player opens the same scene as an orbit 3D view.

Not an image, QR or face anchor: on a computer those only ask to open the link on a phone. For a screen or projector only, keep a plain 3d scene and frame it with `set_camera` (controls orbit).

## 2. The main object

- One object, by the asset ladder (built-in `assets` skill). Accuracy beats looks: a generated model can get anatomy or structure wrong, so prefer a library model, and if you generate one, tell the teacher to check it.
- Size it with `measure_entities` and `fit_to_size`: 0.3 to 0.4 m on its longest side, centred on the origin, its lowest point on y = 0.
- No room, walls or large floor: in AR the real desk is the floor. A thin disc a little wider than the object is enough of a base.
- Light: `get_space_settings` first, then one fill and one directional key (built-in `scene-building` skill).

## 3. Parts

Make an empty group named "Pins" under the scene root, NOT under the model: the model carries the scale from `fit_to_size` and its children would inherit it. For each part:

- A pin: a sphere 0.02 m across (`create_entity`) placed ON the part, unlit and bright (`set_material`, type basic), a different colour per pin, named "Pin 1 - Petal".
- A name tag: `create_ui_design` with `place: "copy"`, `mode: "world"` and `parentId` the pin: one small "panel" screen with a text "1 Petal" (the number plus 1 or 2 words), named "Tag 1 - Petal". It is a copy under the pin, so it moves with it.
- Check each pin from two sides: `take_screenshot` with frame "entities", view "front", then "side". It must sit on the part, not inside or beside it.

Pins are markers, not buttons: a pin that fits on a part is too small to tap on a phone. Navigation lives in the overlay design.

## 4. The walk-through design

One overlay design for the whole lesson: `create_ui_design` with `place: "overlay"` (built-in `ui-screens` skill). At most 10 screens:

1. Intro: the topic in one sentence, how to look around (walk around it with the phone; on a computer drag to turn, scroll to zoom), "Start".
2. One per part: title "1 of 4: Petal", a body of at most 2 sentences and 200 characters, "Back" and "Next" (ON_CLICK reactions: `BACK`, and `NODE` with navigation `NAVIGATE`).
3. Three questions and a result.

On a phone the design appears once the object is placed; the player shows its own placement hints before that.

## 5. The 3-question check

It lives in the same design and needs no script:

- Project variables (`variables` of `create_ui_design`): a number `lesson_score` starting at 0 and one `lesson_q1`… per question starting at 0 (0 means unanswered, otherwise the number of the chosen answer). Keep the `lesson_` prefix: project variables are shared by the whole project.
- Each question: one sentence, 3 answers of at most 40 characters, exactly one right, about what the part screens said.
- Each answer button has one ON_CLICK reaction with the `condition` { variable: "lesson_qN", operator: "==", value: 0 } and the actions in this order: for the right answer only, `SET_VARIABLE` `lesson_score` to { expression: "lesson_score + 1" }; then `SET_VARIABLE` `lesson_qN` to this answer's number. A second tap then scores nothing.
- After the answer show which one was right and one line of why; only then show "Next" (`was.visibleFrom` `lesson_qN`).
- Result: "You got" + the score (`boundVariables` { characters: "lesson_score" }) + "of 3", an encouraging line for every score, "Try again" (a reaction that sets the score and the flags to 0, then navigates to question 1) and "Back to the model" (`RUN_STEPS` with the `ui_design_navigate` step, action hide).

Node, reaction and binding shapes are in `describe_ui_api` (Figma nodes); change the design with `edit_ui_design` ops, not a rewrite.

## Safe for a class

- No accounts, names, emails or stored results unless the teacher asks.
- No links out of the lesson, no multiplayer, no chat.
- Nothing that flashes more than 3 times a second, no gore, no jump scares, neutral wording.
- Sound off unless asked.

## Before you say it is done

1. `verify_scene`: fix every error, read every warning.
2. `render_ui_design` for each screen: no cut text, no small tap targets.
3. `run_flows` with `{ press: "Lesson/Question 1/Q1 A" }` and the following presses, ending in `expect` `{ target: <design>, screen: "Result" }`: all right and all wrong reach the result, and "Try again" goes back to question 1. A flow asserts the screen, not the number: say that the score (3 when all are right, 0 when all are wrong, a right answer tapped twice counted once) is checked in Preview.
4. `take_screenshot` with frame "scene": the object is lit, every pin is visible.
5. Say what you could not check: name tags and AR placement show only in Preview, and on a computer the view starts about 3 m from the origin, so a desk-size model looks small until the viewer zooms in. List every fact you were unsure of.

Do not publish: that is the teacher's step.
