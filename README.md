# @outfitter/actions

> Shared GitHub Actions for Outfitter projects.

## Belay is retired

Belay, a zero-config reusable CI workflow (`belay.yml`) with a language and risk detector, was retired on 2026-12-19 and removed from this repository.

- No Outfitter repository called `outfitter-dev/actions` workflows when it was retired. Trails, Skillset and the monorepo run their own commands.
- Outfitter CI now runs on Buildkite and is judged by the Forge gate. See [outfitter-dev/forge](https://github.com/outfitter-dev/forge).
- The Belay code, docs and PRD remain in git history. The last commit with them is [7f065cb](https://github.com/outfitter-dev/actions/commit/7f065cb).
- Decision record: [FOR-20](https://linear.app/outfitter/issue/FOR-20) and [FOR-21](https://linear.app/outfitter/issue/FOR-21).

## What remains

- `packages/shared`: small private TypeScript helpers.
- `.github/workflows/publish.yml`: the Changesets publish workflow.

## License

MIT
