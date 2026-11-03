---
name: quiz-checkpoints
description: 'Adds a knowledge check to a scene that already exists: 3 to 10 questions on a UI card, one point per right answer, feedback after each answer, and a result screen with a retry. Use it when the person asks for a quiz, a test, questions, a check of understanding or a score at the end of a lesson, a tour or a demo.'
---

# A knowledge check on top of an existing scene

Outcome: the scene stays as it is and gains a quiz: questions one at a time, instant feedback, a score, a result screen, a retry. All of it lives in ONE UI card with its own variables, so there is no script to break.

Answer the person in the language they write in, and write the questions in that language.

## Before building

- This is an EDIT. Read the scene (`get_scene`) and its cards (`list_ui_cards`). Do not move, rename or rebuild anything that is there.
- Questions come from the person, or from what the scene itself shows and says. If you write them, show the list with the right answers marked and say it needs a check. Never invent a fact to make a question.
- Decide where the quiz starts: (a) a "Quiz" button on the last screen of a card that already exists, or (b) a card of its own that opens on a start screen. If the scene already has an overlay card, prefer (a): add the quiz as more screens of that card (`get_ui_card`, then `update_ui_card` ops), so two full-screen cards never cover each other.

## Shape

- 3 questions by default, 10 at most: the "screens" template takes 12 screens, and two of them are the start and the result.
- One sentence per question, 90 characters at most. 3 or 4 answers of at most 40 characters, exactly one right. Vary the position of the right answer.
- No trick questions, no "all of the above", no negatives ("which is NOT").
- One point per right answer. No timer unless asked.

## Build

1. `create_ui_card` with template "screens" (`describe_ui_api`): "Start", "Question 1" to "Question N", "Result". Each answer is a button with its own action id made of letters and digits (q1a, q1b, q1c). Each question also has a "Next" button to the following screen. File the card in a UI folder.
2. With `update_ui_card` ops declare the card variables: an integer score starting at 0, and one integer flag per question starting at 0 (0 means unanswered, otherwise the number of the chosen answer).
3. Give every answer button two typed variable actions, in this order: first add 1 to the score, enabled only when this answer is the right one AND the flag is still 0; then set the flag to this answer's number. The order matters: the actions of one tap run in sequence, so the score is counted before the flag closes the question.
4. Feedback on the same screen, driven by the flag: once the flag is not 0 the right answer gets a tick and green, a wrong choice a cross and red, a one-line explanation appears, and "Next" appears only then. Show and hide with a visibility expression that returns visible or gone.
5. Result screen: "You got N of M" read from the score variable; one line per band (all right, more than half, less than half), never a put-down; "Try again" resets the score and every flag BEFORE it switches to question 1; a second button returns to the scene.
6. `attach_ui` with render "overlay". If the scene root already carries a card, attach the quiz to a new empty entity named "Quiz UI" under the root.

Exact action and expression shapes are in `describe_ui_api`. Keep transitions near 200 ms: taps are ignored while a block is fading in.

## When the answer is an object in the scene

"Tap the planet with rings" needs a script, because a tap on a 3D object cannot write a card variable by itself. Use the script templates from `describe_script_api`: "hud-controller" on the scene root, driving the card attached to that same entity, and "target-item" on every candidate object (`describe_script_api` and `describe_ui_api`). The script keeps the score and pushes it into the card. Check it with `playtest_scene`. The rest of this skill still applies.

## Saving results

Only when the person asks. Then keep it in a data model (`list_datamodels`, `create_datamodel`), store the least that answers their need (a score, not a name), and say where the rows are. By default nothing is saved.

## Before you say it is done

1. `render_ui_card` for every screen: fix cut text, overlapping buttons and tap targets that are too small.
2. `render_ui_card` with `taps`, three runs: all right ends on "Result" with score M; all wrong ends with 0; tapping a right answer twice counts once. `run_flows` cannot check this: it follows screen links and does not run card variables.
3. Retry: after "Try again" the first question shows no colours and the score is 0.
4. `verify_scene`: no button without an action, no screen that nothing opens.
5. Report the number of questions and where the quiz starts, list any question whose answer you were unsure of, and ask the person to play it once in Preview on a phone.
