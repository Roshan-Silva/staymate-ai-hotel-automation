# Import Checklist

## n8n
- [ ] Import sanitized workflow JSON.
- [ ] Reconnect Gemini API credentials on chat model and embeddings nodes.
- [ ] Reconnect Google Sheets credentials on both Sheets tool nodes.
- [ ] Select your own StayMate Hotel Database spreadsheet in both Sheets nodes.
- [ ] Run the knowledge-ingestion branch to populate the in-memory vector store.
- [ ] Test room lookup, RAG retrieval, and booking-request creation.
- [ ] Review the Chat Trigger and only publish when ready.

## Make.com
- [ ] Import sanitized blueprint.
- [ ] Reconnect Google Sheets and Gmail accounts.
- [ ] Select your own spreadsheet and Booking_Requests tab.
- [ ] Replace the placeholder staff email with an address you control.
- [ ] Run once and verify the Gmail draft.
- [ ] Keep scheduling off until the scenario is fully reviewed.
