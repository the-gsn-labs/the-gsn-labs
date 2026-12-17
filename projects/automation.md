# Customer Success Automation Lab

## Renewal triage workflow
A portable n8n workflow using synthetic data. Import renewal-triage.json into n8n and execute manually.

The workflow creates fictional account records, calculates priority using renewal proximity and adoption, and returns recommended internal actions. It does not send email or access a CRM.

## Production design
Replace the sample input with an authorized CRM connector, add schema validation and deduplication, then route high-priority records to an internal review queue. Require human approval before external communications.

## Acceptance criteria
- Renewal within 30 days and adoption below 60%: urgent.
- Renewal within 60 days or adoption below 60%: review.
- Otherwise: routine.
- No external side effects in the demo.

## Status
Importable workflow definition; not yet executed in an n8n instance.
