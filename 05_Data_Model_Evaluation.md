# 05. Data, Model and Evaluation Strategy

## 1. Problem as AI tasks

AutoPilot AI is a hybrid system with distinct tasks:
- Classification: categorise narrative updates (design release, supplier, validation, quality, manufacturing).
- Summarisation: produce concise evidence-linked issue summaries.
- Recommendation generation: draft possible next actions from approved playbooks.
- Ranking: prioritise review items using deterministic impact and urgency signals, supplemented by validated AI-derived features.

Date calculations, dependency checks and mandatory escalation rules should remain deterministic.

## 2. Data model

Core entities:
- Programme: programme ID, vehicle/platform, phase, baseline version.
- Milestone: milestone ID, name, baseline date, forecast date, status, criticality.
- Workstream: engineering, purchasing, supplier quality, validation, manufacturing, etc.
- Issue: issue ID, description, category, severity, status, owner, created/updated dates.
- Dependency: predecessor, successor, relationship and criticality.
- Supplier/part: supplier ID, part/module ID, readiness status, planned delivery and evidence.
- Decision: recommendation, reviewer action, rationale, timestamp and model/rule version.

## 3. Data sources and assumptions

Potential approved sources:
- Programme milestone tracker.
- Engineering issue and change logs.
- PLM release status.
- Supplier readiness reports.
- Validation / test issue summaries.
- Meeting action logs.

**Data limitation:** No actual OEM system data has been provided for this capstone. The prototype therefore uses synthetic illustrative records. Production use would require data-owner approval, data mapping, quality profiling, privacy/security review and integration testing.

## 4. Ground truth and labelling

A cross-functional panel of experienced programme, engineering, supplier and quality reviewers should label a representative sample:
- Risk category.
- Severity and impact.
- Whether escalation was warranted.
- Affected milestone(s).
- Appropriate next action.
- Whether the AI summary is supported by the source.

Use two independent reviewers for a sample and adjudicate disagreements. Preserve label definitions and reviewer rationale.

## 5. Baseline and model approach

**Baseline:** existing dashboard plus deterministic rules for overdue milestones, missing approvals, due-date proximity and dependency criticality.

**MVP AI approach:** approved enterprise language-model API for narrative classification and summarisation, constrained to supplied records and a controlled action vocabulary. Use retrieval only from approved programme documents. Do not fine-tune on confidential data for the MVP.

**Fallback:** if the model is unavailable or confidence is insufficient, show rule-based flags and original source text.

## 6. Evaluation framework

| Metric type | Metric | Why it matters |
|---|---|---|
| Technical | High-priority risk precision | Limits noisy escalations |
| Technical | High-priority risk recall | Avoids missing important risks |
| Technical | Summary factuality / evidence support | Prevents unsupported claims |
| Technical | Classification macro-F1 | Checks performance across risk categories |
| Business | Review preparation time | Measures workflow efficiency |
| Business | Time to assign accountable owner | Measures response speed |
| Business | Action closure lead time | Measures operational follow-through |
| Trust | Critical-risk false-negative rate | Key safety and delivery guardrail |
| Trust | Human override rate and reasons | Reveals weak recommendations |
| Trust | Source traceability rate | Ensures auditability |

## 7. Proposed pilot gates (targets, not achieved results)

- At least 90% of AI statements in sampled summaries traceable to source evidence.
- No critical-risk item may be auto-closed or auto-approved.
- High-priority risk recall target of at least 90% on a reviewer-labelled pilot set; investigate every miss.
- At least 20% reduction in review-pack preparation time versus a measured baseline, without deterioration in risk detection.
- 100% of high-impact recommendations routed to an authorised human reviewer.

These thresholds are proposed for discussion and should be calibrated with the OEM risk owner before pilot approval.

## 8. Monitoring

Track data freshness, missing-field rates, model/API errors, latency, category drift, override patterns, false negatives and changes in source-system definitions. Re-evaluate after process changes, model changes or new programme phases.
