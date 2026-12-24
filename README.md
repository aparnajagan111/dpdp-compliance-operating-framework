# dpdp-compliance-operating-framework
Sanitized DPDP compliance template — 107-item requirements matrix, department views, evidence register

# DPDP Compliance Operating Framework — Public Portfolio Edition

A practical, evidence-first toolkit for implementing India's Digital Personal Data Protection Act, 2023 (DPDP Act) and Digital Personal Data Protection Rules, 2025.

Built by a litigation practitioner who uses AI daily — translating statutory duties into workflows, registers, and verifiable proof.

> **Core principle:** A right nobody can exercise isn't a right — it's a paragraph. A policy nobody can evidence isn't compliance — it's a document.

---

## What's inside

### 1. Compliance Operating Framework (Excel)
`DPDP-Compliance-Operating-Framework-Public.xlsx`
- **107-item requirements matrix** mapped to DPDP duties, children's data, SDF, AI, security, vendors, and Data Principal rights.
- **Departmental views:** Privacy, Legal, Technical, HR, Product, Marketing, Vendor Management, Customer Support, Finance, Executive.
- **Evidence register** with lifecycle tracking (Not started → Being collected → Filed → Reviewed → Expired/renewal).
- **Status standards:** Not started · In progress · Done — evidence filed · Overdue · Not applicable · Blocked — escalated.

### 2. Incident Response & Breach Notification Workbook (Excel)
`Incidence-Response-Procedure.xlsx`
- Incident Register with auto-ID (`DPDP-2027-001`) and severity tracking.
- 10-step Response Action lifecycle with internal SLAs (T+1 hr to T+35 days).
- DPBI & Data Principal Notification Tracker (including 72-hour detailed report and failed-delivery follow-up).
- Evidence Repository with append-only log, SHA-256 hashing, and chain-of-custody.
- Compliance Calendar with a **misrepresentation guardrail** distinguishing currently active obligations from future commencement (Sec 8(6) & Rule 7 on **13 May 2027**).

### 3. Privacy Policy Drafting SOP (PDF)
`Data_Samrakshak_SOP_Organisational_Privacy_Policy.pdf`
- Controlled procedure for discovering actual data practices and translating verified facts into accurate policy disclosures.
- 14-section drafting framework with clause-to-evidence validation.
- Explicit distinction between a **Privacy Policy** and a **statutory Section 5 notice**.

### 4. AI / GenAI Overlay
AI processing under DPDP is still personal data processing — same duties, sharper failure modes (hallucination, prompt injection, vendor training, model memory).
- AI systems inventory and decision-impact mapping.
- Human oversight / approval gate before external sends.
- GenAI vendor terms: no training on client data without approval.
- Obfuscation/tokenisation for AI datasets.

### 5. Related Repository
- [dpdp-incident-response-skill](https://github.com/aparnajagan111/dpdp-incident-response-skill) — reusable Claude skill for 4-factor breach triage and notification drafting, plus the Data Samrakshak Breach Response Process PDF.

---

## Important guardrails

- **Not legal advice or a certification.** Legal references, commencement dates, and applicability must be independently checked against the current Act, Rules, notifications, sectoral laws, and the organisation's facts before operational use.
- **No personal data, client records, credentials, or organisation-specific system details.** These are sanitized templates for professional demonstration.
- **Commencement status:** Section 8(6) and Rule 7 detailed breach-intimation requirements are scheduled to commence on **13 May 2027**. Do not represent future obligations as currently enforceable. Existing obligations (CERT-In, sector regulators, contracts) must be assessed separately.
- **Role labels** are generic placeholders. Replace them with organisation-approved roles only in a controlled working copy.

---

## How to use

1. Review the 107-item matrix and identify accountable owners.
2. Record supporting evidence references and status for each requirement.
3. Use the Incident Response workbook for live incident tracking, notification clocks, and evidence hashing.
4. Follow the Privacy Policy SOP to ensure published disclosures match actual data flows.
5. Apply the AI/GenAI overlay wherever automated tools or LLMs touch personal data.

---

*Built in public, one small commit at a time.*
