# Security notes

Before publishing an n8n workflow:

- Remove credential objects and tokens.
- Remove webhook IDs and instance-specific metadata.
- Replace personal email addresses with placeholders.
- Remove or replace internal Data Table IDs.
- Never include real customer submissions or execution data.

This repository's workflow JSON has had those account-specific references removed or replaced with setup placeholders. Reconnect services in your own n8n instance after import.
