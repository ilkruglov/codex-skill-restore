# Codex Skill Restore

[Русский](README.ru.md) · [MIT license](LICENSE)

Keep active skills available when Codex CLI compacts a long conversation. The plugin puts the full text of each eligible `SKILL.md` back into the main chat and asks the agent to check what changed before continuing.

For example, you select a writing skill, then spend several turns revising a draft. After `/compact`, Codex receives the writing rules again. If the rules changed on disk, the plugin warns the agent and skips them until you or the agent activate the skill again.

## Install

Tested with Codex CLI 0.177.4 on Linux under WSL. You need Git, Codex CLI and Python 3.11+ on `PATH`. The plugin uses the Python standard library, including Unix file locking. Use WSL on Windows.

```bash
codex plugin marketplace add ilkruglov/codex-skill-restore
codex plugin add codex-skill-restore@codex-skill-restore
```

To install from a checkout instead, run `codex plugin marketplace add "$PWD"` from the repository root in place of the first command. Keep the checkout for future updates.

Open Codex, run `/hooks`, inspect the `codex-skill-restore` **SessionStart** command and approve it. Start a new chat or resume one. Check trust again after updates.

When an update changes the installation path, the hook can no longer recognize old `use` and `done` commands. In a resumed chat, ask the agent to mark the current skills and completed skills again.

**Trust only skills you have reviewed.** Codex receives restored files as additional developer context. Their contents become part of the conversation sent to the model and can remain in its local session log.

## Try it

1. Select an installed skill with `$` in Codex. Ask the agent to keep it active for a multi-step task.
2. Run `/compact` before finishing the task.
3. Ask which skill is active and what instructions were restored. For an exact check, inspect the local session log for the hook message containing `Active skill` and the full skill body.

The agent receives instructions to mark skills it chooses with `use` and to mark finished skills with `done`. You do not need to type these commands or write a compaction prompt. Reading a file alone does not register a skill. If the agent misses a marker, a skill may be missing or stay active too long.

## What gets restored

| Source | Requirements |
| --- | --- |
| Personal skills | Enabled in the Codex catalog under `$CODEX_HOME/skills` or `~/.agents/skills`. |
| Plugin skills | Enabled local files in the Codex plugin cache, matched against the catalog. |
| Project `.agents/skills` | Trusted Git project and an enabled repository skill in the catalog. |
| Project `.claude/skills/NAME/SKILL.md` | Trusted Git project, explicit agent `use` and a simple front matter `name` matching the directory. |

The nearest Git root needs an explicit `trust_level = "trusted"` entry in `$CODEX_HOME/config.toml`. An explicit `untrusted` entry between the working directory and that root blocks project recovery. Trusting the home directory alone is insufficient. The default Codex home is `~/.codex`.

The agent uses `use` to record the hashes of direct local Markdown and text references, including for skills selected with `$`. Write paths such as `references/style.md` in backticks or as inline Markdown links. The plugin follows one level of links within the skill's own `references/` directory. Without that snapshot, a selected skill can still return with a warning about unverified references.

Use simple file names with letters, digits, spaces, underscores, dots or hyphens and a lowercase `.md` or `.txt` extension. Inline links also accept `%20` for spaces. Paths containing characters such as `+` or parentheses can be skipped without warning.

- The hook has a [128 KiB UTF-8 budget](plugins/codex-skill-restore/scripts/restore.py#L24) including warnings. Newer activations have priority. Each skill and its recorded references fit together or are skipped together.
- Changed, missing or ambiguous sources trigger a warning. Review the files before reactivating the skill. System skills and symlinked paths are excluded.
- Recovery depends on the local Codex session format. This plugin targets the main chat. A missing transcript prevents recovery. Ordinary file reads can still be truncated.

## How it works

On compaction, [the hook](plugins/codex-skill-restore/scripts/restore.py) reads the current session's JSONL history and queries `skills/list` through `codex app-server` when skills are active. On resume it checks for a pending recovery. It accounts for recorded rollbacks. It makes no extra model call and keeps no separate transcript. A small file of hashes in `PLUGIN_DATA` helps prevent duplicate delivery when resume and compaction overlap.

The hook asks the agent to reconcile exact commands, source materials, completed and unverified work, pending approvals and user corrections. It does not edit the built-in summary or change the context window. Following the instructions still depends on the model.

## Troubleshooting and removal

If a skill is missing, check `/hooks`, the original activation, the project's trust settings and the hook warnings in the session log. After changing a skill, activate it again. To test automatic compaction, see the [optional CLI settings](docs/README.md).

Disable the hook in `/hooks` to pause recovery. To uninstall the plugin and remove its marketplace, run

```bash
codex plugin remove codex-skill-restore@codex-skill-restore
codex plugin marketplace remove codex-skill-restore
```

## Development

```bash
python3 -B -m unittest discover -s tests -v
ruff format --check plugins tests
ruff check plugins tests
```

Ruff is a development tool. The tests run offline with synthetic session histories. See the [development notes](AGENTS.md).
