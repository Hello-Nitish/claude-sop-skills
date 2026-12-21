---
name: legal
description: "Legal operations combo: contract review and redlines, NDA triage, vendor agreement checks, compliance checks, legal risk assessment, meeting and daily briefs, templated legal responses, e-signature routing. Use for any contract, NDA, compliance or legal inquiry task."
argument-hint: "[brief|compliance-check|legal-response|legal-risk-assessment|meeting-briefing|review-contract|signature-request|triage-nda|vendor-check] [details]"
---

# Legal — contract, compliance and legal-ops combo

Pick the one row that matches and read only that module. If the first word of the arguments names a module, use it. For a two-step task, finish the first module before opening the second.

| Module | Use when |
|---|---|
| [`brief`](modules/brief/SKILL.md) | Generate contextual briefings for legal work — daily summary, topic research, or incident response. Use when starting your day and need a scan of legal-relevant items across email, calendar, and contracts, when researching a specific legal question across internal sources, or when a developing situation (data breach, litigation threat, regulatory inquiry) needs rapid context. |
| [`compliance-check`](modules/compliance-check/SKILL.md) | Run a compliance check on a proposed action, product feature, or business initiative, surfacing applicable regulations, required approvals, and risk areas. Use when launching a feature that touches personal data, when marketing or product proposes something with regulatory implications, or when you need to know which approvals and jurisdictional requirements apply before proceeding. |
| [`legal-response`](modules/legal-response/SKILL.md) | Generate a response to a common legal inquiry using configured templates, with built-in escalation checks for situations that shouldn't use a templated reply. Use when responding to data subject requests, litigation hold notices, vendor legal questions, NDA requests from business teams, or subpoenas. |
| [`legal-risk-assessment`](modules/legal-risk-assessment/SKILL.md) | Assess and classify legal risks using a severity-by-likelihood framework with escalation criteria. Use when evaluating contract risk, assessing deal exposure, classifying issues by severity, or determining whether a matter needs senior counsel or outside legal review. |
| [`meeting-briefing`](modules/meeting-briefing/SKILL.md) | Prepare structured briefings for meetings with legal relevance and track resulting action items. Use when preparing for contract negotiations, board meetings, compliance reviews, or any meeting where legal context, background research, or action tracking is needed. |
| [`review-contract`](modules/review-contract/SKILL.md) | Review a contract against your organization's negotiation playbook — flag deviations, generate redlines, provide business impact analysis. Use when reviewing vendor or customer agreements, when you need clause-by-clause analysis against standard positions, or when preparing a negotiation strategy with prioritized redlines and fallback positions. |
| [`signature-request`](modules/signature-request/SKILL.md) | Prepare and route a document for e-signature — run a pre-signature checklist, configure signing order, and send for execution. Use when a contract is finalized and ready to sign, when verifying entity names, exhibits, and signature blocks before sending, or when setting up an envelope with sequential or parallel signers. |
| [`triage-nda`](modules/triage-nda/SKILL.md) | Rapidly triage an incoming NDA and classify it as GREEN (standard approval), YELLOW (counsel review), or RED (full legal review). Use when a new NDA arrives from sales or business development, when screening for embedded non-solicits, non-competes, or missing carveouts, or when deciding whether an NDA can be signed under standard delegation. |
| [`vendor-check`](modules/vendor-check/SKILL.md) | Check the status of existing agreements with a vendor across all connected systems — CLM, CRM, email, and document storage — with gap analysis and upcoming deadlines. Use when onboarding or renewing a vendor, when you need a consolidated view of what's signed and what's missing (MSA, DPA, SOW), or when checking for approaching expirations and surviving obligations. |

## Rules

- Output is not legal advice. A qualified lawyer reviews it before anyone relies on it.
- Never send, sign or route a document without the user's explicit approval.

Connectors: [CONNECTORS.md](CONNECTORS.md).
