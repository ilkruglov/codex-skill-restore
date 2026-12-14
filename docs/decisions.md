# Design decisions

## Recovery after compaction

- Use the local session log to reconstruct activations. A file read alone cannot distinguish using a skill from inspecting one.
- Check the source and its SHA-256 digest again before restoring it. A changed skill requires a fresh activation so the user can review the new instructions.
- Keep each skill and its recorded references together. Under the shared 128 KiB limit, skipping a complete bundle with a warning is preferable to silently cutting off its last instructions.
- Keep CLI settings and project-specific workflows outside the plugin. The hook provides recovery context without changing the model or making a second model request.
