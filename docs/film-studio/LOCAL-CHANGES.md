# Local changes to the film studio skills

Everything below sits under headings or lines marked `(local addition)` in
the skill files. The author's text is unchanged; `git diff 4f07002 -- .claude/skills`
shows exactly what was added.

## Second video model (Muse 2 next to Seedance 2.5)

- `setup/references/higgsfield-video-models.md`: limits of `seedance_2_5`
  and `muse_video_2_0` on Higgsfield, checked 2026-12-22, plus the rules for
  using two models in one film.
- `setup`: asks about a second video model, records primary and alternate
  with their limits, and writes the routing rule into the shared section.
- `film-breakdown`: asks which model each scene uses and records it on the
  scene row. One model per scene, never mixed inside a scene.
- `shot-prompt`: reads the scene's model, writes it in the prompt header,
  checks duration, reference budget and start/end-frame needs against that
  model, and treats a model switch as a full re-prompt of the scene.

## Running generations on Higgsfield

- `asset-passport`, `stress-test`, `shot-prompt`: when Higgsfield access is
  recorded, the agent may run the generation itself. It shows the cost
  first, generates only after approval, records job and media IDs, and
  reuses approved reference media IDs instead of re-uploading.
- `shot-prompt`: on Seedance 2.5, iterate on cheap 480p drafts and finalize
  only the accepted take at 1080p. On Muse 2 (720p, no drafts), upscale an
  accepted take before it goes next to 1080p material.

## Rules from the article the skills left out

- `setup`, `film-breakdown`, `shot-prompt`: a 30-second one-shot mode with
  four timed beats (0–6 sets the scene, 6–14 builds, 14–24 turns, 24–30
  resolves), the full detail set written again for each beat.
- `shot-prompt`: every reference states what it controls and what it must
  not touch; every camera move is paired with an event, with no frozen
  figures; action stays out of the first and last half second, which the
  edit trims.
