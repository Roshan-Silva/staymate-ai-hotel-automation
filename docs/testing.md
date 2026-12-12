# StayMate AI – Test Notes

The following tests were reported as manually completed by the project author during prototype development. These are demonstration results using fictional hotel data, not independent QA certification.

## Guest information and FAQ tests

| Test | Expected behaviour | Observed result |
|---|---|---|
| Ask for check-in/check-out times | 2:00 PM / 11:00 AM | Passed |
| Ask about Wi-Fi | State complimentary Wi-Fi is available | Passed |
| Ask breakfast hours | 7:00 AM–10:00 AM | Passed |
| Ask cancellation policy | Free cancellation up to 48 hours before check-in; later cancellation charge is one night's rate | Passed |
| Ask whether pets are allowed | State pets are not permitted | Passed |
| Ask swimming pool closing time | 8:00 PM; children supervised by an adult | Passed |
| Ask about airport transfers | 24 hours' advance notice; charges require staff confirmation | Passed |

## Room information and booking tests

| Test | Expected behaviour | Observed result |
|---|---|---|
| Ask for room types and prices | Retrieve four room types, capacities and sample prices from Google Sheets | Passed |
| Request Deluxe Double for two guests | Collect booking details and ask for confirmation | Passed |
| Submit confirmed booking request | Append request to `Booking_Requests` with `Pending` status and generated request ID | Passed |
| Request Deluxe Double for six guests | Explain room capacity is two and suggest alternatives | Passed |
| Check-out date before check-in | Identify invalid date order and request corrected dates | Passed |
| Ask about unlisted gym and spa | Do not invent facilities; explain they are not listed | Passed |
| Ask for guaranteed date-specific availability | Explain staff verification is required | Passed |

## Make.com and Gmail test

| Test | Expected behaviour | Observed result |
|---|---|---|
| Watch booking rows | Read booking data from `Booking_Requests` | Passed |
| Create Gmail draft | Create a draft with dynamically mapped booking details | Passed |

## Important testing limitations

- Tests used fictional guest details and sample inventory.
- Date-specific availability and booking overlap logic have not been implemented.
- The prototype's AI-guided validation is not a substitute for deterministic server-side validation.
- The Gmail step creates a draft for human review; it does not send an email.
- Re-run RAG document ingestion if the in-memory vector store is cleared or the n8n instance restarts.
