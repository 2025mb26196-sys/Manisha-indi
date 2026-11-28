# 03. PM Artifact Pack

## 1. Problem statement

Automotive programme leaders lack a consolidated, evidence-linked view of emerging engineering and supplier risks that may affect critical vehicle milestones. Manual consolidation and inconsistent issue narratives delay prioritisation and escalation. The opportunity is to assist teams in identifying, explaining and assigning actions for the most consequential risks while preserving human accountability.

## 2. Product requirements document (PRD-lite)

### Users
Programme Manager, Chief Engineer, Module Lead, Supplier Readiness Lead, PMO Analyst.

### User stories
- As a Programme Manager, I want a ranked list of risks with evidence and affected milestones so I can focus the weekly review on the most consequential issues.
- As a Module Lead, I want to see why an issue was flagged and correct inaccurate source information.
- As a Supplier Readiness Lead, I want supplier risks linked to affected parts and build events.
- As a senior reviewer, I want an auditable record of recommendations, overrides and escalations.

### Functional requirements
1. Import approved milestone, issue, owner, supplier and dependency records.
2. Validate mandatory fields and flag missing or stale data.
3. Apply deterministic rules for overdue milestones, due-date proximity and dependency criticality.
4. Use AI to classify narrative updates, summarise evidence and propose actions.
5. Display confidence and supporting source records.
6. Route low-confidence or high-impact cases to human review.
7. Record accept, edit, reject and escalate decisions with user and timestamp.
8. Export a programme review summary.

### Non-functional requirements
- Role-based access and least-privilege permissions.
- Encryption in transit and at rest in production.
- Traceable source references and version history.
- Clear response-time target to be agreed during pilot.
- No use of confidential OEM data for model training without explicit approval.
- Availability, retention and recovery requirements to be set by the OEM IT owner.

### Out of scope
- Autonomous engineering release or design approval.
- Automated supplier penalties or commercial commitments.
- Autonomous safety or regulatory decisions.
- Replacing PLM, ERP, ALM or the programme baseline.
- Unsupervised changes to milestone dates or risk ownership.

## 3. Core workflow

1. Approved programme data is ingested.
2. Data quality checks identify missing, stale or inconsistent records.
3. Rules engine checks dates, status and known dependencies.
4. AI classifies update text and generates a concise evidence-based summary.
5. Risk engine combines rule outputs and AI signals into a review queue.
6. Owner reviews evidence, accepts or edits the recommendation, or escalates.
7. Decision and rationale are logged.
8. Programme dashboard and review pack are refreshed.

## 4. Feature prioritisation

| Feature | User value | Effort | Confidence | Priority |
|---|---|---|---|---|
| Milestone and issue dashboard | High | Medium | High | P0 |
| Rule-based overdue/dependency flags | High | Medium | High | P0 |
| AI update summarisation | High | Medium | Medium | P0 |
| Evidence-linked risk recommendation | High | Medium | Medium | P0 |
| Human override and audit log | High | Medium | High | P0 |
| Supplier portal integration | High | High | Medium | P1 |
| Predictive cost impact model | Medium–High | High | Low until data validated | P2 |
| Autonomous baseline change | Not acceptable | High | Low | Excluded |

## 5. MVP definition

The MVP demonstrates a single programme risk-review loop using synthetic or approved sample data. It must show:
- Programme health and milestone status.
- Risk ranking and reason.
- Affected workstream or milestone.
- Recommended action and accountable role.
- Confidence / evidence limitations.
- Human accept, edit, reject and escalate controls.

## 6. Success metrics

**Product:** weekly active reviewers, review completion rate, recommendation interaction rate.  
**Business:** review preparation time, time from risk signal to owner assignment, action closure lead time.  
**Trust:** critical-risk recall, false-negative rate, override rate, unsupported-claim rate, source traceability.

## 7. AI-specific PM changes

The PRD must specify data assumptions, confidence handling, fallback behaviour, model evaluation, human review, auditability and rollback. The roadmap must include learning gates, not only feature delivery.
