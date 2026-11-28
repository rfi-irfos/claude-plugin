---
name: explain-finding
description: Explain a security finding, CVE or vulnerable dependency in plain words, with its real-world risk, whether it is actively exploited, and the concrete fix. Use when the user pastes a CVE id, a scanner result, an advisory, or asks "is this bad", "what does this vulnerability mean", "how do I fix this finding".
---

# Explain a finding

1. Identify what the user has: a CVE id, a package with version, a scanner line, or a finding from their RFI-IRFOS workspace.
2. Gather facts with the rfi-irfos MCP tools before answering:
   - CVE id → `explain_cve`.
   - Package and version → `check_dependencies` with a minimal manifest containing only that package.
   - Finding in the user's workspace → `get_finding` (needs sign-in; the server starts OAuth on first use).
3. Answer in this order, short:
   - **What it is**: one sentence, no jargon.
   - **Does it affect this project**: check the version and whether the vulnerable code path is plausibly used here. Look at the code if you can.
   - **How urgent**: CISA KEV listing (actively exploited) and EPSS score from the tool output. KEV listed means fix now.
   - **Fix**: the fixed version or the code change. Offer to apply it.
4. Never invent a CVSS score, EPSS value or fixed version. If a tool returns nothing, say so.
