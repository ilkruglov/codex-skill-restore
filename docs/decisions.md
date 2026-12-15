# Design decisions

## Skill activation and recovery

- Deliver the complete verified bundle through `PostToolUse` after a standalone `use`. Match the receipt to a successful Bash command in the current session and turn. Omit the body only when the same turn contains the exact Codex-selected skill. File reads can lose the middle even when the end is visible.
- Use the same catalog, trust checks and bundle limits for initial delivery and recovery. If the hook is unavailable, instruct the agent to read authorized files in consecutive ranges.
- Read the most recent settings for the turn from the log. Command workdirs can point outside the session project. Keep track of native selections across settings updates in the same turn, stopping at compactions and rollbacks. An explicit repeat of `use` can reload a skill.
- Warn about a confirmed nonstandalone `use`. Distinguish policy, changed files, budget and verification failures without including raw output.
- Use the local session log to reconstruct activations. A file read alone cannot distinguish using a skill from inspecting one.
- Check the source and its SHA-256 digest again before restoring it. A changed skill requires a fresh activation so the user can review the new instructions.
- Keep each skill and its recorded references together. Limit model-visible text, including formatting and warnings, to 128 KiB UTF-8. Exclude JSON transport overhead. Skip oversized bundles with a warning.
- Keep CLI settings and project-specific workflows outside the plugin. The hook provides recovery context without changing the model or making a second model request.
- A nonempty Codex catalog with errors confined to individual `SKILL.md` paths can still verify its other entries. Defer the `.claude/skills` fallback until a complete catalog rules out name collisions. Keep global catalog failures retryable and omit raw diagnostics from model instructions.
- Only apply a marker after matching the command and its receipt. Warn when an unsupported invocation prints a receipt. Reconcile early tool output with the command completion, retaining warnings for ambiguous repeats and unrelated errors.
- Read retained history from the same chat, streaming Zstandard archives directly. A fork starts its own activation history.
- Include at most 12 recent tool records within 4 KiB of the shared budget. Use Codex metadata and log locations so the agent can verify the original result before repeating work. Keep tool arguments and output out of the hook message.
