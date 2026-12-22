## AI film studio

### Image models
- `Nano Banana Pro` (`nano_banana_pro`) — access: `Higgsfield (MCP tools; CLI: higgsfield)`

### Video models
- Primary: `Seedance 2.5` (`seedance_2_5`) — access: `Higgsfield (MCP tools; CLI: higgsfield)`
  - limits: `4–30 s`, `4k`, refs `30/10/10`, start/end frame `yes`, draft-then-finalize `yes`
- Alternate: `Muse 2` (`muse_video_2_0`) — access: `Higgsfield (MCP tools; CLI: higgsfield)`
  - limits: `4–30 s`, `720p`, refs `20/5/5`, start/end frame `no`, draft-then-finalize `no`
- Alternate: `Seedance 2.6` (`seedance_2_6`) — access: `Higgsfield (MCP tools; CLI: higgsfield)`
  - limits: `4–30 s`, `4k`, refs `30/10/10`, start/end frame `yes`, draft-then-finalize `no`
  - use: a scene whose movement or blocking keeps failing on Seedance 2.5 moves here as a whole scene
- Routing: one video model per scene, recorded on the scene row and in every prompt header; never mixed within a scene.

### Working defaults
- Clip length habit: `10–15 s; 30 s one-shot allowed`
- Output folder: `film/`
