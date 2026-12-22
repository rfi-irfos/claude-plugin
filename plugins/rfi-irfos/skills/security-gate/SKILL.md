---
name: security-gate
description: Check changed code for secrets and risky patterns before it is committed or merged, with a code and Supabase check. Use when the user says "gate", "check before commit", "scan for secrets", "is this safe to push", "pre-commit check", or wants to review Supabase migrations, row level security or edge functions.
---

# Security gate

1. Pick the files: the staged files (`git diff --cached --name-only`) or, if nothing is staged, the changed files (`git diff --name-only`). Skip binaries, lock files and anything over 200 KB.
2. Secrets first, locally. Search those files yourself for private keys, tokens, passwords, connection strings and `.env` content. If you find a real secret: name file and line, never repeat the value, tell the user to remove it and rotate it at the provider, and do not send that file to `scan_code`. Treat a match as a false positive only when the user confirms it.
3. Code and database: send the remaining files to `scan_code` (50 files, 200 KB per call). For Supabase, send all files under `supabase/migrations` in the same call, so row level security enabled in a later migration is seen. `scan_code` also reports hard-coded secrets and masks them in its answer, but do not rely on that as the first line.
4. Report by severity with file, line and fix. `scan_code` uses rules, not a full review, and your own secret search is a quick read, not a dedicated scanner: say that no finding does not prove the code is safe.
5. If the user wants this check on every commit, tell them they can set up a commit hook themselves. Do not install one for them and do not run packages for this.
