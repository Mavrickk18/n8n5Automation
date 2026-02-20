
# Marketing & Sales Automation Workflow
### Built with n8n | Apollo.io | HubSpot | Groq AI | SerpApi | PostgreSQL | Slack | Twilio

A fully automated 5-module workflow that handles B2B lead enrichment, personalized email outreach, daily SEO monitoring, sales follow-up, and error logging — all without manual effort.

---

## What This Does

| Module | What It Automates |
|---|---|
| Module 1 | Enriches 200+ company domains and qualifies them as ICP or not |
| Module 2 | Auto-generates personalized outreach emails and pushes them to HubSpot |
| Module 3 | Tracks 20 SEO keywords daily and raises JIRA tickets on rank drops |
| Module 4 | Captures prospect replies and calls, logs to CRM, books demo invites |
| Module 5 | Catches all errors, sends Slack alerts, logs everything to PostgreSQL |

---

## Tools & APIs Used

- **n8n** — workflow automation platform
- **Apollo.io** — company data enrichment
- **Groq AI (LLaMA)** — personalized email generation
- **HubSpot** — CRM contact creation and engagement logging
- **Airtable** — ICP company storage
- **SerpApi** — Google keyword rank tracking
- **JIRA** — SEO alert ticket creation
- **Slack** — team notifications and error alerts
- **Google Calendar** — automated demo invite scheduling
- **Twilio** — inbound call webhook
- **Neon PostgreSQL** — execution logging and keyword history

---

## How to Deploy This

### Step 1 — Set Up n8n

You need a running n8n instance. Two options:

**Option A — Use n8n Cloud (easiest)**
- Go to [n8n.io](https://n8n.io) and create a free account
- You get a hosted n8n instance with no setup needed

**Option B — Run n8n locally**
```bash
npm install -g n8n
n8n start
```
Then open `http://localhost:5678` in your browser

---

### Step 2 — Import the Workflow

1. Open your n8n dashboard
2. Click **"New Workflow"**
3. Click the **three dots menu (...)** in the top right
4. Click **"Import from file"**
5. Upload the `My_workflow.json` file from this repo
6. Click **Save**

---

### Step 3 — Set Up Your Credentials

Go to each node and add your API keys. Here is every credential you need:

**Apollo.io**
- Sign up at [apollo.io](https://apollo.io)
- Go to Settings → Integrations → API
- Copy your API key
- In n8n: add as HTTP Header Auth → Key: `x-api-key`

**Groq AI**
- Sign up at [console.groq.com](https://console.groq.com)
- Generate an API key
- In n8n: add as HTTP Bearer Auth

**HubSpot**
- Sign up at [hubspot.com](https://hubspot.com) (free CRM)
- Go to Settings → Integrations → Private Apps → Create App
- Give it these scopes: `crm.objects.contacts.write`, `crm.objects.contacts.read`, `crm.objects.engagements.write`
- Copy the token
- In n8n: add as HubSpot App Token

**Airtable**
- Sign up at [airtable.com](https://airtable.com)
- Go to [airtable.com/create/tokens](https://airtable.com/create/tokens)
- Create a token with `data.records:write` scope
- In n8n: add as Airtable Personal Access Token
- Create a base called **Companies** with these columns: `Domain`, `Company`, `Industry`, `Employees`, `Country`, `ICP` (boolean)

**SerpApi**
- Sign up at [serpapi.com](https://serpapi.com) — 100 free searches/month
- Copy your API key
- In n8n: add as HTTP Query Auth → Parameter name: `api_key`

**JIRA**
- Sign up at [atlassian.com](https://atlassian.com) — free for small teams
- Go to [id.atlassian.com/manage-profile/security/api-tokens](https://id.atlassian.com/manage-profile/security/api-tokens)
- Create an API token
- In n8n: add as HTTP Basic Auth → Username: your email, Password: API token
- Update the JIRA node URL with your own domain: `https://YOUR-DOMAIN.atlassian.net/rest/api/3/issue`
- Update the project key to match your JIRA project

**Slack**
- Go to [api.slack.com/apps](https://api.slack.com/apps) → Create New App
- Add these scopes: `chat:write`, `channels:read`
- Install to your workspace
- Copy the Bot Token
- In n8n: add as Slack API
- Create these channels in Slack: `#email-drafts`, `#sales-team`, `#workflow-alerts`

**Google Calendar**
- In n8n: click the Google Calendar node → add credential → sign in with Google
- Allow calendar access

**Twilio (optional)**
- Sign up at [twilio.com](https://twilio.com)
- Copy your webhook URL from n8n's **Webhook - Call Received** node
- Paste it in your Twilio phone number webhook settings

**Neon PostgreSQL**
- Sign up at [neon.tech](https://neon.tech) — free tier available
- Create a new project and copy the connection string
- In n8n: add as Postgres credential
- Run these two SQL commands to create the required tables:

```sql
CREATE TABLE execution_logs (
  id SERIAL PRIMARY KEY,
  workflow_name TEXT,
  execution_id TEXT,
  node_name TEXT,
  status TEXT,
  error_message TEXT,
  api_calls_made INTEGER,
  recorded_at TIMESTAMP
);

CREATE TABLE keyword_rankings (
  id SERIAL PRIMARY KEY,
  keyword TEXT,
  position INTEGER,
  recorded_at TIMESTAMP
);
```

---

### Step 4 — Update These Values in the Workflow

Open these nodes and update the values marked below:

| Node | What to Update |
|---|---|
| `Extract Rank from SerpApi` | Change `sid1826.com` to your actual website domain |
| `Define 20 SEO Keywords` | Replace with your own target keywords |
| `JIRA - Create SEO Alert Ticket` | Update project key and JIRA domain |
| `Get row(s) in sheet` | Connect your own Google Sheet with domain column |
| `Groq - Generate Personalized Email` | Update the sign-off name from "Alex" to your name |

---

### Step 5 — Add Your CSV Data

1. Create a Google Sheet
2. Add a column called `domain`
3. Add your 200 company domains (one per row)
4. Connect it to the **Get row(s) in sheet** node in n8n

---

### Step 6 — Test the Workflow

Test each module separately before running the full workflow:

1. Click the **Manual Trigger** node → click **Execute step** — checks Module 1 and 2
2. Click the **Daily 6AM SEO Trigger** node → click **Execute step** — checks Module 3
3. Use Postman or curl to send a test POST request to your webhook URL — checks Module 4

Example test request for Module 4:
```bash
curl -X POST https://YOUR-N8N-URL/webhook/email-reply-webhook \
  -H "Content-Type: application/json" \
  -d '{
    "from_email": "test@company.com",
    "from_name": "Test User",
    "body": "Interested in a demo",
    "deal_stage": "Demo Scheduled",
    "icp_flag": true
  }'
```

---

### Step 7 — Activate the Workflow

Once everything is tested:

1. Click the toggle at the top of the workflow canvas
2. Switch it from **Inactive** to **Active**
3. Module 3 (SEO) will now fire automatically every day at 6AM
4. Module 4 (Sales) will fire whenever a webhook receives data

---

## Folder Structure

```
├── My_workflow.json        # Main n8n workflow file — import this
├── architecture/
│   ├── n8n_Architecture.png    # Architecture diagram (PNG)
│   ├── n8n_Architecture.pptx   # Architecture diagram (PPTX)
└── README.md
```

---

## Notes

- All APIs were tested using free tier and trial accounts
- The workflow uses `onError: continueErrorOutput` on every API node so failures never silently stop the pipeline
- Error details are always sent to Slack `#workflow-alerts` and logged to PostgreSQL
- Module 2 only runs for ICP-qualified companies — non-ICP companies are saved to Airtable and ignored
- Google Calendar invite is only created when both conditions are true: `ICP = true` AND `deal_stage = Demo Scheduled`

---

## Author

**Siddharth Mishra**
sid18092002@gmail.com | [LinkedIn](#) | [GitHub](#)
