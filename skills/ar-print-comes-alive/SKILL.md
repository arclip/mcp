---
name: ar-print-comes-alive
description: 'Makes a printed piece come alive in AR: content over an image marker (a postcard, packaging, a poster, a book page, a business card), a decided behaviour when the marker leaves the frame, and a single call-to-action button. Use it when the person asks for AR on print, a live postcard or label, a poster that plays a video, or content that appears when the camera sees a picture.'
---

# Print that comes alive

Outcome: the viewer points a phone at the print, the content appears on it within a second, keeps making sense when the hand moves, and ends in one button.

Answer the person in the language they write in, and write on-screen text in that language.

## What you need from the person

- The artwork exactly as printed, as an image in the project (`list_project_resources`; from the team library use `import_library_resource`). Never generate or redraw the marker: the camera must see the same picture.
- The printed size in metres, width and height. A 15 x 10 cm postcard is 0.15 and 0.10. Never guess: every size in the scene hangs on it.
- What should appear, and the one action: the button text and the exact link.

If the artwork is nearly blank, glossy, or a repeating pattern, say that tracking may be weak and suggest a busier, matte area.

## 1. Anchor

`describe_anchor`, then `set_ar_anchor` on the scene root: type image, `imageId` the artwork resource, `physicalWidth` and `physicalHeight` in metres. For a QR code use type qr with its text and side length.

The print is the XY plane with the origin at its centre (`describe_anchor` states this), so content that rises out of the page grows along Z, not Y. Confirm with one `take_screenshot` before laying out the rest. `get_scene` reports the print size on the scene root.

## 2. Content

Put all content in one group named "Content" under the scene root. Pick one lead:

- A video over the print: `add_video_to_scene` with `fitToTrigger` true covers the print exactly. It starts muted and looping, because a browser will not autoplay with sound.
- An object rising from the print: a model 0.5 to 1 times the print's width (`measure_entities`, `fit_to_size`), standing on the page.
- Layers lifting off the artwork: flat images a few millimetres above the page.

Rules:

- Stay within the print, or at most 1.5 times its size. `verify_scene` warns when something is over 3 times the target.
- Nothing important behind the page plane.
- Light: one fill and one directional key (`get_space_settings` first). No floor, no background.

## 3. The reveal

Give the "Content" group an entrance of at most 1 second: `add_animation_template` (pop-in or fade-in), fired by an on-detect event that you add to the "Content" group with `add_event`. Tracking triggers travel down from the scene root to everything inside it.

Do NOT add or replace events on the scene root. Its own on-detect and on-lost events are what show and hide the whole scene; a root on-detect event without a show step leaves the scene invisible.

## 4. When the marker is lost: decide, do not leave it to chance

- Default: the scene hides when the print leaves the frame and returns, with the reveal, when it is seen again.
- Hold: set `holdOnLost` to true on the anchor. The scene then parks in front of the camera, fitted to the screen, and goes back onto the print when it is seen again. Lost events never fire and the reveal does not replay.

Choose hold when there is something to watch, read or press: a video, a text, the button. A viewer lowers the phone within seconds, and with the default the button disappears with the content. Choose the default only when the content makes sense solely glued to the artwork (eyes that blink on a portrait). Say which one you chose and why.

## 5. One call-to-action

One overlay UI design on the scene (`create_ui_design` with `place: "overlay"`, one screen; built-in `ui-design` skill): ONE button at the bottom, at least 44 px tall, on a dark panel so it reads over the camera feed. Its ON_CLICK reaction has one `URL` action whose url is the person's link. Use the address exactly as given. No second button, no form.

The design is on screen only while the scene is shown. If the lead is a video with sound, add a small "Sound" button to the same screen (a `RUN_STEPS` action; the step is in `list_event_types`) instead of unmuting by yourself, and check it in Preview.

## Before you say it is done

1. `verify_scene`: no errors, nothing oversized for the target.
2. `measure_entities` on the "Content" group: it fits the print.
3. `take_screenshot` with frame "scene", then view "side": content sits on the page and rises the right way.
4. `render_ui_design` for the screen: one button, nothing cut. `run_flows` with `{ press: "<design>/<screen>/<button>" }` runs its reaction.
5. Read the link and the printed size back to the person.
6. Say what needs a phone and a real print at the stated size, in Preview: how fast it is recognised, the reveal, moving the phone away and back, the button. Add that a marker scene does not open on a computer: the player asks to open the link on a phone.
