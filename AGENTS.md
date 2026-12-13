# Working on claude-marketplace (for agents)

claude-marketplace is Mahesh's Claude Code plugin marketplace (`ugudlado`): a Git repo whose `.claude-plugin/marketplace.json` lists plugins that people add with `/plugin marketplace add ugudlado/claude-marketplace` and install with `/plugin install <name>`. It holds only the catalog and README; each plugin's code lives in its own repo (`lens`, `hooksmith`) and is referenced by git URL and version. There is no build and no code. [README.md](README.md) is the user-facing guide.

## Commands

| What | Command |
| --- | --- |
| Lint | none |
| Types | none |
| Tests | none; check that the catalog is valid JSON: `python3 -m json.tool .claude-plugin/marketplace.json >/dev/null` |
| Build | none |
| Dev | none; to try a change, `/plugin marketplace add <path-to-this-checkout>` in Claude Code |

## Read before you change

- **What it is for and its constraints:** [PRODUCT.md](PRODUCT.md).
- **How it's laid out:** [docs/architecture.md](docs/architecture.md).
- **Decisions, upkeep log and known gaps:** [docs/setup-notes.md](docs/setup-notes.md).

## Rules

- There is no CI. Before you push or merge, check that `marketplace.json` parses and that each plugin entry has `name`, `version`, `source` and `description`.
- Whatever is on `main` is what `/plugin marketplace add` serves, so merge only changes you have checked.
- A plugin's `version` here must match a released version of that plugin's own repo; bump it here only after the plugin repo has released. Plugin code is changed in the plugin repo, never here.
- Adding or removing a plugin means updating both `.claude-plugin/marketplace.json` and the table in `README.md`.
- Nothing runs from the main checkout and there is no deploy; the repo is read from GitHub.
- `.claude/settings.json` is the repo's own Claude Code config (enabled plugins, skill overrides); changing it is a tracked-config change, so say why first.

<!-- shared-rules:start v=2a2a7c56 (synced from Hawkeye skills/project-setup/agent-files/shared-rules.md; edit it there) -->
## Shared rules (every project)

Every repo carries the same copy of this section: how this codebase is documented and changed. Don't edit it here: change the source in Hawkeye (`skills/project-setup/agent-files/shared-rules.md`) and sync it to the repos with `pnpm agent-files`.

### Project docs

Every repo has the same docs, and `AGENTS.md` links them under **Read before you change**:

- `PRODUCT.md`: what the product is, who it's for, what it must and must never do. Product truth; read it before changing behaviour.
- `docs/architecture.md`: how it's built: layers and where code goes, data flow, storage, integrations, and the decisions behind them.
- `docs/setup-notes.md`: decisions about tooling, the upkeep log, known gaps.
- `README.md`: how a person runs it.

When a change alters what one of these says, update it in the same PR. Keep `AGENTS.md` to what an agent needs every session and link the rest. `AGENTS.md` is the repo's only agent instruction file; there is no `CLAUDE.md`.

### Changing the code

- Keep the main checkout on `main` with no uncommitted changes. Do branch work in a worktree inside the repo's own `.tmp/` folder (`git worktree add .tmp/<slug> -b <branch>`; `.tmp/` is git-ignored).
- Commit, push, open or merge a PR only when asked. Run the repo's checks (the Commands above) before calling a PR ready; when the repo has no CI, paste the local results in the PR.
- After a merge, delete the branch locally and on `origin`. When cleaning up, compare a branch's content with `main`: `git branch --merged` misses squash merges.
- Secrets are never printed, logged or committed. Keep `.env*` ignored and an `.env.example` instead.
<!-- shared-rules:end -->
