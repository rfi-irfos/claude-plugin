---
name: check-fix
description: Verify that a security fix actually closes the issue before it is merged. Use after updating a vulnerable dependency, patching a finding, or when the user asks "is this fixed", "did the upgrade work", "check my fix", or wants to close a finding on the RFI-IRFOS remediation board.
---

# Check a fix

1. Find what changed: `git diff` against the base branch, focusing on manifests, lockfiles and the files named in the finding.
2. Dependencies: run `check_dependencies` on the updated manifest or lockfile. The fix holds only if the package no longer appears with the same advisory. Report any new advisories the upgrade introduced.
3. Code fixes: read the patched code path and check that the root cause is removed (input validated, query parameterised, secret removed from history and rotated), not just the symptom.
4. Domain or header fixes: run `check_domain` on the public domain and compare with the earlier result.
5. If the user is signed in and the finding is on their board, show the result and ask before calling `approve_fix` or `move_board_card`. These are write actions; each lands in the audit log. Never call them without an explicit yes.
6. End with a one-line verdict: closed, partly closed (what remains), or not closed.
