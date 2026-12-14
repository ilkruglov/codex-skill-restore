# Codex Skill Restore

[Русский](README.ru.md) · [MIT license](LICENSE)

Keep active skills available when Codex CLI compacts a long conversation. The plugin puts the full text of each eligible `SKILL.md` back into the main chat and asks the agent to check what changed before continuing.

For example, you select a writing skill, then spend several turns revising a draft. After `/compact`, Codex receives the writing rules again. If the rules changed on disk, the plugin warns the agent and skips them until you or the agent activate the skill again.

## Install

Tested with Codex CLI 0.177.4 on Linux under WSL. You need Git, Codex CLI and Python 3.11+ on `PATH`. The plugin uses the Python standard library, including Unix file locking. Use WSL on Windows.

Reading earlier `.jsonl.zst` logs requires the system library `libzstd.so.1` on Python 3.11–3.13 or `compression.zstd` on Python 3.14+.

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

The agent receives instructions to mark skills it chooses with `use` and to mark finished skills with `done`. You do not need to type these commands or write a compaction prompt. Reading a file alone does not register a skill. If the agent misses a marker, a skill may be missing or stay active too long. Quote skill names containing spaces. Separate marker calls are the most reliable. For a chain joined by `&&`, the hook checks receipts in order and warns when only a prefix can be verified.

If the hook finds a command mentioning `restore.py` and a receipt in its output but cannot parse the command, it warns the agent and leaves the marker unapplied. For example, the agent should run `python3` separately instead of using `cd … && python3 …`.

An early tool response alone causes no warning once the command is unambiguously confirmed. If the first call returned only text and identical commands share a turn or lack turn IDs, the hook may be unable to distinguish a repeat from a late confirmation. In that case it keeps the previous skill state and issues a warning. If the hook warns about unverified records, the agent should check which skills are active and repeat the marker if needed.

## What gets restored

| Source | Requirements |
| --- | --- |
| Personal skills | Enabled in the Codex catalog under `$CODEX_HOME/skills` or `~/.agents/skills`. |
| Plugin skills | Enabled local files in the Codex plugin cache, matched against the catalog. |
| Project `.agents/skills` | Trusted Git project and an enabled repository skill in the catalog. |
| Project `.claude/skills/NAME/SKILL.md` | Trusted Git project, explicit agent `use` and a simple front matter `name` matching the directory. |

Set `trust_level = "trusted"` for the nearest Git root in `$CODEX_HOME/config.toml`. A linked Git worktree can use trust granted to the main repository. The hook verifies the link in both directions and reads skills from the current worktree. An explicit `untrusted` entry at the working directory, any ancestor within the project or the main repository takes precedence. Trusting the home directory alone is insufficient. The default Codex home is `~/.codex`.

On Linux the hook forwards `-c skills.config=…` to the catalog when Codex launch arguments are visible through `/proc`. The last matching rule by name or absolute path takes precedence. Other clients may hide session settings. Use the Codex configuration for persistent exclusions. When a nonempty catalog reports errors for individual `SKILL.md` files, the hook warns the agent, skips those files and restores verified catalog entries. It defers `.claude/skills` until a later compaction with a complete catalog so it can rule out name conflicts. After a general catalog failure, recovery can retry on resume.

The agent uses `use` to record the hashes of direct local Markdown and text references, including for skills selected with `$`. Write paths such as `references/style.md` in backticks or as inline Markdown links. The plugin follows one level of links within the skill's own `references/` directory. Without that snapshot, a selected skill can still return with a warning about unverified references.

Use simple file names with letters, digits, spaces, underscores, dots or hyphens and a lowercase `.md` or `.txt` extension. Inline links also accept `%20` for spaces. Paths containing characters such as `+` or parentheses can be skipped without warning.

- The hook has a [128 KiB UTF-8 budget](plugins/codex-skill-restore/scripts/restore.py#L26) including warnings. Newer activations have priority. Each skill and its recorded references fit together or are skipped together.
- Changed, missing or ambiguous sources trigger a warning. Review the files before reactivating the skill. System skills and symlinked paths are excluded.
- Recovery depends on the local Codex session format. This plugin targets the main chat. A missing transcript prevents recovery. Ordinary file reads can still be truncated.

## Tool activity after compaction

The same hook adds a short index of recent activity in this chat. It works even when no skill is active. Each entry identifies a tool, a Codex call or event ID, the last observed state and a line in the local JSONL session log. An earlier log filename appears when a revert retained a prefix of that file.

For example, `mcp.queue.submit exec-42 completed L81` means the tool call completed. The job it submitted may still be running. The agent can read line 81 for the original response, find the service's job ID and check its current status before considering a retry. The hook never runs tools on your behalf or authorizes a second submission.

- `returned` means a response was recorded, even if it contains an error. `unresolved` means no final result was observed. A `session_hint` identifies a possible background process and a `cell_hint` identifies a possible pending Code Mode execution. Verify these hints against current state before use.
- The index uses recorded tool metadata. It does not copy commands, arguments or result bodies into developer instructions. Tool names and Codex IDs are visible to the model. An outer `exec` and the underlying command or MCP call can appear separately.
- The index gets up to 12 entries and 4 KiB of the remaining hook budget after skills. It prioritizes pending work and explicit statuses over generic receipts. Older entries may concern another task. Large or missing outputs, unrecognized log formats and a full skill budget can limit recovery.
- Review the original authorization before repeating actions with side effects. The reminder cannot block a duplicate request.

## How it works

On compaction, [the hook](plugins/codex-skill-restore/scripts/restore.py) reads the current session's JSONL history and queries `skills/list` through `codex app-server` when skills are active. On resume it checks for a pending recovery. It accounts for recorded rollbacks. It makes no extra model call and keeps no separate transcript. A small file of hashes in `PLUGIN_DATA` helps prevent duplicate delivery when resume and compaction overlap.

A revert can retain a prefix of an earlier log from the same chat, including a compressed file. Unavailable history triggers a warning. Within a fork, the hook uses activations recorded in that child chat, including those retained after a revert. Activations from the parent chat do not carry over. Activate any needed skills again. Check the originals if the hook reports an incomplete record. The hook skips inline image data in large Code Mode responses when processing large logs. Recovery time depends on history size and disk speed.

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
