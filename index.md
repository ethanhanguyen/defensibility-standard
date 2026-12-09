---
title: The Defensibility Standard for AI-Assisted Lab Workflows
---

# The Defensibility Standard for AI-Assisted Lab Workflows

Version 1.0 · License: CC BY 4.0 (this document) · Maintained by Speed AI
Canonical URL: <https://standard.speedaitech.com/> · Cite by version number + URL.

> **What this is.** Four operating standards for teams using AI agents and LLM-assisted
> workflows in laboratory and operations contexts where records may one day face an FDA
> auditor. It translates established regulatory requirements into engineering practice.
> **What this is not.** A certification, a legal opinion, or a claim of compliance.
> Compliance is the regulated company's determination, made with its quality unit.

## Scope and non-scope

**In scope:** records and workflows — how data moves, how documents are produced, how
agent actions are recorded and approved.

**Out of scope — always:** wet-lab science, assay design, dosing, and any clinical
decision. This standard governs the *record*, never the *molecule* or the *patient*.

## Who it is for

AI-native drug discovery and platform biotechs (pre-IND through early GxP exposure),
their heads of research/lab operations, and the QA consultants who advise them.

---

## Standard 1 — You can always see why

Every consequential action leaves a complete, readable, tamper-evident record: what
happened, on what input, with which model version, on whose instruction.

**Regulatory anchor**
- 21 CFR Part 11 §11.10(e) — secure, computer-generated, time-stamped audit trail
  (<https://www.ecfr.gov/current/title-21/part-11>)
- ALCOA+ data integrity (FDA Q&A: <https://www.fda.gov/media/119267/download>;
  MHRA 'GXP' Data Integrity Guidance)
- PIC/S PI 041-1 — the inspector's data-integrity playbook

**Meets the standard when**
- [ ] Every create/modify/delete on a regulated record is logged with actor, timestamp, and reason
- [ ] Agent actions carry both the agent's identity and the human who authorized the run
- [ ] Timestamps are trustworthy: NTS-authenticated time sync + RFC 3161 timestamping on chain checkpoints
- [ ] Records are tamper-evident (hash chain) and tamper-*retarded* (WORM copy, e.g., S3 Object Lock COMPLIANCE mode)
- [ ] An integrity verifier runs independently and its receipt is itself recorded

## Standard 2 — Nothing consequential without a named human

Drafts wait. Sends, spends, commits, and deletions require sign-off by a named human,
with the meaning of the signature recorded and linked to the record.

**Regulatory anchor**
- FDA CSA final guidance, reissued 2026-02-03 — "Computer Software Assurance for
  Production and Quality Management System Software" (originally 90 FR 45945,
  2025-09-24) (<https://www.fda.gov/media/188844/download>)
- 21 CFR 211.22(c) — quality-unit review. Enforcement precedent: Warning Letter
  WL 320-26-58 (Purolea Cosmetics Lab, Apr 2 2026): unreviewed AI-generated documents
  cited under 211.22(c); separate finding quoted "the AI agent… never told you it was required."
- Part 11 §11.50 (signature manifestations: name, date/time, meaning), §11.70
  (signature/record linking), §11.200 (re-authentication)

**Meets the standard when**
- [ ] A documented risk tier decides which actions gate on human approval
- [ ] Approval records the signer's identity, meaning of signature, and time — linked to the exact record version
- [ ] Segregation of duties is enforced by policy engine, not by policy prose (drafter ≠ approver)
- [ ] Re-authentication is required at signing outside a single, continuous period of controlled system access (§11.200(a)(1)(ii))
- [ ] Denied and expired approvals are recorded, not silently dropped

## Standard 3 — It stays right — or you hear it first

Continuous, scheduled verification against written standards. Drift surfaces with
evidence, to you, before it surfaces to anyone else.

**Regulatory anchor**
- GAMP 5 2nd ed., Appendix D11 (AI/ML: fixed vs adaptive models, monitoring)
- FDA draft guidance, AI in regulatory decision-making (Jan 2025) — 7-step model
  credibility framework (<https://www.fda.gov/media/184830/download>)
- FDA AI-Enabled Device Software Functions draft (Jan 2025) — lifecycle monitoring

**Meets the standard when**
- [ ] Data-quality expectations run on-write and on-schedule; failures block shipment ("not shippable" is a recorded state)
- [ ] Model drift is monitored; breaches pause the workflows tagged to the affected model version
- [ ] A change-control record and re-validation evidence are produced — and are themselves recorded events
- [ ] Fixed models are re-pinned and re-verified on update; evidence points to the model hash it was produced under

## Standard 4 — It only touches what it should

Agents get least privilege, inside a fence, under policy you can read. Attempts to
trick them are logged and reviewed.

**Regulatory anchor**
- Part 11 §11.10(d) — limiting system access to authorized individuals; §11.300 (account controls)
- EU Annex 11 §12.1/§12.4 — access control and operator accountability (audit trails: §9)
- Least privilege / segregation of duties as standard GMP computerized-system controls

**Meets the standard when**
- [ ] Tools are denied by default; additions require a recorded human change decision
- [ ] Agent code executes in containment (e.g., gVisor/microVM) with scoped credentials
- [ ] Suspected prompt-injection attempts are logged as security events with human review
- [ ] Identity: humans via SSO/MFA; agents via dedicated service accounts with least-privilege scopes

---

## The seven operating rules (simulation-derived, normative)

1. Concurrency: first-writer-wins on approvals; all responses recorded.
2. Segregation of duties: drafter ≠ approver, enforced in policy.
3. Buffering: producer-side write-ahead + event-ID dedupe + sequence-gap alarm; no silent audit gaps.
4. Retention: per-record-class policy with QA-approved disposition; GDPR handled by crypto-shred, not deletion against WORM.
5. Completeness: no approval of a run with an incomplete trace.
6. Trusted time: canonical event time = audit-store receive time; producer clocks advisory.
7. Hardening defaults: security-relevant controls ship ON, not as setup steps.

## Evidence pack

A signed, portable, offline-verifiable archive per workflow run or review: full event
trail, records, signatures, data-quality results — packaged (RO-Crate), attested
(in-toto), signed (cosign), stored WORM. An inspector (or your QA consultant) can verify
it without access to your systems.

## Adoption

Self-assess against the checklists, or request a free Audit-Readiness Review — a
deterministic scan of your AI-assisted workflows scored against this standard. Nothing
stored; the report is yours either way. Verdicts include "not yet," in writing.

## Revision history

| Version | Date | Change |
|---------|------|--------|
| 0.1 | 2026-12-08 | Initial draft. Sources verified 2026-12-07/08; re-verification quarterly. |
| 0.1.1 | 2026-12-08 | Citation corrections from same-day re-verification: Annex 11 §12.1/§12.4 (was §7–8); §11.200(a)(1)(ii) current wording; CSA Feb 2026 reissue cited as current (docket FDA-2022-D-0795). |
| 1.0 | 2026-12-08 | Promoted for publication. All 17 anchors audited against live primary sources (`evidence/g0/claims-manifest.csv`); canonical URL set to standard.speedaitech.com. |
