# Getting started

Use Node **22.22.2 or newer** and pnpm. No Toolkit checkout or VS Code installation is needed to run an installed CLI package.

## Install a published artifact

Download [px-lsp-cli-0.1.0.tgz](https://github.com/JDeffner/paradox-toolkit-cli/releases/download/v0.1.0/px-lsp-cli-0.1.0.tgz) from the [v0.1.0 prerelease](https://github.com/JDeffner/paradox-toolkit-cli/releases/tag/v0.1.0), then install the local archive:

```sh
pnpm add -g ./px-lsp-cli-0.1.0.tgz
pxtk --version
pxtk --help
```

The initial distribution uses GitHub archives, not an npm registry release. The release includes [SHA256SUMS.txt](https://github.com/JDeffner/paradox-toolkit-cli/releases/download/v0.1.0/SHA256SUMS.txt) for artifact verification. If `pxtk` is absent from PATH, correct pnpm's global executable path or invoke `node <installed-package>/dist/pxtk.cjs` with the same arguments. Image preparation requires the package's optional native Sharp dependencies.

## Build from source

```sh
git clone https://github.com/JDeffner/paradox-toolkit-cli.git
cd paradox-toolkit-cli
pnpm install --frozen-lockfile
pnpm run compile
pnpm pxtk --help
pnpm pack --pack-destination .local/artifacts
```

Install the resulting tarball with `pnpm add -g <tarball>`, or continue using `pnpm pxtk` from the checkout. Builds use the pinned core archives in the repository and do not require a second source checkout.

**Unreleased:** to build the seven additional workflows, check out `feat/toolkit-workflows` before installation and compilation:

```sh
git switch feat/toolkit-workflows
pnpm install --frozen-lockfile
pnpm run compile
pnpm pxtk --help
```

## Configure an existing mod

Select an existing saved mod and an explicit game. This PowerShell example previews configuration, displays it and applies the reviewed request:

```powershell
$initArgs = @("init", "--game", "ck3", "--mod", "<existing-mod>", "--json")
$preview = pxtk @initArgs | ConvertFrom-Json
if ($LASTEXITCODE -ne 0) { throw "Preview failed." }
$preview.data.files | Format-List file, action, content
# Review the output before running this application command.
pxtk @initArgs --write --expect $preview.data.previewToken
```

Replace `<existing-mod>` with the actual mod folder. `init` creates `.px-toolkit/pxtk.json` without replacing existing configuration. Set game, documentation and Tiger paths through [configuration](Configuration). Keep local paths out of version control.

From the configured mod, begin with:

```sh
pxtk status --json
pxtk search add_gold --limit 20 --json
pxtk inspect add_gold --kind effect --json
pxtk read events/mymod_events.txt --json
pxtk validate --json
```

The identifier examples use CK3. Use identifiers returned by the selected profile for other games. Status shows which sources loaded and which checks are unavailable. Validation can be incomplete when Tiger or its required game data is missing.

## Create a new mod

The destination must be absent or empty, and its parent must exist:

```powershell
New-Item -ItemType Directory -Force .local/mods | Out-Null
$newArgs = @("new", ".local/mods/research-mod", "--name", "Research Mod", "--game", "ck3", "--json")
$preview = pxtk @newArgs | ConvertFrom-Json
if ($LASTEXITCODE -ne 0) { throw "Preview failed." }
$preview.data | ConvertTo-Json -Depth 8
# Review files, folders, supported version and nextSteps first.
pxtk @newArgs --write --expect $preview.data.previewToken
```

The destination resolves from the process working directory. Creation writes profile-derived metadata, configuration and folders. It does not register the mod with a launcher or change a playset. Follow `nextSteps`. If the installed version is unknown, the declared version defaults to `*`; review it before distribution.

Continue with [Command Reference](Command-Reference) or [MCP and Agents](MCP-and-Agents).
