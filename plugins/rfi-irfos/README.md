# RFI-IRFOS Managed SOC for Claude Code

Connects Claude Code to the RFI-IRFOS connector at `https://mcp.rfi-irfos.com/api/mcp` and adds four skills.

## Without an account
- `scan_code`: secrets in all files, JavaScript/TypeScript, Python and SQL (PostgreSQL/Supabase: row level security, open policies, SECURITY DEFINER, dynamic EXECUTE, grants to anon). Up to 50 files, 200 KB per call, checked in memory and never stored.
- `check_dependencies`: package.json, package-lock.json, requirements.txt or go.mod against OSV, with CISA KEV, EPSS and the fixed version (only package names and versions are sent).
- `check_domain`: passive check of TLS, security headers, SPF, DMARC and DNSSEC.
- `get_threat_picture`, `explain_cve`: current public threat picture and CVE explanations with fixes.
- `map_to_frameworks`: map a measure or finding to controls in 13 frameworks, including ISO 27001, NIS2, DORA and SOC 2.

## Signed in
Your own workspace: findings with evidence and fix proposal, remediation board, compliance status and evidence, integrations and scans. Sign-in starts automatically (OAuth) the first time you use a workspace tool. Write actions need a separate permission on the consent screen and are audit-logged.

## Skills
- `security-gate`: checks changed files for secrets and risky code before a commit, including Supabase migrations. Claude looks for secrets locally first and sends the remaining files to `scan_code`. It installs nothing on your machine.
- `explain-finding`: a CVE, scanner line or finding in plain words, with urgency and fix.
- `check-fix`: verify a fix closes the issue before merging.
- `prepare-audit`: map measures to framework controls and list the gaps.

## Install
```
/plugin marketplace add rfi-irfos/claude-plugin
/plugin install rfi-irfos@rfi-irfos
```

Docs: https://docs.rfi-irfos.com/en/mcp.html · Privacy: https://rfi-irfos.com/datenschutz/ · Support: contact@rfi-irfos.com
