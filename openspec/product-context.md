# Product Requirements Document: Consulting Finance Intelligence

**Product type:** Atlassian Cloud Marketplace application  
**Architecture:** Forge application + Rovo Agent + Teamwork Graph  
**Target market:** Consulting firms  
**Primary user:** Finance Manager

## 1. Product Overview

Consulting Finance Intelligence is an AI-powered financial intelligence application for consulting firms using Atlassian.

It connects project delivery, timesheet, contract, invoicing and accounting information to help finance teams detect potential revenue leakage, reconcile financial records, investigate profitability issues and resolve financial discrepancies.

The product complements existing accounting and project management systems rather than replacing them.

## 2. Problem Statement

Consulting firms maintain financial information across disconnected systems such as Jira, Tempo, CRM platforms and accounting software.

Finance teams manually collect, compare and validate these records to understand project financial performance, identify unbilled work and investigate discrepancies.

This creates:
- Fragmented and inconsistent financial information.
- Revenue leakage and missed billing opportunities.
- Difficult and time-consuming reconciliation.
- Limited visibility into project financial health.
- Reactive financial investigations and delayed resolution.

**Product goal:** Provide a unified, auditable financial intelligence layer that connects these systems and helps consulting firms identify and resolve financial issues.

## 3. Target Users

| Persona | Primary needs |
|---|---|
| Finance Manager | Detect revenue leakage, reconcile records and investigate exceptions. |
| Project Manager | Monitor engagement costs, budgets and profitability risks. |
| CFO / Head of Finance | Understand financial performance, exposure and unresolved risks. |

## 4. Core Product Capabilities

### 4.1 Financial Data Integration and Integrity
- Connect Jira, Tempo and accounting platforms.
- Retrieve projects, worklogs, timesheet approvals, contracts, invoices, invoice lines, expenses and payments.
- Normalize records into a common financial data model.
- Associate clients, contracts, projects and financial records using consistent identifiers.
- Identify missing, inconsistent and duplicated information.
- Preserve source references, synchronization history and record changes.

### 4.2 Revenue Assurance
- Compare approved billable work against invoiced work.
- Identify potential unbilled hours and expenses.
- Compare contractual billing rates against invoice rates.
- Identify completed milestones that may not have been invoiced.
- Identify work potentially outside approved contract scope.
- Calculate and report potential financial exposure.

### 4.3 Financial Reconciliation
- Reconcile worklogs against invoice lines.
- Reconcile approved expenses against accounting records.
- Reconcile invoices against payments.
- Support exact, reference-based, partial and one-to-many matching.
- Account for timing differences, duplicate records, currency differences and unmatched transactions.
- Classify discrepancies and retain supporting evidence.
- Track investigation and resolution status.

### 4.4 Project Financial Intelligence
- Compare actual costs against project budgets.
- Analyze revenue, labour costs and non-labour costs.
- Calculate profitability and gross margin where required financial data is available.
- Identify declining project margins and their cost drivers.
- Compare financial performance across clients and engagements.
- Provide cost-to-complete and profitability forecasting in later releases.

### 4.5 AI Financial Investigation
Provide a Rovo-powered Finance Intelligence Agent that allows users to:
- Ask natural-language questions about financial performance.
- Identify projects with potential unbilled revenue.
- Investigate reconciliation exceptions.
- Explain financial variances using supporting records.
- Identify recurring financial issues.
- Recommend corrective actions.
- Generate evidence-backed investigation summaries and reports.

AI must explain results from verified financial data. It must not independently calculate accounting balances, invent evidence or make accounting decisions.

### 4.6 Financial Workflow and Resolution
- Create Jira investigation issues from financial exceptions.
- Assign investigations to finance or project personnel.
- Track ownership, status and resolution time.
- Maintain an auditable history of investigation activities.
- Generate management reports for resolved and unresolved exceptions.
- Require human approval for consequential financial actions.

### 4.7 Organizational Context and Relationship Intelligence

Integrate Atlassian Teamwork Graph as a context and relationship layer to enrich financial investigations.

Capabilities:
- Discover relationships between financial exceptions, Jira projects, issues, teams and users.
- Identify relevant project managers, consultants and teams associated with financial discrepancies.
- Retrieve related Confluence documentation and project decisions.
- Enrich Rovo investigations with relevant operational context.
- Support natural-language exploration of relationships between financial issues and project activities.
- Explore making financial investigation objects discoverable through Atlassian's connected knowledge experiences.

Teamwork Graph must not be the primary financial database or calculation engine. Financial records, reconciliation results and exposure calculations remain in the product's own data layer.

## 5. Initial Integrations

| Integration | Data required |
|---|---|
| Jira Cloud | Projects, issues, worklogs, users and project metadata. |
| Tempo Cloud | Timesheets, work attributes, approval periods and relevant financial information. |
| Accounting platform | Customers, invoices, invoice lines, expenses, payments and credit notes. |
| Teamwork Graph | Relationships and context across supported Atlassian and connected objects. |

**Accounting integration:** Initially select one platform based on pilot-customer demand: QuickBooks Online, Xero or NetSuite.

All source-system integrations should use modular connectors so additional platforms can be introduced without rewriting the financial intelligence engine.

Initial accounting integration is read-only.

## 6. MVP Scope

The first release will focus on three connected capabilities:

1. **Worklog-to-invoice reconciliation:** Compare billable work recorded in Jira/Tempo with accounting invoice lines.
2. **Revenue leakage detection:** Identify and quantify potential unbilled work, rate discrepancies and other billing exceptions.
3. **AI financial investigation:** Allow finance managers to investigate discrepancies, understand supporting evidence and create Jira investigation issues.

The MVP must include:
- Jira, Tempo and one accounting integration.
- Historical and incremental data synchronization.
- Common financial data model.
- Exception detection and classification.
- Evidence-backed exception records.
- Financial dashboard.
- Rovo Finance Intelligence Agent.
- Jira investigation creation and resolution tracking.

Teamwork Graph should be designed for in the architecture but its advanced integration is not a prerequisite for core MVP functionality.

## 7. Product Architecture

![Architecture](../images/AtFinContext_Architecture.png)

**Architecture notes**

These notes take priority where they differ from the diagram.

1. Running calculations: A completed sync, simulated data load or dashboard "Recalculate" request runs the financial engine and saves the results. Detection does not depend on Rovo.
2. Reading results: The dashboard and exception screens read saved results from Forge SQL through backend functions. Rovo mainly reads these results too. Any recalculation it requests uses the same service as the dashboard, and it never supplies calculated amounts.
3. Contract terms: Terms entered manually, imported or extracted by AI start as drafts. A person must review and approve them. The engine uses only approved, versioned rules saved in the database, with their source, approver and effective date. This replaces any direct path from the rules module to the engine.
4. Simulated data: A sample adapter sits beside the live connectors and uses the same data format and processing steps. Simulated records are clearly labelled and kept separate from live data.
5. Jira access: The app accesses Jira through Forge's Atlassian APIs, separately from sign-in to external services.
6. Creating issues from Rovo: A Rovo action may create a Jira investigation issue only after the user confirms it.
7. Diagram scope: The diagram shows the intended product. Showing a component doesn't mean it has been built.

**Experience layer**
- Forge Custom UI dashboard and investigation workspace.
- Rovo Finance Intelligence Agent.

**Application and orchestration layer**
- Forge Functions and resolvers.
- Rovo actions.
- Authentication, authorization and workflow orchestration.

**Financial intelligence layer**
- Reconciliation engine.
- Revenue assurance engine.
- Financial analysis engine.
- Investigation and evidence engine.

**Data integration layer**
- Jira, Tempo and accounting connectors.
- Normalization and identity mapping.
- Historical and incremental synchronization.

**Application data layer**
- Forge SQL for structured financial records, exceptions and investigations.
- Forge KVS for lightweight configuration.
- Source references, synchronization records and audit history.

**Organizational context layer**
- Teamwork Graph queries and relationship enrichment where supported.
- Connections between projects, users, teams, issues and documentation.
- Future custom connector to publish selected financial investigation objects into Teamwork Graph, subject to API availability and permissions.

**Resolution layer**
- Jira investigations.
- JSM workflows where applicable.
- Confluence investigation and management reports.

Financial calculations and reconciliation must be deterministic and independent of the AI and Teamwork Graph layers. Rovo consumes structured financial results and relevant organizational context to coordinate investigations.

## 8. Core Data Entities

- Client
- Engagement
- Contract
- Contract Rate
- Worklog
- Timesheet Approval
- Invoice
- Invoice Line
- Expense
- Payment
- Reconciliation Exception
- Investigation
- Synchronization Record
- Audit Event

Every financial record must preserve its source-system identifier, relevant currency, dates and provenance.

Teamwork Graph relationships should enrich these entities without replacing their authoritative records in the application database.

## 9. Non-functional Requirements

- **Multi-tenancy:** Strict isolation of customer data.
- **Security:** Secure credential management and permission-aware access.
- **Auditability:** Trace every exception to its source records and calculation.
- **Data integrity:** Idempotent synchronization, duplicate prevention and error recovery.
- **Financial correctness:** Currency-aware calculations, effective-dated rates and explicit treatment of timing differences.
- **Scalability:** Background processing and incremental synchronization.
- **Human oversight:** Approval required before financial records or accounting transactions are changed.
- **Data governance:** Defined retention, deletion and data minimization policies.
- **Graph permissions:** Respect source permissions when retrieving and presenting Teamwork Graph context.
- **Resilience:** Core financial functionality must continue operating when Teamwork Graph is unavailable.

## 10. Success Metrics

| Metric | Purpose |
|---|---|
| Potential unbilled revenue detected | Measure financial exposure identified. |
| Confirmed discrepancy rate | Measure detection quality. |
| False-positive rate | Measure exception accuracy. |
| Average investigation time | Measure operational efficiency. |
| Exception resolution rate | Measure successful remediation. |
| Financial data completeness | Measure integration quality. |
| Investigation context coverage | Measure how often relevant organizational context enriches investigations. |

## 11. Future Enhancements

- Expense-to-accounting reconciliation.
- Invoice-to-payment reconciliation and cash application.
- Advanced project profitability analysis.
- Budget creation and monitoring.
- Cost-to-complete and profitability forecasting.
- Additional accounting and CRM integrations.
- Advanced financial reporting and recurring anomaly detection.
- Optional data warehouse integration.
- Teamwork Graph custom connector for publishing financial exceptions, investigations and project financial summaries.
- Broader Rovo and Atlassian Search discovery of financial intelligence.

## 12. Implementation Roadmap

| Phase | Timeline | Deliverable |
|---|---|---|
| 1. Foundation | Tentative | Forge application, tenant model, security and dashboard shell. |
| 2. Integrations | Tentative | Jira, Tempo and accounting data synchronization. |
| 3. Financial engine | Tentative | Reconciliation, revenue assurance and exception management. |
| 4. AI integration | Tentative | Rovo agent, investigation actions and Jira issue creation. |
| 5. Validation | Tentative | End-to-end workflows, security and pilot testing. |
| 6. Marketplace readiness | Tentative | Documentation, onboarding and Marketplace release candidate. |

**Teamwork Graph adoption:**
- Initial stage: Use supported graph capabilities to enrich Rovo investigations with project, people, issue and documentation context.
- Later stage: Explore publishing selected financial objects through a custom Teamwork Graph connector, subject to API capabilities, permissions and platform constraints.

**Product positioning:** An AI-powered financial intelligence and assurance platform for consulting firms that connects project delivery and financial systems to detect revenue leakage, reconcile financial records and resolve financial discrepancies, enriched by the organizational context of Atlassian Teamwork Graph.