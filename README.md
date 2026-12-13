# codex-delegate

[![Release](https://img.shields.io/github/v/release/starpia-forge/codex-delegate?filter=v*&sort=semver)](https://github.com/starpia-forge/codex-delegate/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

**English** | [한국어](docs/README_ko-kr.md)

## Overview

codex-delegate keeps [Matt Pocock's skills](https://github.com/mattpocock/skills) workflow and puts each agent on the work it does best. Claude leads: it talks to you, writes specs and tickets, and verifies every result. Codex workers research, review and implement.

It vendors the upstream skills as-is and patches only the five workflow entry points and `code-review` so they delegate to Codex.

> An **unofficial** extension of mattpocock/skills, not affiliated with or endorsed by the original author.

## Installation

Requires Node.js 18.18+, git and the Codex CLI 0.177.1+ (`npm i -g @openai/codex`, then `codex login`). The critic and computer-user roles run `gpt-6.3-astra`, which OpenAI is rolling out by account; if `doctor` reports it missing, update the Codex CLI and run Codex once (for example `codex exec --skip-git-repo-check "Reply OK"`) so it refreshes its model list, then run `doctor` again. If the model is still missing, your account has not received it yet: set another model for those roles in `~/.codex-delegate/roles.json`.

```sh
# Install (latest, or pinned to a tag)
npx github:starpia-forge/codex-delegate install
npx github:starpia-forge/codex-delegate#vX.Y.Z install

# Delegate only research and review; Claude implements with tdd
npx github:starpia-forge/codex-delegate install --mode minimum

# Install into the current project instead of your user folders
npx github:starpia-forge/codex-delegate install --scope project

# Update: run install again

# Check the setup, list installed skills
npx github:starpia-forge/codex-delegate doctor
npx github:starpia-forge/codex-delegate list

# Uninstall
npx github:starpia-forge/codex-delegate uninstall
```

Restart Claude Code and Codex afterwards. Only skills this tool installed are ever touched; a name clash with an existing skill stops the install unless you pass `--force`. On Windows, use `npx.cmd` if PowerShell blocks `npx`.

`--mode standard|minimum` selects the delegation mode on `install` when Claude Code is in the agent selection. A fresh install defaults to `standard`, the full skill set. Plain `install` keeps the scope's recorded mode; older installs without a recorded mode count as `standard`. Minimum omits `codex-implement` and `codex-computer-use`. `list` shows the mode, and `doctor` shows each installed scope's mode and checks the roles it uses.

## Pet

<p align="center"><img src="docs/images/pets.png" alt="The five default pets: momo, mikan, sion, shamiko and lico"></p>

A cute desktop pet for each Claude session and each Codex worker. They sit just above the taskbar and show what their agent is doing (`running`, `waiting`, `review`, `failed`), and workers greet their leader when they start and report back. Clicks pass straight through them.

```sh
npx github:starpia-forge/codex-delegate install --with-pet      # turn on
npx github:starpia-forge/codex-delegate install --without-pet   # turn off, keep the skills
```

Windows only, with the WebView2 Runtime. Restart Claude Code after turning it on or off. Size and custom pets are set in `~/.codex-delegate/pet.json`; see [pet/README.md](pet/README.md).

The pet comes from the installed version's Release and is verified against its
`.sha256` file. Just after a new version is published, installs with the pet
enabled (including plain `install`) may briefly stop with a clear missing-Release
message. Retry later or install from a tagged Release.

> I Love まちカドまぞく

## Workflow

`/grill-with-docs` → `/to-spec` → `/to-tickets` → `/implement` (or `/implement-spec`). Same commands and discipline as upstream; delegation happens inside each step.

Minimum mode does not use the `implementer` or `computer-user` roles. The leader (and each `/implement-spec` implementer subagent) builds tickets itself with `tdd`, and Claude uses its own tools for computer use. Research and review delegation stay the same as standard.

| Role | Model | Strengths | Weaknesses | Why it gets this job |
|---|---|---|---|---|
| Leader | Claude Opus 5.5 | Reads user intent, analyses code, designs | Web search | Only the leader talks to you, so intent is never lost. It writes specs and tickets, briefs workers and verifies their output |
| Researcher | GPT 6 Luna | Cheap; Codex's strong web search | Lower intelligence | Covers the leader's weak spot with cited answers to outside questions |
| Critic | GPT 6.3 Astra | Sharp critic and code reviewer | High cost | Attacks specs and tickets before they are published, and reviews code alongside Claude |
| Implementer | GPT 6.1 Sol | Implementation quality for the cost | Misreads intent; calls work done too early | Builds one ticket at a time, test-first, from a self-contained brief. Runs **without a sandbox or approvals**; the leader reruns tests and checks every criterion |
| Computer use | GPT 6.3 Astra | Strong at driving desktop apps | High cost | Operates native apps for the leader. Runs **without a sandbox or approvals**; the Codex desktop app must be running |

The implementer runs without a sandbox or approvals by default on every platform. The worker can write outside its working directory, reach the network and use your credentials. The brief sets limits and the leader checks that `HEAD` and the branch did not change, but these checks do not enforce the sandbox's boundaries. An override that sets `sandbox` also turns off the bypass, unless it also sets `dangerouslyBypassApprovalsAndSandbox`. To turn off the bypass and restore `workspace-write`, add this override to `~/.codex-delegate/roles.json`:

```json
{
  "implementer": {
    "dangerouslyBypassApprovalsAndSandbox": false
  }
}
```

Only the computer use role (`computer-user`) has computer use (`"computerUse": true`). Every other role starts Codex with computer use off for that run only: both Computer Use plugins are disabled, and when Codex reports the desktop app's `node_repl` MCP server as defined, it is disabled too. That also removes the browser and Chrome plugins' `node_repl` route for those roles; the plugins stay listed. Your `config.toml` is not edited. The runner's start-up line shows `computer-use=on` or `computer-use=off`. To turn computer use on for another role, set `exclusive` as well, so that two workers never drive one desktop. The runner refuses `computerUse` without `exclusive`, and refuses any value other than `true` or `false`:

```json
{
  "researcher": {
    "computerUse": true,
    "exclusive": true
  }
}
```

A worker's "done" is a claim, not a fact: the leader verifies diffs and tests before committing. `code-review` runs every axis twice, by Claude and by Codex, so one model catches what the other misses. Override models per role in `~/.codex-delegate/roles.json`.

Workers run in any directory, not only inside a git repo: the runner passes `--skip-git-repo-check` to Codex, so another version control system or a plain folder works too. `/implement`, `/implement-spec` and `/code-review` still need a git repo, because the leader checks the worker's changes with git.

## License

[MIT](LICENSE). The bundled upstream skills (mattpocock/skills) are also MIT-licensed; see [`skills/THIRD_PARTY_LICENSE-mattpocock-skills`](skills/THIRD_PARTY_LICENSE-mattpocock-skills).
