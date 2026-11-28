# 07. Ethics, Governance and Risk Note

## 1. Governance position

AutoPilot AI is a decision-support product. It does not hold delegated authority for engineering design, safety, regulatory compliance, supplier nomination, quality release or programme baseline approval.

## 2. Principal risks

| Risk | Potential harm | Control |
|---|---|---|
| False negative: critical issue not flagged | Late mitigation, build disruption or delayed SOP | High-recall evaluation, deterministic checks, human review |
| False positive / alert fatigue | Teams ignore warnings | Precision monitoring, prioritisation and feedback |
| Hallucinated summary or action | Incorrect management decision | Evidence-grounded output, source links, reviewer validation |
| Stale or incomplete source data | Misleading programme health | Data freshness indicators and missing-data warnings |
| Bias across suppliers or workstreams | Unequal or unfair escalation | Review category-level performance and input quality |
| Confidential data exposure | Commercial/IP/security harm | Access controls, approved hosting, encryption and retention limits |
| Automation bias | Over-reliance on recommendations | Clear AI labels, mandatory review and override |
| Model/API outage | Loss of AI-assisted workflow | Deterministic fallback and source-system access |

## 3. Harm scenarios

- A supplier readiness issue is incorrectly summarised as low risk, causing a missed build-readiness concern.
- A model confuses an obsolete drawing revision with the current release and recommends an inappropriate action.
- A generated summary omits a qualification failure and creates false confidence.
- Sensitive supplier pricing or design data is exposed to an unauthorised model provider.
- Repeated false alerts cause teams to stop reviewing the risk queue.

## 4. Controls

- Use only approved data sources and authorised users.
- Apply least-privilege, role-based access.
- Keep source records and AI outputs separately identifiable.
- Require evidence references for material claims.
- Use approved action templates and controlled risk taxonomies.
- Require human approval for high-impact actions.
- Log prompts, model/version metadata, source IDs, recommendations and human decisions subject to OEM policy.
- Provide a kill switch and rollback to the existing process.
- Conduct security, privacy, legal and functional validation before production.

## 5. Launch blockers

Do not launch or expand if:
- Critical-risk recall is below the agreed threshold.
- Material AI claims cannot be traced to approved evidence.
- Confidential data controls are not approved.
- High-impact recommendations bypass authorised reviewers.
- Users cannot override or challenge recommendations.
- The fallback process is not reliable.
- There is no accountable product owner and operational support model.

## 6. Accountability

Product owner: accountable for product scope and performance.  
Data owners: accountable for source access and data quality.  
Engineering / quality / supplier authorities: accountable for domain decisions.  
IT security and legal: accountable for applicable controls and approvals.  
Programme leadership: accountable for deciding whether the workflow is suitable for use.
