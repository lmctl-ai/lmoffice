# Build and test

No source build happens in this repo. Verification is:

- `.github/workflows/public-ci.yml`: installs the pinned `@lmctl-ai/lmctl` compiler, runs `scripts/install-hosts.sh`, checks README links, images and autorun targets, and compiles/runs the examples.
- `qualify-private-draft.yml` and `qualify-platforms.yml`: qualification of a frozen private draft on the native platforms, then promotion.
- `tests/` holds the integration suite, the html-doc/css-doc corpus and release pipeline tests (`tests/README.md`).

Run locally with the compiler on PATH: `bash scripts/install-hosts.sh` then the Python tests under `tests/`.
