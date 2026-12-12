# StayMate AI – Hotel Guest Assistant & Booking Automation

A personal portfolio prototype demonstrating how an AI agent can support hotel guest enquiries and booking-request workflows by combining an LLM, retrieval-augmented generation (RAG), Google Sheets, and no-code automation.

> **Important:** StayMate Hotel is fictional. This repository is a demonstration project, not a production hotel reservation system. It does not make confirmed reservations, process payments, or verify live room availability.

## Project overview

StayMate AI provides a conversational interface for guest questions and booking requests. The AI agent can retrieve room information from Google Sheets, answer policy questions using a document-based RAG knowledge base, and append booking requests to a Google Sheets table. A separate Make.com scenario watches for new booking rows and creates a Gmail draft for staff review.

## Key features

- **Conversational AI assistant:** Handles common guest questions about hotel services, facilities, and booking procedures.
- **LLM integration:** Uses the Google Gemini API through an n8n chat model node.
- **RAG knowledge retrieval:** Uses Gemini embeddings and an n8n Simple Vector Store to retrieve relevant sections from the hotel knowledge document.
- **Room information lookup:** Reads room types, capacities, and sample nightly rates from Google Sheets.
- **Booking-request capture:** Collects guest and stay details, asks for confirmation, and appends a request with `Pending` status.
- **Conversation memory:** Uses n8n Simple Memory to retain recent turns within a chat session.
- **Staff notification workflow:** Make.com watches the booking sheet and creates a Gmail draft containing the booking details.

## Architecture

```mermaid
flowchart TD
    A[Guest chat] --> B[n8n Chat Trigger]
    B --> C[AI Agent]
    D[Gemini Chat Model] --> C
    E[Simple Memory] --> C
    F[Google Sheets: Get Room Information] --> C
    G[Google Sheets: Create Booking Request] --> C
    H[Hotel policy document] --> I[Default Data Loader]
    I --> J[Gemini Embeddings]
    J --> K[Simple Vector Store]
    K --> C
    G --> L[Google Sheets: Booking_Requests]
    L --> M[Make.com: Watch New Rows]
    M --> N[Gmail: Create Draft]
```

## Technology stack

- n8n Cloud – workflow orchestration and AI agent
- Google Gemini API – language model and text embeddings
- Google Sheets – sample room catalogue and booking-request storage
- n8n Simple Vector Store – prototype RAG retrieval
- Make.com – scheduled row monitoring and workflow automation
- Gmail – creates draft notifications for staff review

## Repository structure

```text
StayMate-AI/
├── README.md
├── .gitignore
├── workflows/
│   └── staymate-ai-n8n-workflow.sanitized.json
├── automation/
│   └── staymate-ai-make-blueprint.sanitized.json
├── knowledge-base/
│   └── staymate-hotel-knowledge-base.txt
├── sample-data/
│   ├── rooms.csv
│   ├── hotel-info.csv
│   └── booking-requests-template.csv
├── docs/
│   └── testing.md
└── screenshots/
    └── README.md
```

## Setup overview

### 1. Prepare Google Sheets

Create a spreadsheet named `StayMate Hotel Database` with these tabs:

**Rooms**

| Room_ID | Room_Type | Capacity | Price_Per_Night_LKR | Status |
|---|---|---:|---:|---|
| R101 | Deluxe Double | 2 | 15000 | Available |
| R102 | Standard Double | 2 | 12000 | Available |
| R201 | Family Room | 4 | 22000 | Available |
| R202 | Twin Room | 2 | 14000 | Available |

**Booking_Requests**

Use the header row from `sample-data/booking-requests-template.csv`.

**Hotel_Info**

Use the key/value pairs from `sample-data/hotel-info.csv`.

All data in this repository is fictional sample data.

### 2. Import the n8n workflow

1. Import `workflows/staymate-ai-n8n-workflow.sanitized.json` into your n8n instance.
2. Create your own Google Gemini API credential and select it on the Gemini Chat Model and Gemini Embeddings nodes.
3. Create your own Google Sheets OAuth credential and select it on both Google Sheets tool nodes.
4. Replace the `YOUR_GOOGLE_SHEET_ID` placeholder with your own spreadsheet selection/ID in the two Google Sheets nodes.
5. Review the Chat Trigger, AI Agent instructions, and tool descriptions.
6. Run the knowledge-ingestion branch to insert the hotel policy document into the Simple Vector Store.
7. Test the chat workflow before publishing or activating it.

The workflow export intentionally omits account credentials and private identifiers. Reconnect credentials after importing.

### 3. Import the Make.com blueprint

1. Create a new scenario in Make.com.
2. Import `automation/staymate-ai-make-blueprint.sanitized.json` using the scenario import/blueprint option.
3. Reconnect your own Google Sheets and Gmail accounts.
4. Select your own spreadsheet and `Booking_Requests` tab.
5. Replace `your-staff-email@example.com` with an email address you control for testing.
6. Review the email subject and dynamic field mappings.
7. Use **Run once** to test. Keep scheduling disabled until you have verified the scenario.

The Gmail module creates a **draft**, not a sent email. Review the draft manually before sending.

## Functional tests

See [`docs/testing.md`](docs/testing.md) for the test scenarios and observed results.

## Known limitations

This is a portfolio prototype and should not be used to manage real guest bookings.

- Room status is sample inventory data and is not date-specific. The prototype does not perform a reliable date-overlap availability check.
- Booking validation is primarily guided by the AI agent instructions. Production use would require deterministic validation in workflow logic.
- Booking requests are saved as `Pending`; staff approval and actual reservation confirmation are outside the prototype.
- The Simple Vector Store is in-memory and may lose its data when the n8n instance restarts. Re-run the ingestion workflow after a reset, or replace it with persistent vector storage for a production deployment.
- The Make.com scenario uses a scheduled Google Sheets row watcher, so notifications are not necessarily instant. The current blueprint uses a processing limit of two rows per cycle.
- The Gmail automation creates drafts for human review and does not automatically send messages.
- Error handling, duplicate-request prevention, authentication hardening, privacy controls, monitoring, and production-grade validation need further work.

## Security and privacy

- Never commit API keys, OAuth tokens, credentials, private spreadsheet IDs, personal email addresses, or real guest data.
- The included workflow and Make.com blueprint are sanitized templates. Reconnect your own credentials after importing.
- Use synthetic data for demos and testing.
- Review all workflow permissions before publishing or enabling scheduled execution.

## Project status

Core prototype workflows have been implemented and manually tested by the project author. Further work is required before any production use.

## Author

**Sachintha Silva**  
Software Engineering | AI & Workflow Automation

Add your preferred professional contact links here before publishing.
