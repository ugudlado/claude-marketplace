# claude-marketplace: product

What claude-marketplace is, who it's for and the rules it must keep. Facts come from the README and `marketplace.json` unless marked "(inferred)".

## What it does

A marketplace of Claude Code plugins by Mahesh. Adding it with `/plugin marketplace add ugudlado/claude-marketplace` lets anyone install the listed plugins with `/plugin install <name>`. The catalog is `.claude-plugin/marketplace.json`; today it lists `lens` (a web dashboard to scan, browse and edit Claude Code configuration across scopes) and `hooksmith` (declarative YAML hook rules compiled to native Claude Code hooks). It is MIT licensed.

## Users

- Claude Code users who want these plugins, including the owner on his own machines.
- Used in the Claude Code terminal and IDE (inferred); there is no UI in this repo.

## Must

- Keep `marketplace.json` valid and each entry pointing at a real, released version of its plugin repo.
- Keep the README plugin table in step with the catalog.
- Stay a catalog only: each plugin's code and releases live in its own repo.

## Must not

- Contain plugin code, secrets or tokens (inferred).
- List a plugin version that has not been released in its repo (inferred).

## Not now

- Nothing recorded by the owner. The README lists only `lens`, although `hooksmith` is in the catalog; see [docs/setup-notes.md](docs/setup-notes.md).
