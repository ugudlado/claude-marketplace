# Setup notes

Decisions about claude-marketplace's tooling and checks, the upkeep log, and gaps that are known but not yet fixed. Newest first.

## 2026-12-02: agent docs

- `AGENTS.md` (repo facts plus the synced shared rules, the only agent instruction file), `PRODUCT.md`, `docs/architecture.md` and this file follow Hawkeye's agent-files standard; `.tmp/` is git-ignored for worktrees.
- The old `AGENTS.md` held only the retired agentmemory and cc-profile block (hub address, scratchpad slots, orchestration notes); it was replaced by the repo's own part, nothing else in it was repo-specific.
- Skills are installed per repo (`skills-lock.json`): the development skills from `ugudlado/agent-skills` and `project-setup` from `ugudlado/hawkeye`. The lock previously pointed at `ugudlado/skills` `roles/*`. `commit-group` (`ugudlado/skills`) and `find-skills` (`vercel-labs/skills`) were already pinned and stay. The sync's restore step (`npx -y skills@1.10.0 install -a claude-code codex -y`) failed in the sandbox; rerun it after cloning.

## Known gaps (not filled on purpose)

- No CI, schema validation or tests; the catalog is checked by hand.
- `.claude/settings.json` still enables the `agentmemory` plugin and its marketplace (retired in favour of Basic Memory); left as is, since it is tracked config. `.claude/profiles` is a tracked leftover from the cc-profile era (it lists `base` and `plugin-dev`).
- The README table lists `lens` only; `hooksmith` is in `marketplace.json` but not documented there.
- `PRODUCT.md` and `docs/architecture.md` were written from the repo contents, not confirmed by the owner.
