---
name: shot-prompt
description: Turn a shot card into a 15-block prompt before video. Use when every in-frame asset is locked and a shot is ready to generate.
---

# Shot Prompt

Turn one shot card and its locked asset passports into one versioned prompt.
Keep the fifteen blocks in the fixed order below.

## Start

1. Read the `## AI film studio` section in the project's `CLAUDE.md` or `AGENTS.md`.
2. Use the configured video model only as the destination for the finished prompt.
3. If the section is missing, tell the user to run setup first.
4. Continue if requested by asking which video model they use and how they submit prompts.
5. Locate the shot card in `/prompts/`, `/docs/registry.md`, `/docs/breakdown.md`, and the passports of every in-frame asset under `/assets/`.
6. If `/prompts/` or `/docs/` is missing, offer to create the needed folder in the studio tree.
7. Ask which one scene and shot to write.

Ask one question at a time throughout.

## Enforce the asset gate

List every character, state variant, location, and prop named in the shot card.
Match each exact tag and version to `/docs/registry.md`.
Require every row to be `locked` before producing a generation-ready prompt.
If any asset is missing or draft, name it, keep the shot blocked, and direct the user to asset-passport or stress-test.
Do not silently substitute another version or base asset.

Read each locked passport.
Copy every active canonical descriptor verbatim.
Do not shorten, paraphrase, or clean up a descriptor inside the prompt.

## Resolve the shot card

Carry forward its identity, direction, and camera/edit lanes.
Confirm that the clip contains one action and runs for 10–15 seconds.
(Local addition: a card marked `30 s — one-shot` runs for 30 seconds with one action per beat; see the one-shot section below.)
Move any sign, screen, title, or other in-frame text to `/docs/text-tasks.md`; keep it out of generation.
Ask the user about one missing field at a time.

## Write the fifteen blocks

Use numbered headings and this exact order:

1. **Scene context** — Open with `EXACT N CHARACTERS — NO DUPLICATES`, using the exact count. State the scene, shot goal, and one action.
2. **Active references** — Paste every in-frame asset descriptor verbatim and identify its unchanged reference files.
3. **Location map** — Give positions and distances in metres. State the line the camera never crosses.
4. **First-frame blocking** — Place each character, prop, and the camera at the first frame. Begin with everyone already in place for the shot.
5. **Format mode** — State the required frame format and whether the configured workflow starts from text or an image.
6. **Optics** — Use one lens for the shot. Change field of view only on a hard cut.
7. **Camera body** — Describe the camera as a physical body: position, height, angle, support, movement, path, and stopping point.
8. **Action timing** — Break the single action into beats of 0.3–0.8 seconds across the clip.
9. **Physics** — State persistent physical consequences. Damage remains visible and debris stays where it lands.
10. **Lighting** — Use the location passport's light character and palette. Describe shaped light from its actual sources.
11. **Audio** — Include ambience, in-frame sound, and each verbatim dialogue line in exact quotation marks.
12. **Character acting** — Direct posture, gesture, breath, gaze, reaction, and living eye behaviour for each character.
13. **Style prefix** — Apply the locked visual style and give a `60:30:10` dominant, secondary, and accent colour line.
14. **Quality bar** — State the required reference match, anatomy, material, motion, continuity, lip-sync, and artifact standard.
15. **Positive constraints** — Rewrite every prohibition as what is visibly present, then add a concrete failure clause for the shot's known risk.

### Article rules inside the blocks (local addition)

These rules come from the pipeline article the skills were built from. They sharpen blocks 2, 7 and 8 without changing the order or the count.

- **Block 2, reference roles.** Every attached image, clip, or audio file gets two lines: what it controls, and what it must not touch.
  Write `@video1 defines motion and pacing. Do not take identity, clothing, or scene from it.`, never only the first half.
  A reference with no "must not touch" line is incomplete; do not mark the prompt generation-ready.
- **Block 7, motion grammar.** Name the camera move and pair it with an event that happens during the clip.
  A dolly past a standing figure is a still image that drifts; the same dolly while the sail tears loose is a film.
  State that no figure in frame is frozen: give every figure a visible, continuous behaviour.
- **Block 8, edge handles.** The edit trims about half a second from both ends of nearly every take, because clips drift at their edges.
  Place the action so nothing that must survive the cut happens in the first or last half second.

### 30-second one-shot (local addition)

When the shot card's Running time reads `30 s — one-shot`, keep all fifteen blocks and write block 8 as four timed beats:

1. `0–6 s` — sets the scene
2. `6–14 s` — builds
3. `14–24 s` — turns
4. `24–30 s` — resolves

Under each beat, write the full detail set again with its timestamps: who is where, the camera's position and move, the beat's one action in 0.3–0.8 second sub-beats, the sound and any dialogue line in exact quotes, and the light.
Do not write "as before" or "same as beat 1": a beat that refers back is a beat the model forgets.
Block 7 names how the camera travels across all four beats; block 6 keeps one lens for the whole 30 seconds, because there is no hard cut inside a one-shot.
Accept the take against all four beats; a one-shot that fails one beat fails as a whole.

Do not add a negative-prompt section.
Keep the exact quoted dialogue from the shot card.
Keep block content specific enough to verify in the resulting take.

## Save a version

Create the prompt in `/prompts/` using the project's existing naming pattern.
If no pattern exists, use `<scene>-<shot>-prompt-v<version>.md`.
Preserve earlier versions instead of overwriting them.
Record which locked passport versions the prompt uses.

## Pick the video model (local addition)

Use the model recorded on the scene's row in `/docs/breakdown.md`.
If none is recorded and the shared section lists more than one video model, ask which one, record it on the scene row, and use it for every shot in that scene.
Start the prompt file with a header naming the model, its Higgsfield model ID, and the parameters used (duration, resolution, aspect ratio, mode, audio on or off).

Check the shot against that model's limits before writing a generation-ready prompt:

- the duration is within its range;
- the count of image, video, and audio references is within its budget;
- the shot does not need a start or end frame the model cannot take.

If any check fails, say which, and offer to cut references, simplify the shot, or move the whole scene to the other model.
Changing a scene's model is a full re-prompt of that scene, not a one-line edit.

## Run it on Higgsfield (local addition)

When the shared section records Higgsfield access, you may run the generation yourself instead of handing the prompt to the user.

1. Upload each locked reference file once with the Higgsfield media tools and record its media ID in the passport, next to the file path. Reuse that ID afterwards; never re-upload a renamed or regenerated copy.
2. Give each reference its role (`image_references`, `video_references`, `audio_references`; on Seedance, `start_image` or `end_image` only when the shot must open or close on that exact picture).
3. Get the cost with the Higgsfield cost estimate tool, show it to the user, and generate only after they agree. A "yes" to one take covers that take only, unless the user sets a budget for a run of takes.
4. Record the job ID and result URL in the generation log's Result cell, and save the download under `/generations/sc<NN>/` when the user wants local copies.

On Seedance 2.5, iterate on 480p drafts (`draft: true`) and finalize only the accepted take at 1080p by passing its `draft_job_id`.
The finalized file is the one that goes to `/selects/`; run the acceptance checklist again on it before giving it a final name.
The first take of each locked asset on a model it has not run on yet is checked against its passport before the rest of the scene is generated.
Muse 2 has no draft mode and tops out at 720p: every Muse 2 attempt is a full-price 720p take, and an accepted Muse 2 take is upscaled before it sits next to 1080p material in the edit.

## Iterate surgically

After each generation, append one row to `/docs/generation-log.md` with:

```markdown
| shot id | prompt version | what changed | result | verdict |
```

Change exactly one line for the next prompt version and keep every other line verbatim.
Record the output path and verdict before trying again.
If the shot fails after 10–15 iterations, stop polishing words.
Choose one structural simplification with the user: split the shot in two, drop an action, or change the angle.

## Accept or reject the take

Accept only when all checks pass:

- characters and location match their references;
- hands, teeth, objects, and surfaces carry no artifacts or random text;
- camera movement follows the shot card;
- performance and lip-sync hold;
- eye-line, axis, size, and light cut with neighbouring shots;
- the world palette matches.

Give an accepted take its final name in `/selects/sc<NN>/`.
Keep raw outputs in `/generations/sc<NN>/`.
The editor works only from `/selects/`, never from raw generations.

## Finish

Report the prompt path and version, the locked passports used, any unresolved issue, and the next generation-log action.
