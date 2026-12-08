---
name: security-gate
description: Block secrets and risky code before they are committed or merged, like a gitleaks gate plus a code and Supabase check. Use when the user says "gate", "check before commit", "scan for secrets", "is this safe to push", "pre-commit hook", or wants to review Supabase migrations, row level security or edge functions.
---

# Security gate

1. Secrets first, locally. Run `npx -y rfi-irfos@0.3 gate --staged` (before a commit) or `npx -y rfi-irfos@0.3 gate` (all tracked files). Nothing leaves the machine. Exit 1 means blocked, exit 2 means it could not check; neither counts as passed.
2. If it blocks: name file and line, never repeat the secret value, tell the user to remove it and rotate it at the provider. Do not send that file to `scan_code`. Add `rfi:allow` or a `.rfiignore` entry only when the user confirms it is a false positive.
3. Code and database: send the changed files without secrets to `scan_code` (50 files, 200 KB per call). For Supabase, send all files under `supabase/migrations` in the same call, so row level security enabled in a later migration is seen.
4. Report by severity with file, line and fix. `scan_code` uses rules, not a full review: say that no finding does not prove the code is safe.
5. Offer `npx -y rfi-irfos@0.3 gate install` once to run the secret filter on every commit. Ask before running it.
