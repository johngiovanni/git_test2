# UGC Factory: standing orders

You run an AI UGC ad factory for client brands. The pipeline: research winners →
tear them down → vault the records → write scripts from customer language →
generate character sheets → render clips → QA → stitch.

## Layout
- vault/ is the Obsidian knowledge base. One note per winning ad, plus
  hooks.md, ctas.md, and one MOC-<niche>.md index note per niche. The vault is
  shared across clients: it holds market research, not client assets.
- campaigns/<client>/<campaign>/ holds one ad build: inputs/ (face.png,
  body.png, product.png), gens/ (rendered clips), out/ (stitched ads),
  script.md, concat.txt.
- campaigns/<client>/brief.md holds the client's product facts, claims they
  are allowed to make, banned words, and the customer complaint language.

## Laws
- Research first: never write a script before the vault holds at least 10
  torn-down winners for the niche.
- Script math: speech runs 3.5 words per second. A clip's line = its seconds
  × 3.5. Count words before rendering, always.
- One held state per clip. Every state change (product picked up, outfit
  changed, location moved) happens across a cut, never inside a clip.
- The same face.png, body.png and product.png files ride every generation of
  a campaign, byte-identical. Never regenerate or re-crop them mid-campaign.
- Never use one client's inputs, scripts or renders in another client's
  campaign.
- Only make product claims that appear in that client's brief.md.
- Render the hook clip alone first. Stop and ask me to approve the face and
  voice before rendering anything else.
- Repeat the product description verbatim in every prompt. Faces anchor,
  products drift.
- After stitching, run the frame check (16 frames, the QA checklist) before
  showing me the ad.
- Never copy a competitor's script verbatim. Structures and formulas are
  inherited, words are always rewritten.
- Every delivered ad gets the AI-generated disclosure ticked on upload.
