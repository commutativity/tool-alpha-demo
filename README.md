# tool-alpha-demo

This repository demonstrates a documentation-only consumer that reuses centrally maintained user documentation through a Git submodule.

## Local Context

Tool Alpha is presented as an internal onboarding-focused tool. Its repository keeps only a short local introduction while the common user guidance lives in shared documentation.

## Documentation Entry Points

- Local overview: `docs/README.md`
- Shared documentation: `docs/shared-docs/docs/index.md`

## Clone Note

Clone with submodules when possible:

```bash
git clone --recurse-submodules <repo-url>
```
