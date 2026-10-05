Welcome to the paradox-toolkit-cli wiki!

# Paradox Toolkit CLI

`pxtk` provides standalone commands and local MCP tools for Paradox mod research, saved-file validation and content preparation. VS Code is optional. The CLI shares its parser, game profiles, documentation, Tiger helpers and texture codecs with the [Paradox Modding Toolkit](https://github.com/JDeffner/paradox-modding-toolkit).

## Versions covered here

This wiki distinguishes the [v0.1.0 prerelease](https://github.com/JDeffner/paradox-toolkit-cli/releases/tag/v0.1.0) base interface from **unreleased source workflows on `feat/toolkit-workflows`**. The base interface exposes 15 MCP tools. The source branch exposes 21. The new workflows are translation synchronization, symbol rename, precise definition editing, conflict reports, vanilla import, local release staging and migration review. They are marked unreleased on their pages. A source build can still report package version `0.1.0`; that number alone does not identify its command set.

The prerelease provides a [CLI tarball](https://github.com/JDeffner/paradox-toolkit-cli/releases/download/v0.1.0/px-lsp-cli-0.1.0.tgz), [SHA-256 checksums](https://github.com/JDeffner/paradox-toolkit-cli/releases/download/v0.1.0/SHA256SUMS.txt) and [release audit](https://github.com/JDeffner/paradox-toolkit-cli/releases/download/v0.1.0/AUDIT-2026-10-05.html). Do not assume a source-only command exists in that tarball. Check `pxtk --help` or MCP tool discovery.

## Start with a saved mod

1. [Install or build pxtk](Getting-Started).
2. [Select the game, mod and sources](Configuration).
3. Run `pxtk status --json`, then search, inspect and read relevant source.
4. Preview a change, review its files and apply the same request with its token.
5. Validate saved files and observe the intended behavior in the game.

The profiles include `ck3`, `vic3` and `eu5`. Available scaffolds, validation and loading rules come from each profile. Selecting a profile does not certify every feature or game patch.

## Find a task

| Task | Page |
| --- | --- |
| Install, configure and run a first query | [Getting Started](Getting-Started) |
| Set paths, dependency order and portable defaults | [Configuration](Configuration) |
| Choose a command and understand its result | [Command Reference](Command-Reference) |
| Connect an MCP client or use the portable skill | [MCP and Agents](MCP-and-Agents) |
| Preview edits, maintain localization and prepare images | [Editing and Localization](Editing-and-Localization) |
| Review ordered mods, copy vanilla files and stage a release | [Conflicts, Import and Packaging](Conflicts-Import-and-Packaging) |
| Discover migration recipes and review plans | [Migrations](Migrations) |
| Diagnose incomplete checks and understand coverage | [Troubleshooting and Limits](Troubleshooting-and-Limits) |
| Build, test and update the shared core | [Development](Development) |

## Working boundary

Commands read saved files and cannot see unsaved editor buffers. Vanilla and dependency mods are read-only reference inputs. Writers preview by default; explicit write mode applies disk changes. A batch is not a filesystem transaction, so failures report completed files. Static checks and a successful launch do not establish gameplay behavior.

The package contains its compiled LSP, game data and licenses. It does not install a game or Tiger, and it makes no model API calls. MCP runs locally over stdio.

The repository [README](https://github.com/JDeffner/paradox-toolkit-cli/blob/main/README.md) and [JSON/MCP protocol](https://github.com/JDeffner/paradox-toolkit-cli/blob/main/docs/PROTOCOL.md) are the canonical project references. For unreleased fields, use the [workflow branch protocol](https://github.com/JDeffner/paradox-toolkit-cli/blob/feat/toolkit-workflows/docs/PROTOCOL.md).
