---
layout: default
title: NexaBridge Financial | Project Planning & Architecture
---

<style>
.nb-plan { width:100%; }
.nb-plan .nb-hero { background:#092f43; color:#fff; padding:28px; border-radius:12px; border-bottom:5px solid #28b8bd; margin:0 0 24px; }
.nb-plan .nb-hero h1,.nb-plan .nb-hero h2 { color:#fff; border:0; margin-top:0; }
.nb-plan .nb-hero p { color:#dceef2; }
.nb-plan .nb-grid { display:grid; gap:16px; margin:20px 0; }
.nb-plan .nb-three { grid-template-columns:repeat(3,minmax(0,1fr)); }
.nb-plan .nb-two { grid-template-columns:repeat(2,minmax(0,1fr)); }
.nb-plan .nb-card { background:#f5f8fa; color:#243746; border:1px solid #dce5eb; border-radius:10px; padding:18px; box-sizing:border-box; }
.nb-plan .nb-card h3 { color:#092f43; margin-top:0; }
.nb-plan .nb-card p:last-child { margin-bottom:0; }
.nb-plan .nb-label { color:#087e85; font-size:12px; font-weight:700; letter-spacing:1px; }
.nb-plan .nb-callout { background:#eaf5f6; color:#163c49; border-left:5px solid #087e85; padding:18px; margin:22px 0; border-radius:0 8px 8px 0; }
.nb-plan .nb-table-wrap { width:100%; overflow-x:auto; margin:18px 0 26px; }
.nb-plan .nb-table-wrap table { display:table !important; width:100% !important; max-width:none !important; border-collapse:collapse; margin:0; }
.nb-plan .nb-table-wrap th,.nb-plan .nb-table-wrap td { padding:12px; border:1px solid #dce5eb; text-align:left; vertical-align:top; }
.nb-plan .nb-table-wrap th { background:#092f43; color:#fff; }
.nb-plan .nb-node { padding:16px; border-radius:8px; text-align:center; background:#092f43; color:#fff; }
.nb-plan .nb-arrow { text-align:center; font-size:24px; color:#087e85; margin:5px 0; }
.nb-plan .nb-layer { padding:16px; border-radius:8px; text-align:center; color:#243746; }
.nb-plan .nb-nav { display:flex; flex-wrap:wrap; gap:8px; margin:20px 0; }
.nb-plan .nb-nav a { padding:7px 12px; background:#e9f4f5; color:#075b63; border:1px solid #bddde0; border-radius:6px; text-decoration:none; font-size:13px; }
.nb-plan .nb-footer { border-top:1px solid #dce5eb; padding:20px 0; margin-top:30px; }
@media(max-width:700px){ .nb-plan .nb-three,.nb-plan .nb-two { grid-template-columns:1fr; } .nb-plan .nb-hero { padding:20px; } }
</style>

<div class="nb-plan" markdown="1">

<div class="nb-hero">
<h1>Project Planning &amp; Architecture</h1>
<h2>NexaBridge Financial</h2>
<p>Business Requirements · Scope Definition · Enterprise Data Design · Solution Architecture</p>
<p>Personal Capstone | Master of Data Science and Analytics | University of Calgary</p>
</div>

<div class="nb-nav">
<a href="#project-context">Context</a>
<a href="#organizational-structure">Organization</a>
<a href="#project-scope">Scope</a>
<a href="#business-requirements">Requirements</a>
<a href="#business-workflows">Workflows</a>
<a href="#business-rules-register">Business Rules</a>
<a href="#solution-architecture">Architecture</a>
<a href="#data-governance">Governance</a>
<a href="#implementation-strategy">Implementation</a>
</div>

## Project Context

NexaBridge Financial is a fictional Canadian financial technology company operating across digital payment processing, merchant services and consumer lending. The project uses synthetic business data to consolidate technical competencies developed during the first semester of the Master of Data Science and Analytics program.

The Data Modernization and Decision Intelligence Initiative establishes an interconnected data ecosystem in which the outputs of one functional area serve as inputs for another. The business context draws on professional experience in banking operations, payment services, merchant support and financial information processing.

The organization requires integrated data infrastructure to address fragmented information, manual reconciliation, inconsistent performance metrics and limited predictive capabilities.

## Organizational Structure

<div class="nb-node"><strong>NexaBridge Financial</strong><br>Financial Technology &amp; Consumer Lending</div>
<div class="nb-arrow">↓</div>
<div class="nb-grid nb-three">
<div class="nb-card"><h3>Payment Processing</h3><p>Transaction authorization, processing and settlement. Revenue through processing fees.</p></div>
<div class="nb-card"><h3>Merchant Services</h3><p>Merchant onboarding, account services and commercial relationships. Revenue through merchant service fees.</p></div>
<div class="nb-card"><h3>Consumer Lending</h3><p>Loan origination, financing and repayment management. Revenue through interest and applicable lending fees.</p></div>
</div>

### Business Departments

<div class="nb-table-wrap" markdown="1">

| Department | Responsibilities | Capstone involvement |
|---|---|---|
| Finance | Revenue, costs, reconciliation, profitability and financial targets | Core stakeholder |
| Risk Management | Credit risk, delinquency, fraud risk and financial exposure | Consumer lending risk |
| Operations | Transaction processing, settlements, refunds and operational performance | Core stakeholder |
| Customer Success | Support, complaints, customer satisfaction and retention | Supporting information where relevant |
| Marketing | Acquisition, campaigns, engagement and conversion | Selected acquisition analytics |
| Technology & Data | Systems, infrastructure, integration, analytics and automation | Technical implementation |
| Legal & Compliance | Customer verification, privacy and compliance monitoring | Governance context |
| Sales & Partnerships | Merchant acquisition, commercial relationships and sales performance | Selected merchant growth analytics |
| Human Resources | Employee records, workforce planning, compensation, benefits and incentives | Future expansion |
| Executive Leadership | Strategic direction, business targets and organizational performance | Consumer of selected business metrics |

</div>

### Cross-functional information requirements

Departments consume information beyond their own operational responsibilities. Finance uses transaction and repayment records to calculate revenue; Risk Management uses customer and repayment histories to assess delinquency; Marketing and Sales use merchant activity to assess acquisition effectiveness.

Human Resources illustrates another potential cross-functional use case: employee records, reporting relationships, employment dates, job titles, salary history, pay bands, benefits and performance records can be combined with validated sales results to calculate bonuses and monitor compensation. This use case belongs to the broader enterprise design, rather than the current technical implementation.

## Project Scope

The capstone focuses on three interconnected analytical domains. The wider organizational structure provides a foundation for future analytical initiatives without requiring a separate solution for every department.

<div class="nb-grid nb-three">
<div class="nb-card"><span class="nb-label">DOMAIN 01 · PRIMARY</span><h3>Payment Operations &amp; Financial Performance</h3><p>Transaction volumes, payment failures, processing revenue, costs, settlements and profitability.</p><p><strong>Stakeholders:</strong> Operations and Finance.</p></div>
<div class="nb-card"><span class="nb-label">DOMAIN 02 · SECONDARY</span><h3>Merchant Growth &amp; Commercial Performance</h3><p>Merchant activity, acquisition channels, campaign effectiveness and commercial performance.</p><p><strong>Stakeholders:</strong> Sales, Marketing and Finance.</p></div>
<div class="nb-card"><span class="nb-label">DOMAIN 03 · PREDICTIVE</span><h3>Consumer Lending &amp; Risk Analytics</h3><p>Loan portfolio performance, repayment behaviour and future delinquency risk.</p><p><strong>Stakeholders:</strong> Risk Management and Finance.</p></div>
</div>

### Technical Workstreams

<div class="nb-table-wrap" markdown="1">

| Workstream | Responsibility | Deliverable |
|---|---|---|
| Data Engineering | Ingest and validate database, API and file records | Bronze and Silver datasets |
| Analytics Engineering | Transform validated data into reusable analytical models | Gold-layer models, metrics and tests |
| Business Analytics & BI | Investigate operational and commercial performance | Statistical investigations and integrated Power BI report |
| Data Science | Engineer features and evaluate predictive models | Consumer lending delinquency model |
| Shared Automation | Coordinate workflows and monitor execution | n8n orchestration and notifications |

</div>

### Scope Boundaries

<div class="nb-grid nb-two">
<div class="nb-card"><h3>In Scope</h3><ul><li>Payment and financial performance analytics</li><li>Merchant growth and acquisition analytics</li><li>Consumer lending risk modelling</li><li>Multi-source ingestion and data quality</li><li>Dimensional modelling and standardized metrics</li><li>Statistical analysis and business intelligence</li><li>Workflow automation</li></ul></div>
<div class="nb-card"><h3>Future Expansion</h3><ul><li>Workforce and compensation analytics</li><li>Dedicated customer support analytics</li><li>Enterprise-wide compliance reporting</li><li>Advanced fraud detection</li><li>Automated lending decisions</li><li>Comprehensive departmental reporting</li><li>Production enterprise deployment</li></ul></div>
</div>

## Business Requirements

The requirements below establish the analytical investigation backlog. The core questions prioritize end-to-end implementation; supporting questions can be addressed using the same models where time and data availability permit.

<div class="nb-table-wrap" markdown="1">

| ID | Domain | Business question | Priority |
|---|---|---|---|
| REQ-PAY-001 | Payments & Finance | How do transaction volume, success rate and processing revenue change over time? | Core |
| REQ-PAY-002 | Payments & Finance | Which payment methods or merchant segments have higher failure rates, and are those differences statistically meaningful? | Core |
| REQ-PAY-003 | Payments & Finance | Which segments contribute most to processing costs and profitability? | Supporting |
| REQ-PAY-004 | Payments & Finance | Can settlements be reconciled against eligible transactions and adjustments? | Supporting |
| REQ-MER-001 | Merchant Growth | Which merchant segments generate the most activity and revenue? | Core |
| REQ-MER-002 | Merchant Growth | Which acquisition channels convert prospects into active merchants most effectively? | Core |
| REQ-MER-003 | Merchant Growth | How do acquisition costs and campaign returns differ across channels? | Supporting |
| REQ-LND-001 | Lending & Risk | What proportion of the eligible loan portfolio is delinquent? | Core |
| REQ-LND-002 | Lending & Risk | Can historical customer and repayment information predict future delinquency? | Core |
| REQ-LND-003 | Lending & Risk | Which characteristics are associated with delinquency, and how well does the model distinguish risk? | Core |
| REQ-TEC-001 | Technology | Can records be ingested, transformed and validated across all three source types? | Core |
| REQ-TEC-002 | Technology | Can pipeline execution and failures be monitored through automated workflows? | Core |

</div>

## Business Workflows

Business workflows identify how operational records originate and how they are consumed across the organization. These are conceptual process designs for the selected analytical domains.

<div class="nb-grid nb-three">
<div class="nb-card"><h3>Payment Lifecycle</h3><p>Payment initiated → Authorization → Processing outcome → Settlement or exception handling → Financial reconciliation.</p><p><strong>Records:</strong> Transactions, processing fees, settlements, refunds and chargebacks.</p></div>
<div class="nb-card"><h3>Merchant Acquisition</h3><p>Campaign or sales contact → Prospect acquisition → Merchant onboarding → Activation → Transaction activity → Commercial performance measurement.</p><p><strong>Records:</strong> Campaigns, acquisition events, merchants and transactions.</p></div>
<div class="nb-card"><h3>Consumer Lending</h3><p>Customer application → Risk assessment → Approval or rejection → Disbursement for approved loans → Scheduled repayment → Collection → Delinquency monitoring or closure.</p><p><strong>Records:</strong> Customers, loans, repayment schedules and payment events.</p></div>
</div>

<div class="nb-callout"><strong>Cross-functional integration:</strong> Merchant onboarding records connect to payment activity and financial results; marketing acquisition events connect to merchant activation and revenue; lending and repayment records connect to portfolio performance and predictive risk features.</div>

## Business Rules Register

Business rules establish the operational policies, relationships and calculation constraints that guide data generation, transformations and validation. Rule identifiers remain stable as the technical implementation evolves.

### Established Rules

<div class="nb-table-wrap" markdown="1">

| Rule ID | Business rule | Responsible function | Intended enforcement |
|---|---|---|---|
| BR-001 | Every loan belongs to an existing customer. | Risk Management | Referential integrity validation |
| BR-002 | Every merchant payment identifies a valid merchant. | Operations | Referential integrity validation |
| BR-003 | A customer may hold multiple loans. | Risk Management | One-to-many relationship |
| BR-004 | Failed payments generate no processing revenue under the selected pricing policy. | Finance | Revenue calculation and validation |
| BR-005 | A loan becomes delinquent when an unpaid scheduled payment reaches 30 days overdue. | Risk Management | As-of-date delinquency calculation |
| BR-006 | Analytical workloads cannot directly modify live operational records. | Technology & Data | Read-only source access and isolated analytical environments |

</div>

### Additional Rules for Design Review

<div class="nb-table-wrap" markdown="1">

| Rule ID | Proposed rule | Domain |
|---|---|---|
| BR-016 | Transaction identifiers uniquely identify payment records at the defined transaction grain. | Payments |
| BR-017 | A refund references an eligible original payment; cumulative refunds cannot exceed its refundable amount. | Payments |
| BR-018 | Settlement reconciliation accounts for applicable fees, refunds and adjustments. | Finance |
| BR-019 | Acquisition attribution follows a documented rule to prevent double counting conversions. | Marketing |
| BR-020 | Repayment events reference valid loans; allocation across principal, interest and fees follows a documented policy. | Lending |
| BR-021 | Predictive features use only information available at the observation date. | Lending Risk |

</div>

### Future HR Rules

<div class="nb-table-wrap" markdown="1">

| Rule ID | Proposed rule |
|---|---|
| BR-007 | Employees belong to valid departments. |
| BR-008 | Employees occupy valid job positions. |
| BR-009 | Job positions are associated with approved pay bands. |
| BR-010 | Salary adjustments retain historical amounts and effective dates. |
| BR-011 | Employees cannot report directly or indirectly to themselves. |
| BR-012 | Bonuses use approved eligibility criteria and validated performance information. |
| BR-013 | Work anniversaries use the original employment start date. |
| BR-014 | Compensation and benefits information is restricted to authorized users. |
| BR-015 | Salaries above the applicable pay band maximum are flagged for review. |

</div>

## Data Source Inventory

The source inventory identifies candidate business entities and their analytical purpose. Final table grain, attributes, keys, source assignments and data volumes will be established during detailed modelling.

<div class="nb-table-wrap" markdown="1">

| Candidate entity | Analytical purpose |
|---|---|
| Customers | Customer relationships and historical behaviour |
| Merchants | Merchant profiles, segments and onboarding |
| Accounts | Customer and merchant account relationships where needed |
| Transactions | Payment activity, outcomes and processing revenue |
| Settlements | Merchant fund transfers and reconciliation |
| Refunds & Chargebacks | Reversals, disputes and financial adjustments |
| Loans | Lending terms and portfolio performance |
| Repayment Schedules & Events | Obligations, collections and delinquency |
| Marketing Campaigns | Acquisition expenditure and campaign performance |
| Acquisition Events | Prospect attribution and conversion |
| Sales Performance | Commercial targets and merchant acquisition |
| Business Targets | Actual versus target performance |
| Processing Costs | Operational costs and profitability |
| Pipeline Execution Logs | Technical monitoring and data quality |

</div>

The source design uses PostgreSQL through Supabase, REST API responses in JSON, and CSV files. The distribution of entities across these source types will reflect operational ownership and the integration requirements of the project.

## Solution Architecture

The architecture separates operational records from analytical workloads through a centralized Databricks lakehouse. Departmental datasets derive from shared validated records rather than independent copies of operational truth.

<div class="nb-grid nb-three">
<div class="nb-card" style="text-align:center"><strong>Supabase / PostgreSQL</strong><p>Relational records</p></div>
<div class="nb-card" style="text-align:center"><strong>REST APIs</strong><p>JSON responses</p></div>
<div class="nb-card" style="text-align:center"><strong>CSV Files</strong><p>Business data extracts</p></div>
</div>
<div class="nb-arrow">↓</div>
<div class="nb-node"><strong>Extraction &amp; Ingestion</strong><br>Python · SQL · API requests</div>
<div class="nb-arrow">↓</div>
<div class="nb-node"><strong>Databricks Lakehouse</strong></div>
<div class="nb-layer" style="background:#f5e5d8;border-top:4px solid #b87333;margin-top:10px"><strong>Bronze — Raw Data</strong><br>Source records preserved for traceability and reprocessing.</div>
<div class="nb-arrow">↓</div>
<div class="nb-layer" style="background:#e8edf2;border-top:4px solid #8395a7"><strong>Silver — Validated Data</strong><br>PySpark transformations, standardization, deduplication and validation.</div>
<div class="nb-arrow">↓</div>
<div class="nb-layer" style="background:#fff4d2;border-top:4px solid #c69b35"><strong>Gold — Business-Ready Data</strong><br>dbt Core, SQL transformations, facts, dimensions and reusable metrics.</div>
<div class="nb-arrow">↓</div>
<div class="nb-grid nb-three">
<div class="nb-card" style="text-align:center"><strong>Payments &amp; Finance</strong><p>Analytical mart</p></div>
<div class="nb-card" style="text-align:center"><strong>Merchant &amp; Commercial</strong><p>Analytical mart</p></div>
<div class="nb-card" style="text-align:center"><strong>Lending &amp; Risk</strong><p>Analytical mart</p></div>
</div>
<div class="nb-arrow">↓</div>
<div class="nb-grid nb-two">
<div class="nb-card" style="text-align:center"><strong>Business Analytics &amp; BI</strong><p>Power BI · SQL · R · Python</p></div>
<div class="nb-card" style="text-align:center"><strong>Data Science</strong><p>Feature engineering · Statistical modelling · Risk predictions</p></div>
</div>
<div class="nb-node"><strong>n8n — Shared Workflow Orchestration</strong><br>Scheduling · Execution monitoring · Notifications</div>

### Departmental Consumption

Analytical consumers can query governed views, use materialized analytical tables, create point-in-time snapshots and work within isolated analytical sandboxes. Views retrieve current results when queried; snapshots preserve a defined historical state for reproducibility. Neither requires analysts to modify operational records.

## Data Governance

<div class="nb-table-wrap" markdown="1">

| Dataset | Proposed business owner | Analytical consumers |
|---|---|---|
| Customer records | Customer Success | Authorized Risk, Marketing and Operations users |
| Merchant records | Sales & Partnerships | Finance, Operations, Marketing and Risk |
| Payment transactions and settlements | Operations | Finance, Risk and authorized Customer Success users |
| Loans and repayments | Consumer Lending business line | Finance, Risk and Operations |
| Campaign and acquisition records | Marketing / Sales | Finance and commercial analytics |
| Processing costs and targets | Finance | Operations and authorized Leadership users |
| Pipeline execution logs | Technology & Data | Authorized technical users |

</div>

Access should follow least-privilege principles, with sensitive information restricted to authorized consumers. Central records remain governed, metric definitions remain consistent, and departmental transformations retain lineage to their source data. The implementation of permissions depends on available platform capabilities.

## Technology Selection

<div class="nb-table-wrap" markdown="1">

| Technology | Intended role |
|---|---|
| Supabase / PostgreSQL | Operational relational data source |
| REST API / JSON | API-based source integration |
| CSV | File-based ingestion |
| Python / PySpark | Data generation, ingestion and scalable transformations |
| Databricks / Delta Lake | Central analytical storage and medallion architecture |
| dbt Core / SQL | Reusable transformations, modelling and tests |
| R / Python | Statistical investigations and visualization |
| Scikit-learn | Predictive modelling and evaluation |
| Power BI | Integrated analytical reporting |
| n8n / Docker | Workflow automation and monitoring |
| Git / GitHub | Version control and project documentation |

</div>

The connection methods, available compute and free-tier restrictions require technical validation before integration decisions are finalized. File-based transfers may be used where direct connections are unavailable, with the resulting limitations documented.

## Implementation Strategy

<div class="nb-table-wrap" markdown="1">

| Sequence | Work | Completion criteria |
|---|---|---|
| 1 | Requirements and detailed data design | Core questions mapped to entities, attributes, relationships and business rules |
| 2 | Source data and ingestion | Database, API and file records ingested into Bronze with traceable counts |
| 3 | Validation and transformation | Silver records meet defined schema, uniqueness and relationship checks; exceptions are documented |
| 4 | Analytical modelling | Gold facts and dimensions support selected metrics; tests and reconciliation checks recorded |
| 5 | Business analytics | Integrated report and statistical investigation address core payment and merchant questions |
| 6 | Predictive modelling | A time-aware evaluation assesses future delinquency prediction without target leakage |
| 7 | Automation and evaluation | A representative workflow demonstrates execution monitoring and failure notification; findings and limitations documented |

</div>

The implementation prioritizes a representative end-to-end workflow before expanding dataset volumes, analytical questions or automation coverage. Success is assessed through data quality, reproducibility, correct metric definitions, appropriate statistical methods and the usefulness of the resulting business insights.

### Detailed Design Documentation

The enterprise entity relationship diagram, field-level data dictionary, metric definitions, source-to-target mappings and implementation tests will be developed from the confirmed business requirements. Technical decisions and validation results will be documented with their corresponding workstreams.

<div class="nb-footer">
<a href="./nexabridge.html">← Return to NexaBridge Financial</a> &nbsp; | &nbsp; <a href="./">Portfolio Homepage</a>
</div>

</div>
