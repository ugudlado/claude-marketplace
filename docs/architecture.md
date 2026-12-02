# claude-marketplace: architecture

How claude-marketplace is built. Keep it short and current; update it in the PR that changes it. Written from the repository contents (inferred), not from an owner statement.

## Overview

A catalog repo with no code. `.claude-plugin/marketplace.json` has the marketplace name (`ugudlado`), the owner, a description and a `plugins` list. Each plugin entry has a `name`, `version`, `description` and a `source` of type `url` pointing at the plugin's own Git repository (`lens`, `hooksmith`). Claude Code reads this file from the repo's default branch when a user adds the marketplace, and clones the plugin repos when they install.

## Layers and where code goes

- `.claude-plugin/marketplace.json`: the catalog. A new plugin is one new entry here.
- `README.md`: the user-facing install instructions and plugin table. Update it with the catalog.
- `.claude/settings.json`: the repo's own Claude Code settings (enabled plugins, skill overrides), unrelated to what the marketplace serves.
- `AGENTS.md`, `PRODUCT.md`, `docs/`: agent and project docs.
- Plugin code does not belong here; it goes in the plugin's own repo.

## Data

None. The catalog JSON is the only data.

## Integrations

- GitHub: the repo itself is the distribution channel (`ugudlado/claude-marketplace`), and each plugin is cloned from its own `https://github.com/ugudlado/<plugin>.git`.
- Claude Code's plugin marketplace mechanism consumes `marketplace.json`.

## Decisions

- The marketplace pins each plugin by `version` and a git `url` source rather than vendoring plugin code, so releases happen in the plugin repos (inferred).
- No CI or schema check: with two entries the catalog is validated by hand (a known gap).
