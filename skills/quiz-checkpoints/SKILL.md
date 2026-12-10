---
name: quiz-checkpoints
description: 'Adds a knowledge check to a scene that already exists: 3 to 10 questions in a UI design, one point per right answer, feedback after each answer, and a result screen with a retry. Use it when the person asks for a quiz, a test, questions, a check of understanding or a score at the end of a lesson, a tour or a demo.'
---

# A knowledge check on top of an existing scene

Outcome: the scene stays as it is and gains a quiz: questions one at a time, instant feedback, a score, a result screen, a retry. All of it lives in ONE UI design (screens, click rules, project variables), so there is no script to break.

Answer the person in the language they write in, and write the questions in that language.

## Before building

- This is an EDIT. Read the scene (`get_scene`) and its UI (`list_ui_designs`, then `get_ui_design` on the overlay). Do not move, rename or rebuild anything that is there.
- Questions come from the person, or from what the scene itself shows and says. If you write them, show the list with the right answers marked and say it needs a check. Never invent a fact to make a question.
- Decide where the quiz starts: (a) a "Quiz" button on the last screen of an overlay design that already exists, or (b) a design of its own that opens on a start screen. If the scene already has an overlay design, prefer (a): add the quiz as more screens of that design (`edit_ui_design`: `addScreen`, `addElements`, `setRules`), so two full-screen overlays never cover each other.

## Shape

- 3 questions by default, 10 at most: that is 12 screens with the start and the result.
- One sentence per question, 90 characters at most. 3 or 4 answers of at most 40 characters, exactly one right. Vary the position of the right answer.
- No trick questions, no "all of the above", no negatives ("which is NOT").
- One point per right answer. No timer unless asked.

## Build

1. `create_ui_design` with `place: "overlay"` (built-in `ui-screens` skill): screens "Start", "Question 1" to "Question N", "Result". Each answer is a button named for its place ("Q1 A", "Q1 B", "Q1 C"). Each question also has a "Next" button with a `navigate` rule to the following screen. Under (a), add the same screens with `addScreen` and a "Quiz" button with a `navigate` rule.
2. Declare the project variables with `fields` (scope "project", or `set_project_variables`): a number `quiz_score` starting at 0, and one number per question, `quiz_q1`, `quiz_q2` … starting at 0 (0 means unanswered, otherwise the number of the chosen answer). Project variables are shared by the whole project, so keep the `quiz_` prefix: nothing else may read or write them.
3. Give every answer button ONE click rule with `when` its question's variable equals 0 (so a second tap does nothing). Its actions run in this order: for the right answer only, `setVariable` `quiz_score` mode add, value 1; then `setVariable` `quiz_qN` to this answer's number. The score is counted before the flag closes the question.
4. Feedback on the same screen, driven by the flag: once `quiz_qN` is not 0 the right answer shows a tick and a green layer (`visibleFrom` `quiz_qN`), a wrong choice a cross and a red layer (`bind` visible: `quiz_qN` equals its number), a one-line explanation appears, and "Next" appears only then (`visibleFrom`).
5. Result screen: "You got" + the score (`textFrom` `quiz_score`) + "of M"; one line per band (all right, more than half, less than half) shown by a visible binding on the score, never a put-down; "Try again" has one click rule: `setVariable` `quiz_score` to 0 and every `quiz_qN` to 0, then `navigate` to "Question 1" (reset BEFORE it switches); a second button returns to the scene (`runSteps` with the `ui_design_navigate` step, action hide).

Exact rule, action and binding shapes are in `describe_ui_api`.

## When the answer is an object in the scene

"Tap the planet with rings" needs a script, because a tap on a 3D object cannot write a project variable by itself. Use the script templates from `describe_script_api`: "hud-controller" on the scene root, which writes the score into the project variables the design shows (`ctx.setGlobal`), and "target-item" on every candidate object (built-in `scripting` and `ui-design` skills). The script keeps the score; the design only shows it. Check it with `playtest_scene`. The rest of this skill still applies.

## Saving results

Only when the person asks. Then follow the built-in `stored-data` skill, store the least that answers their need (a score, not a name), and say where the rows are. By default nothing is saved.

## Before you say it is done

1. `render_ui_design` for every screen: fix cut text, overlapping buttons and tap targets that are too small.
2. `run_flows` with presses like `{ press: "Quiz/Question 1/Q1 A" }` and `{ press: "Quiz/Question 1/Next" }`, ending in `expect` `{ target: <design>, screen: "Result" }`: one flow all right, one all wrong, one that presses a right answer twice, one that ends with "Try again" and expects screen "Question 1". A flow asserts the screen reached, not the number shown: play it once in Preview to read the score on "Result" (M of M all right, 0 all wrong, counted once for a double tap) and to see that the first question shows no colours after the retry.
3. `verify_scene`: no button without a rule, no screen that nothing opens.
4. Report the number of questions and where the quiz starts, list any question whose answer you were unsure of, and ask the person to play it once in Preview on a phone.
