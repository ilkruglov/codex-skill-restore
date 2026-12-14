# Design decisions

## Recovery after compaction

- Use the local session log to reconstruct activations. A file read alone cannot distinguish using a skill from inspecting one.
- Check the source and its SHA-256 digest again before restoring it. A changed skill requires a fresh activation so the user can review the new instructions.
- Keep each skill and its recorded references together. Under the shared 128 KiB limit, skipping a complete bundle with a warning is preferable to silently cutting off its last instructions.
- Keep CLI settings and project-specific workflows outside the plugin. The hook provides recovery context without changing the model or making a second model request.

- A nonempty Codex catalog with errors confined to individual `SKILL.md` paths can still verify its other entries. Defer the `.claude/skills` fallback until a complete catalog rules out name collisions. Keep global catalog failures retryable and omit raw diagnostics from model instructions.
- Only apply a marker after matching the command and its receipt. Warn when an unsupported invocation prints a receipt. Reconcile early tool output with the command completion, retaining warnings for ambiguous repeats and unrelated errors.
- Read retained history from the same chat, streaming Zstandard archives directly. A fork starts its own activation history.
- Include at most 12 recent tool records within 4 KiB of the shared budget. Use Codex metadata and log locations so the agent can verify the original result before repeating work. Keep tool arguments and output out of the hook message.
