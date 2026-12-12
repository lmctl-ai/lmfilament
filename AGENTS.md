# AGENTS.md

lmfilament drives Google Filament (3D rendering) from lmscript through the `_lmcode_` host mechanism. This repository is the public face only: README, docs, images, and `examples/*.lms`. Implementation source is private (`lmctlhq/lmfilament`); binaries (Linux x64/arm64) are released from there.

## Relationships

```repo-map
repo: lmctl-ai/lmfilament
docs_for: lmctlhq/lmfilament
```

## Layout

- `README.md`: gallery, install, and usage.
- `examples/`: runnable `.lms` programs (run with `lmctl autorun <file or raw URL>`).
- `docs/`: images and videos; `scripts/install-hosts.sh` installs released hosts for examples.
- `.github/workflows/public-ci.yml`: manual (workflow_dispatch) check of README links, images and autorun targets.

## Rules for agents

- Docs and examples only; there is no host source here. The README Build section describes the private repo.
- Keep README image links and example file names in sync.
- Licences: README, docs, images and examples are MIT (`LICENSE-examples`); binaries use `LICENSE`.
- Do not edit CI unless asked. Never commit secrets.
- Start with [durable-memory/index.md](durable-memory/index.md) for project context, checks, and decisions.

## Check

Needs Node 24 and `npm install -g @lmctl-ai/lmctl`, then run an example: `lmctl autorun examples/<name>.lms`.
