# 02. Product Strategy and Opportunity Framing

## 1. Product vision

Help automotive programme teams see emerging delivery risks earlier and make evidence-backed decisions faster by connecting programme signals across engineering, supplier, validation and manufacturing workstreams.

## 2. Job to Be Done (JTBD)

When I am accountable for delivering a vehicle programme against committed quality, cost and timing targets, I want to identify which emerging engineering and supplier issues could affect the next critical milestone, so that I can mobilise the right owners and mitigation actions before the issue becomes a programme-level delay.

## 3. Opportunity framing

### Current workflow friction
- Programme data is spread across trackers, PLM/ALM systems, supplier reports and meeting notes.
- Risk descriptions vary in quality and are not always linked to downstream dependencies.
- Manual consolidation consumes review time.
- Status updates may be stale, incomplete or optimistic.
- The same issue can appear in multiple workstream reports without a single traceable view.
- Escalation is often driven by overdue status rather than predicted downstream impact.

### Why the problem matters
Vehicle programme milestones are dependency-driven. A late drawing release may delay supplier tooling; tooling delay may affect part availability; part availability may affect build events and validation; validation gaps may affect production readiness. Early identification creates more options for recovery than late escalation.

### Why AI may help
AI can interpret narrative updates, classify issue themes, connect semantically similar issues and generate concise evidence-linked summaries. Deterministic rules should calculate dates, dependency paths and threshold breaches. The product is therefore a hybrid decision-support workflow, not an autonomous programme controller.

## 4. Opportunity matrix

| Opportunity | Business value | Feasibility | MVP priority |
|---|---|---|---|
| Engineering release risk triage | High | High with structured milestone data | High |
| Supplier readiness early warning | High | Medium; supplier data quality varies | High |
| Validation issue summarisation | High | Medium | Medium |
| Cost overrun prediction | High | Low–Medium; requires reliable cost history | Later |
| Automatic engineering change approval | Potentially high | Low and unacceptable as autonomous MVP | Excluded |
| Generative programme review pack | Medium | High | Medium |

## 5. First wedge

Start with engineering release and supplier readiness risks for a single vehicle programme, covering a defined set of critical modules and upcoming build milestones. Do not attempt to predict every programme outcome or replace existing enterprise systems.

## 6. Build vs buy vs partner/API

**Recommendation:** API-first AI services plus an OEM-controlled data and workflow layer.

- Buy/use established OCR, language-model and hosting capabilities where permitted.
- Build the automotive-specific data model, dependency logic, risk taxonomy, workflow, permissions and audit layer.
- Integrate through approved APIs or controlled file ingestion.
- Keep the option to change model providers to reduce lock-in.

**Trade-offs:** API-first accelerates MVP learning but introduces vendor, latency, data-residency and variable inference-cost considerations. These must be addressed through procurement, security and architecture review.

## 7. Positioning

AutoPilot AI is a programme decision-support layer that complements PLM, ERP, ALM, issue tracking and existing PMO dashboards. It does not replace the authoritative system of record.
