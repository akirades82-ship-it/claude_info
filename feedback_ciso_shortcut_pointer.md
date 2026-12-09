---
name: feedback-ciso-shortcut-pointer
description: "'ciso' shortcut's memory lives in separate repo claude_info_ciso; on home PC clone to /root/.claude/ciso-memory (work folder C:\\IW-DEV\\999.CISO exists only on company PC)"
metadata:
  type: reference
---

`ciso` = CISO-role context. Its memory is in a separate private repo `https://github.com/akirades82-ship-it/claude_info_ciso` (index: its own MEMORY.md; shortcut rules in its `feedback_ciso_shortcut.md`). Not auto-loaded.

**Why:** On 2026-12-09 the user typed `ciso` on the home PC and this repo had no pointer, so it had to be found via `gh repo list`.

**How to apply:** On `ciso`: `git -C /root/.claude/ciso-memory pull` (or `gh repo clone akirades82-ship-it/claude_info_ciso /root/.claude/ciso-memory` if missing), read its MEMORY.md, then follow its shortcut file. Work folder `/mnt/c/IW-DEV/999.CISO` exists only on the company PC; on home PC work from memory only. Commit+push ciso memory edits inside that repo, not here. Related: [[reference_memory_git_backup]], [[feedback_jobs_shortcut]].
