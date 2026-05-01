# Invoice Workflow Automation with Zapier and Claude

This project demonstrates an AI-powered invoice processing agent for Accounts Payable teams. The agent automates the repetitive work of reading invoice emails, extracting PDF data, validating it against internal records, flagging exceptions, and updating downstream tools.

The goal is simple:

**Before:** a human manually checks every invoice.  
**After:** the AI agent handles most invoices automatically, while humans review exceptions.

## Core Idea

Companies receive invoices from vendors every day. Instead of handling every step manually, this project uses Claude Code, Zapier MCP, Gmail, Slack, QuickBooks, and SQLite to create an AI agent that can:

- Read invoice emails from Gmail.
- Extract invoice data from PDF attachments.
- Compare invoices against vendor and purchase order records.
- Validate business rules such as PO match, amount tolerance, and bank account match.
- Approve, reject, or flag invoices for review.
- Send Slack and email alerts.
- Post approved invoices to QuickBooks.
- Store invoice history and audit logs in SQLite.

In one line:

**AI agent = Email reader + PDF parser + validator + decision maker + automation system.**

## Real-World Scenario

A business works with vendors such as:

- ACME Office Supplies
- Cleaning services
- Other approved vendors

Invoices normally arrive by email as PDF attachments. A person in Accounts Payable has to open each email, inspect the PDF, compare the data with internal records, and decide what to do next.

## Manual Invoice Workflow

### 1. Vendor Onboarding

The company stores vendor details in a vendor master table:

- Vendor name
- Address or contact details
- Bank account
- Email
- Status

This project stores vendor records in the SQLite `vendors` table.

### 2. Purchase Order Creation

The company creates a purchase order before work is billed. A PO includes:

- PO number
- Approved amount
- Vendor ID
- Status

This project stores purchase orders in the SQLite `purchase_orders` table.

### 3. Vendor Sends Invoice

The vendor sends an invoice PDF by email. The invoice usually contains:

- Vendor name
- Invoice number
- PO number
- Invoice amount
- Currency
- Bank account details

### 4. Accounts Payable Verification

The invoice must be checked against company records:

- Is this a valid vendor?
- Does the invoice match an approved PO?
- Is the amount within the allowed variation?
- Does the bank account match the vendor master record?
- Does the email or invoice text look suspicious?

### 5. Decision

If everything is correct:

- Approve the invoice.
- Post the bill to QuickBooks.
- Store the action in the audit log.

If something is wrong:

- Reject or flag the invoice.
- Send alerts to the finance team.
- Keep the issue visible for investigation.

## Problem With the Manual Process

Manual invoice processing is:

- Time-consuming
- Repetitive
- Error-prone
- Hard to scale
- Risky when fraud indicators are missed

The AI agent reduces this workload by handling normal invoices automatically and surfacing only the cases that need human judgment.

## Solution: AI Invoice Agent

The agent performs the workflow conversationally from Claude Code or Claude Desktop Code mode. There is no separate backend application in this project.

The system can:

1. Read Gmail messages through Zapier MCP.
2. Find invoice emails with PDF attachments.
3. Extract structured invoice data from PDFs.
4. Query local SQLite records through a custom MCP server.
5. Validate invoice data against vendor and PO rules.
6. Classify invoices as approved, rejected, pending, or flagged.
7. Send Slack and email alerts through Zapier MCP.
8. Create bills in QuickBooks through Zapier MCP.
9. Store all invoice actions and status changes in audit logs.

## Why Zapier MCP Is Used

Claude built-in connectors can be useful, but they may not expose every action needed for this workflow. For example:

- Gmail connector access can be limited for PDF content handling.
- QuickBooks connector support may not include every bill creation action needed.

Zapier MCP is used because it provides access to thousands of integrations through one connected tool layer, including:

- Gmail
- Slack
- QuickBooks
- Google Sheets
- Many other business apps

![Searching for the Zapier connector in Claude](docs/images/01-zapier-connector-search.png)

Benefits:

- More available actions than many direct connectors.
- No custom OAuth or refresh token management.
- Less custom API code.
- Production-proven integration platform.

The alternative is to build a custom MCP server for every external API, which means writing API code, handling authentication, managing token expiry, and maintaining integrations yourself.

![Authorizing Claude to access Zapier MCP](docs/images/02-zapier-mcp-authorization.png)

![Zapier MCP tools configured for QuickBooks, Gmail, and Slack](docs/images/03-zapier-mcp-tools.png)

![Zapier connector permissions in Claude](docs/images/04-zapier-connector-permissions.png)

## Project Architecture

This project has **no backend service**. Everything runs from Claude Code or Claude Desktop Code mode using:

- Skills for operational rules and workflow instructions.
- A local SQLite MCP server for persistence.
- Zapier MCP connector for external actions.
- SQLite database tables for vendors, purchase orders, invoices, and audit logs.

Architecture flow:

1. Claude is the UI and orchestrator.
2. Skill instructions define the business rules.
3. SQLite MCP server stores invoices, vendor master records, purchase orders, and audit logs.
4. Zapier MCP performs Gmail, Slack, QuickBooks, and Google Sheets actions.

![SQLite MCP server implementation in the project](docs/images/06-sqlite-mcp-server-code.png)

![Listing configured MCP servers from the connected folder](docs/images/07-list-mcp-servers.png)

## Folder Map

- `.claude/skills/invoice-agent-desktop/skill.md` - expected skill file for core rules and workflow instructions.
- `mcp/sqlite_store_server.py` - local SQLite MCP server.
- `storage/schema.sql` - SQLite database schema.
- `scripts/init_storage.py` - initialize or reset local database storage.
- `.mcp.json` - MCP server registration, if configured locally.
- `seed_data.json` - vendor and purchase order seed source.
- `sample_invoices/` - sample invoice PDFs for testing.
- `storage/invoice_agent.db` - generated local SQLite database.

## Database Design

The local database is the source of truth for internal invoice processing state.

![Local SQLite database tables and vendor master records](docs/images/05-sqlite-database-tables.png)

### 1. Vendors

Stored in the `vendors` table:

- Vendor external ID
- Vendor name
- Aliases
- Email
- Bank account
- Status

### 2. Purchase Orders

Stored in the `purchase_orders` table:

- PO number
- Vendor external ID
- Status
- Approved amount
- Line items

### 3. Invoices

Stored in the `invoices` table:

- Source and source reference
- Filename
- Vendor name
- Invoice number
- PO number
- Currency
- Subtotal, tax, and total
- Bank account
- Status
- Flags
- Notes

### 4. Audit Logs

Stored in the `audit_logs` table:

- Invoice ID
- Action
- Actor
- Details
- Timestamp

Every important action should be logged, including invoice processing, status changes, alerts, QuickBooks posting, and report generation.

## Invoice Status Flow

The SQLite MCP server enforces guarded transitions:

- `INGESTED` -> `FLAGGED` or `READY_FOR_APPROVAL`
- `FLAGGED` -> `APPROVED` or `REJECTED`
- `READY_FOR_APPROVAL` -> `APPROVED` or `REJECTED`
- `APPROVED` -> `POSTED` or `POST_FAILED`
- `POST_FAILED` -> `APPROVED` or `POSTED`
- `REJECTED` is final
- `POSTED` is final

## Business Validation Rules

The AI agent should validate each invoice with these rules:

- Vendor must exist in the vendor master records.
- Vendor status must allow processing.
- PO number must exist and belong to the vendor.
- Invoice amount must be within the allowed tolerance of the PO amount.
- Default allowed variation is **plus or minus 5%**.
- Bank account must match the vendor master record.
- Suspicious wording, urgent payment pressure, misspellings, or unusual payment instructions should be flagged.
- Duplicate invoice numbers or repeated PDFs should be flagged.

Example exception cases:

- Approved PO amount is `$18,500`, but invoice total is `$22,137`: flag because it is more than 5%.
- Invoice says "Please pay ASAP" with suspicious wording: flag for fraud review.
- Invoice bank account does not match vendor master data: flag as high risk.

## Skill-Driven AI Behavior

The `skill.md` file is important because it tells the AI how to behave for this company-specific workflow.

The skill should define:

- Database is the source of truth.
- All actions must be saved in audit logs.
- Status transitions must be respected.
- Amount tolerance is plus or minus 5%.
- Vendor, PO, and bank details must be verified.
- Slack, email, QuickBooks, and report workflows must follow company rules.

Without the skill instructions, the AI may miss company-specific requirements or make decisions inconsistently.

## Processing Workflow

Typical invoice processing flow:

1. Get recent Gmail messages through Zapier MCP.
2. Filter for invoice-related emails with PDF attachments.
3. Fetch or extract PDF content.
4. Extract invoice fields:
   - Vendor
   - Invoice number
   - PO number
   - Amount
   - Currency
   - Bank account
5. Save the invoice to SQLite.
6. Compare against vendor and purchase order tables.
7. Apply validation rules.
8. Classify the invoice:
   - `READY_FOR_APPROVAL`
   - `FLAGGED`
   - `REJECTED`
   - `APPROVED`
   - `POSTED`
9. Send alerts or post to QuickBooks as needed.
10. Write audit logs for every action.

![Finding invoice emails from Gmail through Zapier MCP](docs/images/08-gmail-find-invoices.png)

![Fetching PDF attachments and extracting invoice data](docs/images/09-pdf-extraction-progress.png)

![Invoice extraction summary after PDFs are processed](docs/images/10-invoice-extraction-summary.png)

## Actions Performed

### Slack Alert

When an invoice is flagged, the agent can send a Slack alert such as:

```text
Invoice 4 has a bank mismatch and needs review.
```

![Sending a Slack alert through Zapier MCP](docs/images/11-send-slack-alert-command.png)

![Slack finance alert for a flagged invoice](docs/images/12-slack-finance-alert.png)

### Approve Invoice

Example command:

```text
Approve invoice 2 with note Verified.
```

The agent updates SQLite through the MCP server and writes an audit log entry.

### Post to QuickBooks

Example command:

```text
Post invoice 2 to QuickBooks.
```

Zapier MCP creates the bill in QuickBooks and the agent records the result.

![Approved bills posted in QuickBooks](docs/images/13-quickbooks-bills.png)

### Email Alert

The agent can draft or send an email explaining an invoice issue, such as a bank mismatch, PO mismatch, suspicious wording, or amount variance.

### Monthly Report

Example command:

```text
Generate month-end summary for 2026-04.
```

The agent summarizes:

- Total invoices
- Approved invoices
- Rejected invoices
- Pending invoices
- Flagged invoices
- Total payables

The summary can be shared through Slack or email.

## One-Time Setup

### 1. Install Python

Make sure Python 3.11 or higher is installed.

### 2. Install Python Dependencies

```powershell
pip install mcp pdfplumber pypdf
```

### 3. Initialize Local SQLite Storage

```powershell
python scripts/init_storage.py
```

This creates:

- `storage/invoice_agent.db`

### 4. Load MCP Server in Claude

If `.mcp.json` is configured for this project, restart Claude Desktop after opening this folder so the SQLite MCP tools load.

The expected local MCP server name is:

- `sqlite_store`

### 5. Configure Zapier MCP

Connect Zapier MCP and configure actions for:

- Gmail
- Slack
- QuickBooks
- Google Sheets, if reporting exports are needed

QuickBooks posting, Slack notifications, Gmail actions, and Sheets updates are executed through Zapier MCP tools.

## Desktop-Only Execution Flow

1. Open Claude Desktop or Claude Code.
2. Select this project folder.
3. Use the invoice agent skill instructions.
4. Run the workflow conversationally:
   - Pull and process invoice emails.
   - Validate invoices against vendor and PO rules.
   - Classify invoices as `READY_FOR_APPROVAL` or `FLAGGED`.
   - Approve or reject invoices.
   - Post approved invoices to QuickBooks.
   - Write audit rows.
   - Generate and share reports.

## End-User Prompt Examples

Non-technical prompts:

- `Load my vendor and PO records.`
- `Get latest invoices from mail.`
- `Process the sample invoices.`
- `Show invoices waiting for review in a table.`
- `Approve invoice 2 with note Verified.`
- `Reject invoice 3 with note Duplicate.`
- `Post approved invoices to accounting.`
- `Generate month-end summary for 2026-04.`
- `Share month-end summary to Slack and email.`

## Connector Integrations

Use Zapier MCP for:

- Gmail invoice discovery and email actions.
- Slack alerts and summaries.
- QuickBooks bill creation.
- Google Sheets updates or exports.

No separate backend service is required.

## Single User Policy

- One operator only: `finance_admin`.
- The operator has full rights for ingestion, approval, posting, and reporting.
- Authorization and guardrails are defined in the skill and enforced by workflow prompts and MCP status transitions.

## Final Result

This system can:

- Read invoices from email.
- Extract data from PDFs.
- Validate invoices against business rules.
- Detect fraud risks and operational mismatches.
- Approve or reject invoices.
- Send alerts.
- Update accounting systems.
- Track every step in audit logs.

It is useful for small companies, large enterprises, and any business that handles recurring vendor invoices.
