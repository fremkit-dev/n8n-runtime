# n8n-runtime

The Fremkit container recipe for running [n8n](https://github.com/n8n-io/n8n).
Click "n8n" in the Fremkit dashboard and an environment running
n8n boots in seconds — no setup steps.

This repo is the canonical landing for the curated n8n template
in Fremkit. It does NOT contain n8n's source code; it pulls the
official upstream image at runtime via the devcontainer config below. The
upstream project lives at https://github.com/n8n-io/n8n.

## What's in here

- `.devcontainer/devcontainer.json` — Fremkit container recipe (image
  digest pinned, ports forwarded, postStart command configured)

## License

MIT for this recipe (Voidraft LLC). The n8n image itself is
distributed under its own license — see https://github.com/n8n-io/n8n for details.
