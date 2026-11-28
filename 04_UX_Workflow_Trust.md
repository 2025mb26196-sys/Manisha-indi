# 04. UX, Workflow and Trust Design

## 1. Design principle

The interface should behave like a disciplined programme review assistant, not an autonomous engineering authority. Every AI-generated insight must be distinguishable from verified source data and deterministic rule outputs.

## 2. Primary user journey

1. Programme Manager opens the selected vehicle programme.
2. Dashboard shows milestone health, open risks and data freshness.
3. User filters by module, workstream, supplier, milestone or severity.
4. User opens a risk card and sees the source update, rule trigger, related dependency and AI-generated summary.
5. User reviews the proposed action and accountable role.
6. User accepts, edits, rejects or escalates the recommendation.
7. System records the decision, rationale, reviewer and timestamp.
8. The programme review summary is exported for the leadership meeting.

## 3. Main screens

- **Programme overview:** milestone timeline, workstream health, overdue actions and data freshness.
- **Risk queue:** ranked risks with severity, affected milestone, owner and confidence.
- **Risk detail:** source evidence, linked issues, dependency path, AI summary and proposed mitigation.
- **Decision panel:** accept / edit / reject / escalate with mandatory rationale for material overrides.
- **Review pack:** concise status, decisions required, key changes since last review and unresolved blockers.

## 4. Trust and explainability

Visible to users:
- Source record and last-updated timestamp.
- Whether a finding came from a deterministic rule or AI interpretation.
- Confidence label and known data gaps.
- Reason for prioritisation.
- Affected milestone and dependency chain.
- Human decision status and audit history.

Hidden or prohibited:
- Unsupported claims presented as facts.
- A single opaque “AI score” without explanation.
- Any suggestion that an AI recommendation is an engineering approval.
- Model-generated dates or owners that are not validated against source records.

## 5. Uncertainty handling

| Condition | Product behaviour |
|---|---|
| High confidence, low/medium impact | Show recommendation for owner confirmation |
| Medium confidence | Show evidence and uncertainty; require reviewer validation |
| Low confidence or missing source data | Mark “insufficient evidence”; request data or route to manual review |
| High impact / safety / regulatory relevance | Mandatory qualified human review; no automated disposition |
| Integration or model failure | Fall back to source dashboard and deterministic checks |

## 6. Human-in-the-loop controls

The user can correct issue classification, change the proposed action, reassign ownership, reject a recommendation and escalate. The system records the original recommendation and the human decision separately. Human reviewers remain accountable for engineering, supplier, quality and programme decisions.

## 7. Accessibility and adoption

Use familiar automotive programme language, consistent severity definitions, clear colour-independent labels, keyboard-accessible controls and role-specific views. Pilot onboarding should include examples of correct and incorrect AI interpretations.
