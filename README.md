# pstack for OpenCode

A native OpenCode v2 plugin with pstack's engineering workflows, principles, review prompts, and verification helpers. MIT licensed, with original attribution to Lauren Tan.

## Install

Add this checkout's absolute path to the `plugins` array in your existing `~/.config/opencode/opencode.json` or project `opencode.json`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": ["/absolute/path/to/pstack-opencode"]
}
```

Merge this entry with your existing settings and plugins. Restart OpenCode or reload its configuration, then use the regular `opencode` command. No launcher, separate binary, symlinks, or replacement configuration directory is needed. The source repository is private at [mcansh/pstack-opencode](https://github.com/mcansh/pstack-opencode). The package has not been published to npm.

## Use

Run `/pstack:poteto-mode` with a concrete task. `/pstack:poteto-help` selects workflows; `/pstack:setup-pstack` configures model roles using existing OpenCode agents. Other commands include `/pstack:how`, `/pstack:why`, `/pstack:architect`, `/pstack:interrogate`, `/pstack:swarm`, and `/pstack:statechart`.

The plugin registers 58 skills and 34 commands through OpenCode's plugin API. Principles load on demand. Invocation metadata preserves explicit selection for skills that were manual in the source port. Registration uses the bundled files directly; commands do not need regeneration after skill changes. Skills use IDs such as `pstack-poteto-mode`, and commands use names such as `/pstack:poteto-mode`, avoiding collisions with your other skills and commands.

The two files in `agents/` are delegate prompts. OpenCode v2.0.24's plugin API cannot create agents. Workflows use an available general agent with those prompts unless you have configured a suitable named agent yourself. The plugin does not change your default agent, model, permissions, provider settings, or global files.

Read the [runtime contract](skills/opencode-runtime.md), [compatibility](docs/COMPATIBILITY.md), and [verification record](docs/VERIFICATION.md).

## Develop

Plugin execution and tests use OpenCode's Bun runtime and its built-in YAML parser. No additional runtime dependencies are needed.

```sh
bun test test/plugin.test.js
python3 scripts/check-plugin.py
python3 scripts/test-check-plugin.py
python3 scripts/check-native.py
python3 scripts/test-sync-upstream.py
```

The native check starts a disposable OpenCode server with a normal `plugins` configuration entry and verifies plugin activation, skill paths, invocation metadata, command registration, and preservation of unrelated settings. It makes no model calls.

Portable helper checks remain available:

```sh
cd skills/poteto-mode/scripts
bun install --frozen-lockfile
bun run test
bun run typecheck
```

Statechart's suite runs with `bun install --frozen-lockfile && bun run test` from `skills/statechart/scripts`. TLC integration needs Java 11 or later and `TLA2TOOLS` pointing to `tla2tools.jar`.

## Scheduled upstream sync

[Sync upstream pstack](.github/workflows/sync-upstream.yml) checks `cursor/plugins` every four hours in America/Detroit. You can also run it manually from Actions. The upstream archive fetch retries HTTP 429, 500, 502, 503, and 504. If those attempts fail, the working tree stays unchanged and the job summary says to rerun the workflow. The workflow skips adaptation when no mapped upstream files change and records that no-op in the job summary. Pullfrog adapts changes to the OpenCode contract. Its push permission is restricted, so it can edit the candidate and cannot push the default branch. A candidate that still has conflicts or fails the plugin check is rejected, and the run does not publish it. A rerun prepares a new candidate and does not load the upstream-sync-diagnostics artifact. To keep edits to a rejected candidate, download that artifact and extract it into `.pstack/` in a source checkout. Run `python3 scripts/sync-upstream.py restore-modes` before editing that stage. That puts the modes from `.pstack/upstream-sync/modes.json` back on the extracted files. Then fix the staged files and run `python3 scripts/check-plugin.py --root .pstack/upstream-sync/tree` and `python3 scripts/sync-upstream.py apply --reviewed`. Apply reads the modes on that tree, including a mode you change after restore. The workflow records `modes.json` after review and before the artifact upload. Leave `record-modes` to that workflow step. Running it on an extracted stage would save the zip's flattened modes. After validation, the workflow updates the open PR on `automation/sync-upstream` or opens a PR ready for review. Publishing signs and signs off the generated commits. Each update starts from the default branch, so publishing can replace manual edits on the automation branch.

The automation uses the same Pullfrog ChatGPT/Codex subscription integration as `pstack-codex`. The agent adapts OpenCode plugin content; the runtime plugin continues to run in OpenCode. Repository access for the Pullfrog GitHub App and a connected subscription are required. In the Pullfrog repository console, select **Custom (set in workflow)** for the model. The workflow defaults to `openai/gpt-sol`; set `UPSTREAM_SYNC_MODEL` to override it. No local authentication files or API keys are copied into this repository.

Enable **Allow GitHub Actions to create and approve pull requests** in repository Actions settings. The adaptation job has read-only source access and restricted agent pushes. A separate publishing job publishes the validated update.

[Check plugin](.github/workflows/check.yml) runs package, plugin registration, synchronization, and workflow policy checks on pushes to `main`, on pull requests, and from a `workflow_dispatch` that the sync job starts after it publishes. A pull request opened with the default `GITHUB_TOKEN` remains approval-required until someone with write access approves that run. The dispatched run is the one that executes the checks. Set `SYNC_GITHUB_TOKEN` to a GitHub App installation token with contents and pull request write access if that pull request event should start on its own. The publish step uses the secret when it is set, and otherwise uses `github.token`. It runs on GitHub-hosted `ubuntu-latest`. Whether a fork pull request starts that job depends on the repository's fork-workflow settings, not on the repository being private. [Sync upstream pstack](.github/workflows/sync-upstream.yml) is `schedule` and `workflow_dispatch` only, and its adaptation job runs only on the default branch. Adaptation stays on `ubuntu-latest` because the pinned Pullfrog action's restricted shell needs Linux `unshare` PID namespaces. The publish job also runs on `ubuntu-latest`. It downloads the validated patch artifact and publishes the update PR. Checksums use `shasum`.

## Upstream

Use the repository's [sync-upstream skill](.opencode/skills/sync-upstream/SKILL.md) to stage and review updates from `cursor/plugins`. Keep the runtime contract and plugin API adaptations when merging. [PORT.json](docs/PORT.json) records the Codex source revision; [UPSTREAM.json](docs/UPSTREAM.json) retains original pstack provenance. The [historical upstream guide](docs/upstream/README.md) describes Cursor.

See OpenCode's official [plugin installation](https://opencode.ai/v2/docs/build/plugins/) and [server plugin API](https://opencode.ai/v2/docs/build/plugins/server) documentation. This package targets OpenCode v2.0.24 and has no V1 implementation.
