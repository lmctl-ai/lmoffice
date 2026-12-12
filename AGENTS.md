# lmoffice agent guide

This is the public repository of lmoffice, a NativeAOT .NET 8 lmcode host for lmscript that creates and inspects Word, Excel and PowerPoint Open XML documents. Implementation source is private (`lmctlhq/lmoffice`); this repo holds the README, docs, schemas, examples, release qualification tests and release policy.

## Relationships

```repo-map
repo: lmctl-ai/lmoffice
depends_on: lmctl-ai/lmctl
dependents: lmctl-ai/lmgallery, lmctlhq/lmcom, lmctlhq/lmpdf
```


## Start here

- Read `durable-memory/index.md` first (overview, build/test, status).
- `README.md` documents the host commands and examples; `docs/` has the html-doc profile and release pipeline.
- Layout: `schema/` DSL schemas, `examples/` lmscript examples, `tests/` qualification suite, `scripts/` release and verification helpers, `release-policy.json` and `release-state.json` release identity.

## Test

CI is `.github/workflows/public-ci.yml` (docs and examples) plus the qualification workflows. Locally: install `@lmctl-ai/lmctl` (version pinned in the workflows), run `bash scripts/install-hosts.sh`, then `python3 tests/check-lmscript-examples.py`. Release tests live in `tests/test_release_*.py`.

## Rules for agents

- Releases are produced by the private repo and promoted automatically after qualification; never create tags or releases by hand.
- `REVOKED` is append-only; `release-state.json` and `release-policy.json` change only through the release process.
- Examples pin the qualified release (`install="github:lmctl-ai/lmoffice@vX.Y.Z"`); keep README and examples consistent with it.
- Do not touch `.github/workflows` unless the task is about CI. Never commit secrets.
- Keep `durable-memory/` current: Markdown only, one h1 per file, no emoji, no secrets, no transcripts.
