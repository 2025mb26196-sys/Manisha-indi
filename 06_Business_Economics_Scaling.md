# 06. Business, Economics and Scaling View

## 1. Value proposition

AutoPilot AI aims to create value through:
- Earlier visibility of risks affecting critical milestones.
- Reduced manual consolidation and review-pack preparation.
- Faster assignment of accountable owners.
- Better continuity between issue evidence, mitigation and leadership decisions.
- More consistent risk language across workstreams.

The product does not guarantee prevention of delays or cost overruns. Value must be demonstrated through a controlled pilot.

## 2. Customer and monetisation

Initial customer: automotive OEM programme organisations with multiple concurrent vehicle programmes.

Potential commercial models:
- Enterprise annual licence by OEM / business unit.
- Tiered licence by active programme and user population.
- Optional integration and deployment services.
- Private-cloud or customer-managed deployment for organisations with strict data controls.

For an internal OEM deployment, the business case may be measured as operational value rather than external revenue.

## 3. Cost drivers

- Language-model/API inference.
- Cloud hosting, storage and monitoring.
- Integration with PLM, ERP, ALM and programme systems.
- Data engineering and taxonomy maintenance.
- Cybersecurity, access control and audit.
- User training and change management.
- Human review of uncertain or high-impact recommendations.

## 4. Unit economics logic

Illustrative value equation:

**Net annual value = (hours saved per review × reviews per year × loaded hourly cost) + verified avoided rework value – annual platform, integration and operating costs.**

Avoided rework should only be counted where a credible baseline and causal evidence exist. Do not count the same benefit twice across engineering, supplier and programme teams.

## 5. Illustrative scenario model

The following is a planning example only, not an observed OEM result.

| Input | Illustrative assumption |
|---|---:|
| Review meetings per programme per year | 48 |
| Preparation hours saved per review | 2 |
| Loaded team cost per hour | ₹1,500 |
| Annual review-preparation value | ₹1,44,000 |
| Programmes in deployment | 10 |
| Illustrative annual preparation value | ₹14,40,000 |

This excludes any avoided delay or rework benefit and excludes platform/integration costs. Actual assumptions must be validated with Finance and programme teams.

## 6. Scaling constraints

- Different OEMs use different milestone taxonomies and maturity gates.
- Source-system data quality and access vary.
- Supplier information may be commercially sensitive.
- Model performance may drift across vehicle phases and workstreams.
- Integration complexity may outweigh model cost.
- Adoption depends on trust, ownership and existing governance.
- Latency and availability must fit programme review workflows.

## 7. Scale strategy

1. Prove one-programme workflow fit.
2. Expand to additional modules and workstreams within the same programme.
3. Validate transferability to a second programme.
4. Standardise reusable connectors and governance controls.
5. Consider multi-OEM productisation only after security, configuration and value evidence are established.
