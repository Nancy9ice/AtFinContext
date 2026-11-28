# Proposal

## Why

Consulting finance teams compare delivery records with accounting records by hand, so logged work can go unbilled without anyone noticing. This change delivers one complete path for the Codegeist hackathon: find a potential billing gap across Jira and accounting data, show the evidence, explain it with Rovo, and open a Jira investigation.

## What Changes

This is the first release, built by one person who is new to Forge. It covers time-and-materials billing in a single currency.

**Core**
- Read Jira worklogs, and import invoices and invoice lines, read-only, from a QuickBooks Online sandbox when the user clicks **Sync**.
- Provide a simulate action for users without external accounts, including sample worklogs and rates. It uses the same data format and processing steps as live data. Simulated records are labelled and never matched with live ones.
- Map Jira projects and accounting customers to engagements.
- Manage contracts in the app: contract records linked to a client and engagement, with start and end dates and a link to the signed document. Users enter rates by role manually.
- A person approves billing terms before use. An amendment starts as a draft and, once approved, creates a new version while earlier versions are kept. Only approved, versioned rules are used in calculations. Simulated data includes sample contracts.
- Detect potential unbilled hours and calculate their value, with traceable evidence. Calculations are deterministic, run without Rovo or Teamwork Graph, and start after a sync, a simulated load or a **Recalculate** request. Invoice lines that cannot be matched reliably are reported as unmatched.
- Show saved findings and evidence on a simple screen.
- Add a Rovo agent that explains saved findings and creates a Jira investigation issue only after the user confirms. It never calculates or supplies amounts.

**Planned after core**
- Show people and documents connected to a finding through Teamwork Graph. Possible explanations are labelled as such.

**If time allows**
- Detect differences between approved rates and invoiced rates.
- Have Rovo suggest a short next step for a saved finding, clearly labelled as AI advice. A suggestion cannot change records or amounts, and must be tested before release.

**Out of scope:** Tempo; CRM or contract system connections; contract upload and AI extraction; contract signing, renewal reminders, clause tracking and contract writing; scheduled, webhook or incremental sync and full history handling; CSV import; fixed-fee and retainer billing; currency conversion; timesheet approvals; expenses, payments and credit notes; milestone and contract scope checks; profitability analysis; management reports; JSM, Confluence report and notification outputs; and any write to accounting records. Also out of scope:
- General Rovo questions about financial performance. Rovo is limited to saved billing findings.
- Identifying recurring financial issues.
- Comprehensive checks for missing, inconsistent or duplicated source data. Duplicate import prevention, sync failure reporting and unmatched invoice line reporting remain in scope.
- Assigning and tracking investigations inside the app, including its own history of investigation activity. Assignment and status are managed in Jira.

How far partial and one-to-many matching go will be decided in design.

**Replaces parts of the MVP for this release.** Where this proposal differs from the MVP in `openspec/product-context.md`, this proposal applies:
- Tempo is not required.
- Syncing when the user clicks **Sync** replaces historical and incremental synchronization.
- A simple findings screen replaces the fuller financial dashboard.
- Rate mismatch detection is optional.
- Resolution tracking is limited to linking each finding to its Jira issue, where status is managed.
- Findings describe **logged** billable work, not approved billable work, because no approval data is included.

The product document is not edited by this change.

## Capabilities

### New Capabilities
- `billing-data-ingestion`: live and simulated source data, normalization, engagement mapping, duplicate prevention, source references and data separation.
- `contract-management`: contract records, client and engagement links, contract dates, signed document links and amendment history.
- `billing-rules`: entry, approval and versioning of billing terms, including rates by role, source contract or amendment, approver and effective date.
- `billing-exception-detection`: deterministic matching, unbilled hours, unmatched lines, valuation and evidence. Rate mismatch, if built, belongs here.
- `exception-review`: viewing saved findings and evidence, and requesting recalculation.
- `finance-investigation`: Rovo explanations and confirmed creation of linked Jira issues. Next-step suggestions, if built, belong here.
- `investigation-context` (planned after core): Teamwork Graph context for a finding. If it is not built, remove it from this change before archiving.

### Modified Capabilities

None. There are no existing specs.

## Impact

- **Code:** new Forge app. There is no existing application code.
- **Architecture:** uses Forge UI and functions, Forge SQL for records, Forge KVS for configuration, and Rovo actions. Teamwork Graph only adds context and is never needed for calculations.
- **External systems:** Jira through Forge's Atlassian APIs, and the QuickBooks Online API with its own sign-in.
- **Security:** each customer's data must stay isolated. Access to financial and contract data, including document links, must be restricted on screens and through Rovo. The app stores a link, not the document. The system hosting the document controls access to the file itself.
- **Submission:** a test install link, a public YouTube demo under five minutes, and a Marketplace review link. The organizers told the project owner that Marketplace approval is not required. The listing and demo must describe only what works.

### Dependencies
- Forge developer access, and a test Jira site with Rovo available.
- An Intuit developer account and QuickBooks sandbox.
- Marketplace publisher setup and required paperwork, such as a privacy policy and security questionnaire.
- Teamwork Graph access, for the planned context feature only.

### Risks and checks

| Risk | Response |
|---|---|
| Forge is new to the builder, and weekly time is unknown | By December 1, install a test app and check Rovo actions, Forge SQL and worklog access. Use the checkpoints below. |
| QuickBooks sign-in or invoice retrieval fails in Forge | Test by December 1. Build the engine with simulated data meanwhile. If December 7 is missed, reassess the live connection. Never describe an unverified connection as working. |
| Invoice lines do not identify worklogs, roles or service periods | Compare totals where the data supports it, report the rest as unmatched, and settle the matching level in design. |
| Contract management adds screens, data rules and tests to the core | Keep it to the listed features. It takes priority over planned and optional features. |
| An amendment takes effect partway through a billing period, or contract dates and rules conflict | Define effective-date and conflict rules in the specs. |
| Billed-late work appears unbilled | Describe findings as potential, and show the period compared. |
| Jira does not supply billing roles or say which hours are billable | Define both rules in the specs and design. |
| Real QuickBooks companies need Intuit production access (not yet verified) | Check the requirements before listing the connection as available to customers. |
| External calls, credential handling or extra Atlassian products may affect Marketplace eligibility, review or pricing (not yet verified) | Check official documentation before design is final. |
| Teamwork Graph does not return useful context | Test by December 1. Core work continues without it. |
| Contest rules and dates have not been verified on the official page | Check them in a browser. Submit by December 20; search results report an official deadline of December 22, 12:00 PM PT. |

### Checkpoints
- **December 7:** one billing gap works with Jira-format worklogs and simulated invoices. If not, drop all optional and planned features.
- **December 12:** contract management, live import, Rovo and Jira issue creation work, and the app is ready to submit for Marketplace review. If not, finish the hackathon entry first, then check whether a review link is still possible.
- **December 16:** feature freeze.

### Acceptance criteria

The core release is complete when:
1. On a clean test site, a user can load simulated data without any external account and see exactly the known billing gaps, with expected hours and amounts, and no false findings for fully billed work.
2. A real QuickBooks sandbox invoice, compared with live Jira worklogs, produces the expected result.
3. Each finding traces to its worklogs, invoice lines, approved rule version and calculation. Each valued finding also traces to the contract or amendment that supplied its rate. Later source, contract or rule changes do not erase what was used.
4. Draft rules and draft amendments never affect results. A finding without an applicable approved rate shows no invented amount.
5. Repeating a sync or simulated load creates no duplicate records or findings.
6. Live and simulated data are never combined, and simulated results are clearly labelled.
7. A failed or partial sync is reported and is not presented as complete results.
8. Detection and review work without Rovo or Teamwork Graph.
9. Rovo's figures match the saved findings, and no Jira issue is created without confirmation. The issue is linked to its finding.
10. Tests show that unauthorized users cannot access financial or contract data, including through Rovo, and that customer data stays isolated.
11. A user can create a contract for a client and engagement with its dates, document link and rates by role, then approve its terms. Approving an amendment creates a new version and keeps the earlier one.

Planned and optional features do not block completion.
