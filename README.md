# Orchid River – B2B Wholesale Inquiry Automation

An n8n workflow that automates wholesale lead capture and follow-up for a perfume and cosmetics distributor.

## Overview

This workflow collects B2B enquiries through an n8n form, standardizes the submitted data, assigns a lead priority, stores the lead, and sends notifications.

## Workflow screenshot

![Orchid River n8n workflow overview](workflow-overview.png)

```text
Wholesale Inquiry Form
        |
        v
Clean and Score Lead
        |
        +--------------------+---------------------+
        |                    |                     |
        v                    v                     v
Save Lead to          Auto-reply to          Alert Sales Team
Data Table            Buyer                  by Email
```

## Key features

- **B2B inquiry form:** captures company name, contact person, business email, phone/WhatsApp, country, business type, products of interest, expected monthly order value, and an optional message.
- **Data normalization:** trims text fields and converts email addresses to lowercase.
- **Lead scoring:** classifies leads as Hot, Warm, or Cold using the submitted monthly order range and business type.
- **Lead storage:** saves standardized lead details and metadata to an n8n Data Table.
- **Buyer confirmation:** sends an acknowledgement email describing the next steps.
- **Sales notification:** emails the sales team with lead details and a priority-based follow-up message.

## Lead scoring logic

| Priority | Rule |
|---|---|
| Hot | Monthly order value is AED 25,000–100,000 or Over AED 100,000, **or** business type is Distributor / Wholesaler |
| Warm | Monthly order value is AED 5,000–25,000, unless the Hot rule applies |
| Cold | Other monthly order values |

## Tech stack

- n8n workflow automation
- n8n Form Trigger
- Set / data transformation node
- n8n Data Tables
- Gmail integration

## Setup

1. Import `orchid-river-b2b-wholesale-inquiry.json` into your n8n instance.
2. Configure the **Wholesale Inquiry Form** node and publish the form.
3. Create or select an n8n Data Table with the lead columns used by the workflow.
4. Open **Save Lead to Data Table** and select your own Data Table.
5. Connect your own Gmail account to both Gmail nodes.
6. In **Alert Sales Team**, replace `YOUR_EMAIL@example.com` with your own notification email.
7. Test the workflow with sample enquiries before activating it.

> The JSON export has been sanitized for public sharing. Gmail credential references, webhook IDs, instance metadata, and account-specific identifiers were removed. You must reconnect credentials and select your own Data Table after importing.

## Repository contents

- `orchid-river-b2b-wholesale-inquiry.json` – sanitized n8n workflow export.

## Notes

This repository documents an automation workflow. It does not include real customer data, Gmail credentials, or a live webhook endpoint.
