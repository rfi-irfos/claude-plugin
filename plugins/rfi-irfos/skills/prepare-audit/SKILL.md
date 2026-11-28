---
name: prepare-audit
description: Prepare for a security or compliance audit (ISO 27001, NIS2, DORA, SOC 2 and others) by mapping existing measures and fixes to framework controls and listing the gaps. Use when the user mentions an upcoming audit, certification, NIS2 obligations, a customer security questionnaire, or asks "which controls does this cover".
---

# Prepare an audit

1. Ask which framework(s) matter, unless the user already said. Default to the one their customer or regulator named.
2. Collect the measures that exist: from the conversation, the repository (CI security checks, dependency updates, MFA, logging, backups) and, if signed in, `get_compliance_overview` and `list_linked_compliance_evidence`.
3. Map each measure with `map_to_frameworks`. Group the result by framework and control.
4. Present three lists:
   - **Covered, with evidence**: control, measure, where the evidence lives.
   - **Covered, evidence missing**: what to collect and from where.
   - **Gaps**: controls with no measure yet, most important first.
5. Keep claims exact: a mapped control is a starting point for the auditor, not a certification. Do not state that an organisation is compliant.
6. If signed in, offer `confirm_control` only for controls the user confirms in this conversation; it is a write action and is audit-logged.
