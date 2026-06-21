# 📖 Start Here: B2B Lead List Builder

Welcome to the **B2B Lead List Builder** by **Moorish Dev**. This guide will get you from duplication to your first lead logged in under 60 seconds.

---

## ⚡ Quick Start (60 Seconds)

1. **Duplicate this template** → Click `Duplicate` in the top-right corner of this Notion page.
2. **Open `[DB] Backend`** → This hidden sub-page contains your master Leads database. Do not delete it.
3. **Add your first lead** → Click "➕ New Lead" button on the dashboard, or open the Linked View and click `+ New`.
4. **Set the Status** → Move leads through the pipeline: `New` → `Contacted` → `In Conversation` → `Proposal Sent` → `Closed`.

---

## 🏗️ Architecture Overview

This template uses the **Vault Method**:

| Location | What's Here |
| --- | --- |
| **Main Dashboard** | Linked View of your leads + navigation + buttons |
| **`[DB] Backend`** | The raw Leads database (keep this hidden) |

> ⚠️ **Do not move the database out of `[DB] Backend`.** The Linked View on the dashboard will break.

---

## ✍️ Manual Setup Steps (Required)

The following steps could not be automated via the Notion API and must be completed manually:

### Step 1: Convert the Lead Score to a Formula
1. Open the `[DB] Backend` sub-page.
2. Click on the `Lead Score` column header → **Edit Property**.
3. Change the property type from `Text` to `Formula`.
4. Paste the following formula:
```javascript
ifs(
  prop("Company Size") == "Enterprise (500+)", "🔥 Hot",
  prop("Company Size") == "Mid-Market (51-500)", "⚡ Warm",
  prop("Company Size") == "SMB (2-50)", "🌱 Nurture",
  "🧊 Cold"
)
```

### Step 2: Set Up the Kanban Pipeline View
1. On the dashboard's Linked View, click `+ Add a view`.
2. Choose `Board`.
3. Group by `Status`.
4. Name this view `📊 Pipeline`.

### Step 3: Create the Button Block
1. On the main dashboard, type `/button`.
2. Label it `➕ New Lead`.
3. Configure the action to **Add a page in** `[DB] Backend: Leads` with today's date auto-filled.

---

## 🎨 Customization Tips

- **Add your own industries** to the `Industry` select property to match your niche.
- **Add a `Notes` sub-page template** to each lead for structured meeting notes.
- **Upgrade Tip:** Want automated lead scraping from Google Maps directly into this Notion database? Check out the **LeadFlow Engine** (link in the footer).

---

## 📬 Support & Community

Built by **Moorish Dev**. If you found this template useful, share it with a fellow freelancer or sales rep.

*Last Updated: June 2026*
