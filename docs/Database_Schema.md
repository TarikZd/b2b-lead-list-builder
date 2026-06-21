# 🗄️ Database Schema: B2B Lead List Builder

This document provides a technical breakdown of the `[DB] Backend: B2B Leads` database.

## Primary Database: Leads

| Property Name | Type | Purpose |
| --- | --- | --- |
| **Name** | `Title` | Full name of the contact/lead. |
| **Company** | `Text` | Company or organization name. |
| **Role / Title** | `Text` | The lead's job title (e.g., "Head of Marketing"). |
| **Email** | `Email` | Primary contact email. |
| **LinkedIn** | `URL` | Link to the lead's LinkedIn profile. |
| **Website** | `URL` | Company website URL. |
| **Company Size** | `Select` | Options: `Solo`, `SMB (2-50)`, `Mid-Market (51-500)`, `Enterprise (500+)`. |
| **Industry** | `Select` | e.g., `SaaS`, `Agency`, `E-Commerce`, `Consulting`. |
| **Status** | `Select` | Pipeline stage: `New`, `Contacted`, `In Conversation`, `Proposal Sent`, `Closed Won`, `Closed Lost`. |
| **Source** | `Select` | How the lead was found: `Manual`, `Apify Scrape`, `Referral`, `Inbound`. |
| **Lead Score** | `Formula` | Auto-classifies lead temperature based on Company Size. |
| **Next Follow-Up** | `Date` | Scheduled date for the next touchpoint. |
| **Notes** | `Text` | Free-form notes on the lead's situation and needs. |
| **Date Added** | `Created Time` | Auto-set when the record is created. |

## Formula 2.0 Logic

### Lead Score
*Note: Due to Notion API limitations, this property may be generated as a Rich Text placeholder. The user must manually convert the property type to `Formula` and paste the following snippet:*

```javascript
ifs(
  prop("Company Size") == "Enterprise (500+)", "🔥 Hot",
  prop("Company Size") == "Mid-Market (51-500)", "⚡ Warm",
  prop("Company Size") == "SMB (2-50)", "🌱 Nurture",
  "🧊 Cold"
)
```

## Architectural Notes
- **Vault Method:** The `Leads` database resides in a hidden `[DB] Backend` sub-page. The main dashboard surfaces it exclusively via a **Linked View** to prevent accidental deletions.
- **Views:** The Linked View should be configured with three views: `All Leads` (Table), `Pipeline` (Board, grouped by Status), `Follow-Ups` (Calendar, by Next Follow-Up date).
