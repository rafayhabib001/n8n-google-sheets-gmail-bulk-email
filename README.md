# n8n-google-sheets-gmail-bulk-email
# Bulk Email Workflow from Google Sheets using n8n

This n8n workflow reads employee data from a Google Sheet, sends personalised emails to each recipient via Gmail in batches, and finally sends a completion report to an admin email address.

## 🔄 Workflow Overview

1. **Manual Trigger** – Start the workflow manually.
2. **Google Sheets** – Fetch all rows from the specified sheet.
3. **Split In Batches** – Process rows in batches of 3 (to respect rate limits).
4. **Send Individual Email** – For each row, send an email using the `name` and `email` columns.
5. **Wait** – Pause between batches (webhook resume – adjust if needed).
6. **Summarize** – Collect all unique email addresses from the processed rows.
7. **Send Completion Report** – Notify the admin when all emails are sent.

## 📋 Prerequisites

- [n8n](https://n8n.io/) self‑hosted or cloud instance (version 0.200+)
- Google Sheets API enabled (OAuth2 credentials)
- Gmail API enabled (OAuth2 credentials)
- A Google Sheet with at least two columns: `name` and `email`

## ⚙️ Setup Instructions

### 1. Import the Workflow
- Copy the secure JSON provided above.
- In n8n, go to **Workflows** → **Import from JSON** and paste.

### 2. Configure Credentials
You need to create two credential entries in n8n:

- **Google Sheets Account**  
  Type: `Google Sheets OAuth2`  
  Use the same Gmail/Google account that has access to the spreadsheet.

- **Gmail Account**  
  Type: `Gmail OAuth2`  
  Use the same or a different Google account – it will be used to send emails.

After creating the credentials, replace the placeholders in the workflow:
- `YOUR_GOOGLE_SHEETS_CREDENTIAL_ID` → actual ID from n8n credentials.
- `YOUR_GMAIL_CREDENTIAL_ID` → actual ID from n8n credentials.

### 3. Adjust Workflow Parameters

| Node                  | Parameter          | Placeholder / Value                     | Action |
|-----------------------|--------------------|------------------------------------------|--------|
| Get row(s) in sheet   | `documentId`       | `YOUR_SPREADSHEET_ID`                   | Replace with the ID from your Google Sheet URL (`.../d/SPREADSHEET_ID/...`) |
|                       | `sheetName`        | `YOUR_SHEET_NAME`                       | Usually `Sheet1` or the actual name, optionally with `gid=` |
| Send individual email | `sendTo`           | `={{ $json.email }}`                    | No change – uses dynamic expression |
|                       | `subject` / `message` | Customise your email content          | Use `{{ $json.name }}` etc. |
| Send completion report| `sendTo`           | `YOUR_ADMIN_EMAIL@example.com`          | Set to your email address |

### 4. Batch Size & Rate Limiting
- `batchSize: 3` sends 3 emails then waits.
- Gmail has sending limits (e.g., 100 recipients per day for free accounts). Adjust the batch size and add a **Wait** node with a fixed delay if needed.  
  *Current `Wait` node uses webhook resume – change to “For Time” and set a duration (e.g., 10 seconds) for safer throttling.*

### 5. Run the Workflow
- Activate the workflow (toggle **Active**).
- Click **Execute Workflow** to start manually.
- Monitor the execution in n8n’s “Executions” panel.

## 🔐 Security Notes

- The JSON shared above contains **no real credentials, IDs, or email addresses**. All sensitive fields are placeholders.
- Store your Google Sheets and Gmail credentials securely inside n8n – never commit them to Git.
- If you commit this workflow to a public repository, always use the secure version and let users add their own credentials.

## 📝 Customisation Ideas

- Change the email template to HTML using `emailType: html`.
- Add attachments from a previous node (e.g., PDF invoices).
- Filter rows before sending by adding an **IF** node after the Google Sheets node.
- Replace `Wait` with a `Stop and Error` node if a sending fails.

## ❓ Troubleshooting

| Issue | Likely Fix |
|-------|-------------|
| “Invalid credentials” | Re‑authenticate OAuth2 for Google Sheets and Gmail. |
| No emails sent | Verify column names in the sheet are exactly `name` and `email` (case‑sensitive). |
| Workflow stops after first batch | Change the `Wait` node from “Webhook” to “For Time” (e.g., 10 seconds). |
| Gmail rate limit | Reduce `batchSize` or increase wait time between batches. |

## 🚀 Contributing

Feel free to fork this repository, improve the workflow, and submit a pull request.

## 📄 License

MIT – use it freely, but no warranty provided.
