# Higgsfield video models (local addition)

A snapshot of the video models this project may route through Higgsfield,
checked against Higgsfield's model list on 2026-12-22. Models change in
months: before relying on a limit, re-check it with the Higgsfield
`models_explore` tool (`action: get`, `model_id: <id>`), and update this file
if anything moved.

Use this file only for a model the user has named. It is a lookup table,
not a recommendation.

## Seedance 2.5 (primary)

- Higgsfield model ID: `seedance_2_5`
- Provider: ByteDance
- Duration: 4–30 s, whole seconds
- Resolution: 480p (draft), 720p, 1080p, 4k
- Modes: `t2v`, `omni_reference`, `video_edit`, `video_extension`
  (`extension_mode`: `forward` or `backward`)
- References: up to 30 images across `image_references`, `start_image` and
  `end_image`; up to 10 `video_references`; up to 10 `audio_references`
- Start / end frame: yes (`start_image`, `end_image`, in `omni_reference` mode)
- Native audio: yes (`generate_audio`, on by default)
- Draft workflow: `draft: true` (or 480p) makes a cheap 480p draft that can be
  finalized at 1080p (or 4k) within seven days by passing `draft_job_id`.
  The final renders the draft's full duration.
- Aspect ratios: auto, 21:9, 16:9, 4:3, 1:1, 3:4, 9:16

## Muse Video 2.0 (alternate)

- Higgsfield model ID: `muse_video_2_0`
- Provider: Meta
- Duration: 4–30 s, whole seconds
- Resolution: 720p only
- Modes: `generate`, `video_edit`, `video_extend`
- References: up to 20 `image_references`; up to 5 `video_references`
  (each at least 4 s, 30 s in total; editing takes exactly one; extension
  continues the first one); up to 5 `audio_references`
- Start / end frame: no
- Native audio: yes
- Draft workflow: none
- Aspect ratios: 16:9, 9:16, 4:3, 3:4, 1:1, 21:9

## Seedance 2.6 (alternate for complex movement)

- Higgsfield model ID: `seedance_2_6`
- Provider: ByteDance
- Duration: 4–30 s, whole seconds
- Resolution: 720p, 1080p, 4k (no 480p)
- Modes: `t2v`, `omni_reference`, `video_edit`, `video_extension`
  (`extension_mode`: `forward` or `backward`)
- References: up to 30 images across `image_references`, `start_image` and
  `end_image`; up to 10 `video_references`; up to 10 `audio_references`
- Start / end frame: yes (`start_image`, `end_image`, in `omni_reference` mode)
- Native audio: yes (`generate_audio`, on by default)
- Draft workflow: none. Every attempt is a full render at 720p or above, and
  a 720p take re-rendered at 1080p is a new take, not the same one.
- Aspect ratios: auto, 21:9, 16:9, 4:3, 1:1, 3:4, 9:16
- Use in this project: a scene moves from Seedance 2.5 to 2.6 when its
  movement or blocking keeps failing on 2.5 (reviews credit 2.6 with
  following detailed movement and camera instructions more closely). The
  whole scene moves, never one shot. Iterate at the scene's final resolution.

## Differences that change a prompt or a plan

| | Seedance 2.5 | Seedance 2.6 | Muse 2 |
|---|---|---|---|
| Top resolution | 4k | 4k | 720p |
| Image references | 30 | 30 | 20 |
| Video references | 10 | 10 | 5 (30 s total) |
| Audio references | 10 | 10 | 5 |
| Start / end frame | yes | yes | no |
| Cheap draft, then finalize | yes | no | no |

- A shot whose references exceed Muse 2's budget cannot run on Muse 2 as
  written: cut references or keep it on Seedance.
- A shot that must open on an approved keyframe (`start_image`) or continue
  the previous shot's last frame needs Seedance.
- Muse 2 output is 720p: a Muse 2 take cut next to 1080p Seedance takes needs
  an upscale (Higgsfield `upscale_video`) before the edit, and the colorist
  should know which takes came from which model.

## Same film, two models

The pipeline runs on one video model on purpose: one prompt grammar, one set
of quirks, one consistency behaviour. A second model is allowed, under these
rules:

1. Choose the model per scene, not per shot. Every shot in a scene uses the
   same model, so neighbouring shots match.
2. Record the model on the scene row in `/docs/breakdown.md` (in the scene's
   Status cell, e.g. `model: muse_video_2_0`) and in every prompt file's header.
3. A passport that passed stress-test still holds: passports are model-free
   text plus reference images. But the first video take of each locked asset
   on a model it has not run on yet gets checked against the passport before
   the scene goes ahead.
4. Switching a scene's model mid-scene counts as a full re-prompt of that
   scene, not a one-line edit: log it as such in the generation log.
