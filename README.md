# 🎯 Lead Enrichment & Outreach Automation (n8n)

An **n8n** workflow for automated, location-based lead generation. The system accepts a search request (a city name or map coordinates), finds nearby businesses via OpenStreetMap, analyzes each business's likely pain points with an LLM, then automatically drafts and sends a **sales outreach email** — complete with per-node activity logging.

> Blueprint: `Scrape_Automation.json` — 36 nodes, ready to import into n8n.


---

## 🖼️ Workflow Overview

<!-- Upload your screenshot to the repo (e.g. into a /docs or /assets folder), then update the path below -->
![n8n Workflow Screenshot](assets/image.png)

> **How to add your screenshot:**
> 1. Create a folder in your repo, e.g. `docs/` or `assets/`.
> 2. Drag & drop the screenshot into that folder on GitHub (or `git add` it locally).
> 3. Reference it with a path **relative to the README**, e.g. `![...](docs/workflow-overview.png)`.
> 4. Delete this note once the image renders.

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Webhook: Receive Search Request] --> B{Route By Request Type}

    B -->|type = search| C[Geocode Location<br/>Nominatim OSM]
    B -->|type = map / coords| D[Build Overpass Query]
    C --> D

    D --> E[Fetch Nearby Places<br/>Overpass API]
    E --> F[Filter Named Places<br/>Code node]
    F --> G[Count Places]
    G --> H{Any Places Found?}

    H -->|No| X[Log: Run Finish -<br/>no results]
    H -->|Yes| L[Loop Over Places<br/>SplitInBatches]

    L --> M[Analyze Pain Points &<br/>Write Email - LLM Chain]
    N[Groq Chat Model<br/>llama-3.3-70b] -.-> M
    M --> O[Send Sales Email<br/>Gmail]

    O -->|success| P[Track Email Sent]
    O -->|error| Q[Track Email Failed]
    P --> L
    Q --> L

    L -->|done| R[Compute Final Counts]
    R --> S[Log: Scrape Run Finish]

    ERR[On Execution Error] --> T[Compute Final Counts Error]
    T --> U[Log: Scrape Run Finish Error]

    style N fill:#f0ad4e,color:#000
    style O fill:#5bc0de,color:#000
    style ERR fill:#d9534f,color:#fff
```

**Flow summary:**

1. **Receive Search Request** — Webhook `POST /scrape-automation` receives the search payload.
2. **Route By Request Type** — If `type = search`, the location is geocoded first; if coordinates are already provided (`type = map`), it goes straight to query building.
3. **Geocode Location** — Converts a place name into lat/long via **Nominatim (OpenStreetMap)**.
4. **Build Overpass Query** — Generates an Overpass query based on `category` (restaurant, cafe, bar, etc.) and `radius` (auto-clamped to 100 m – 10 km).
5. **Fetch Nearby Places** — Pulls the list of places from the **Overpass API**.
6. **Filter Named Places** — Drops unnamed entries and cleans the data.
7. **Loop Over Places** — Iterates through each place one at a time.
8. **Analyze Pain Points & Write Email** — The LLM (**Groq / Llama 3.3 70B**) analyzes the business and drafts a tailored sales email.
9. **Send Sales Email** — Sends the email via **Gmail**, with success/failure tracking.
10. **Logging** — Every node writes its status to an **n8n Data Table** (`Node Activity Log`) for an audit trail, plus an `On Execution Error` handler.

---

## ✅ Prerequisites

This workflow is intentionally low-cost — most of its data sources are **free and require no API key**.

| Service | Purpose | API Key needed? | Notes |
|---|---|---|---|
| **n8n** | Workflow runtime | – | Self-hosted or n8n Cloud. Requires the **Data Table** feature (n8n v1.60+). |
| **Nominatim (OpenStreetMap)** | Geocoding: location → lat/long | ❌ No | Public. Respect the [usage policy](https://operations.osmfoundation.org/policies/nominatim/) (rate limits). |
| **Overpass API (OpenStreetMap)** | Fetch nearby places around a point | ❌ No | Public and free. |
| **Groq** | LLM for analysis + email writing | ✅ **Yes** | Create a key at [console.groq.com](https://console.groq.com/keys). Model: `llama-3.3-70b-versatile`. |
| **Gmail (OAuth2)** | Sending the outreach emails | ✅ **Yes (OAuth)** | Requires a Google Cloud Project + OAuth2 credentials. |

> ⚠️ **Note:** This workflow does **not** use OpenAI, Google Sheets API, or a Slack Webhook. Logging uses n8n's internal **Data Table**, not Google Sheets.

### Credentials to set up in n8n
1. **Groq account** (`groqApi`) — API key from the Groq Console.
2. **Gmail OAuth2 API** (`gmailOAuth2`) — Client ID, Client Secret, and redirect URI from the Google Cloud Console.

### Required Data Table
The workflow logs to a single Data Table named **`Node Activity Log`** with these columns:

| Column | Type |
|---|---|
| `workflow_id` | string |
| `workflow_name` | string |
| `execution_id` | string |
| `node_name` | string |
| `status` | string |
| `updated_at` | date |

---

## 🚀 Setup & Installation Guide

### 1. Import the Blueprint into n8n
1. Open your n8n instance → **Workflows** menu.
2. Click **⋯ (More)** in the top right → **Import from File**.
3. Select the `Scrape_Automation.json` file.
4. The **"Scrape Automation"** workflow will appear with all 36 nodes.

### 2. Create the `Node Activity Log` Data Table
1. Go to the **Data Tables** tab in n8n.
2. Create a new table named **`Node Activity Log`**.
3. Add the columns per the schema above (`workflow_id`, `workflow_name`, `execution_id`, `node_name`, `status`, `updated_at`).
4. Open each *Data Table* node in the workflow and **re-select** this table in the **Data Table** field (the table ID in the file differs from your instance).

### 3. Configure the Groq Credential
1. Sign up and create an API key at [console.groq.com/keys](https://console.groq.com/keys).
2. In n8n → **Credentials** → **New** → search for **Groq API**.
3. Paste the API key → **Save**.
4. Open the **Groq Chat Model** node → select this credential. Make sure `llama-3.3-70b-versatile` is still available (swap it if Groq changes its model catalog).

### 4. Configure the Gmail OAuth2 Credential
1. In the [Google Cloud Console](https://console.cloud.google.com/): create a project → enable the **Gmail API**.
2. Create an **OAuth 2.0 Client ID** (type *Web application*).
3. Add your n8n **Authorized redirect URI** (usually `https://<your-n8n>/rest/oauth2-credential/callback`).
4. In n8n → **Credentials** → **New** → **Gmail OAuth2 API** → enter the Client ID & Secret → click **Connect / Sign in with Google**.
5. Open the **Send Sales Email** node → select this credential and set the sender address.

### 5. Activate & Test the Webhook
1. Click **Activate** on the workflow to obtain the production webhook URL.
2. Send a test request:

```bash
# Mode 1: search by location name
curl -X POST https://<your-n8n>/webhook/scrape-automation \
  -H "Content-Type: application/json" \
  -d '{
        "type": "search",
        "location": "Semarang, Indonesia",
        "category": "cafe",
        "radius": "2 km"
      }'
```

```bash
# Mode 2: search by direct coordinates
curl -X POST https://<your-n8n>/webhook/scrape-automation \
  -H "Content-Type: application/json" \
  -d '{
        "type": "map",
        "lat": -6.9667,
        "lng": 110.4167,
        "category": "restaurant",
        "radius": "1 km"
      }'
```

3. Check the **Executions** tab and the **`Node Activity Log`** Data Table to verify each node ran.

---

## 📥 Payload Reference

| Field | Required | Example | Description |
|---|---|---|---|
| `type` | ✅ | `search` / `map` | `search` = geocode first; `map` = use lat/lng directly. |
| `location` | ⚠️ (search mode) | `"Semarang, Indonesia"` | Location name to geocode. |
| `lat`, `lng` | ⚠️ (map mode) | `-6.9667`, `110.4167` | Direct coordinates. |
| `category` | optional | `cafe`, `restaurant`, `bar` | Defaults to `restaurant`. |
| `radius` | optional | `"2 km"`, `"500 m"` | Auto-clamped to 100 m – 10 km; defaults to 2000 m. |

---

## 🛠️ Troubleshooting

- **Data Table node error / "table not found"** → The table ID in the blueprint differs from your instance. Re-select the `Node Activity Log` table in each node.
- **Overpass/Nominatim timeout or rate-limit** → The public OSM APIs have fair-use limits; reduce frequency or consider a mirror / self-hosted endpoint.
- **Email not sending** → Check the Gmail OAuth scope (`gmail.send`) and the credential connection status.
- **Groq model rejected** → Groq's model catalog changes over time; swap to an active chat model.

---

## 📄 License
Free to adapt for your own needs. Respect the usage policies of OpenStreetMap, Groq, and Google.
