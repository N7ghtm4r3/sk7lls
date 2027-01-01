# Upstream provenance

Adapted from [`emiliodominguez/threejs-skills`](https://github.com/emiliodominguez/threejs-skills/tree/37023d61547c0e60c10641b225b5f882ea91839b/skills/threejs-assets) (path `skills/threejs-assets`) at commit:

```text
37023d61547c0e60c10641b225b5f882ea91839b
```

The adjacent `LICENSE` is the byte-identical upstream MIT license (repository root `LICENSE`).

## Local edits

- Renamed `SKILL.md` to `GUIDE.md` and removed its frontmatter and `agents/openai.yaml`, so hosts load it as a reference
  of `render-scene`.
- Replaced the hand-offs to `threejs-model-inspect` and `threejs-model-generate`, which this library does not carry, with
  a size and origin check.
- Kept `scripts/fetch.mjs` byte-identical. Its zip warning still names `threejs-model-inspect`; apply the size and origin
  check in `GUIDE.md` instead.
