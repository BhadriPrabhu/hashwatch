# HashWatch

A serverless, multi-site web monitoring engine powered by **GitHub Actions** and a **Mumbai-pinned Vercel proxy**. HashWatch tracks specific CSS sections of any website using SHA-256 hashing and provides a web dashboard for managing targets and instant push alerts when content changes.

![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-Serverless-2088FF?logo=github-actions&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-Mumbai_bom1-000000?logo=vercel&logoColor=white)
![License](https://img.shields.io/badge/Cost-Zero_Serverless-339989)

---

## Architecture

```mermaid
graph TD
    Cron["GitHub Actions Scheduler (Cron every 15 mins)"]
    Runner["GitHub Actions Runner (Ubuntu + Python 3.11)"]
    Secrets[("GitHub Secrets (PROXY_URL, PROXY_SECRET, WEBHOOK_URL)")]
    Dashboard["React Target Dashboard"]
    Targets[("Upstash Redis (hashwatch:targets)")]
    TargetAPI["Vercel Target API (api/targets.js)"]
    State[("State Store (state.json)")]
    Engine["HashWatch Engine (monitor.py + BeautifulSoup)"]
    Proxy["Vercel Dynamic Proxy (api/fetch.js - Mumbai bom1)"]
    Sites["Target Websites (e.g., sih.gov.in)"]
    Webhook["Notification Webhook (ntfy.sh / Custom Push API)"]
    Phone["User Device (Instant Push Alert)"]

    Cron -->|Triggers scheduled workflow run| Runner
    Runner -->|Checks out repo and executes| Engine
    Secrets -->|Injects API keys and URLs into| Engine
    Dashboard -->|Add or delete targets| TargetAPI
    TargetAPI -->|Stores target configuration| Targets
    Engine -->|Loads target URLs, CSS selectors, and keywords| TargetAPI
    TargetAPI -->|Reads targets from Redis| Targets
    Engine -->|Sends authenticated GET request with x-api-key| Proxy
    Proxy -->|Fetches target page from Indian region IP| Sites
    Sites -->|Returns HTML content to| Proxy
    Proxy -->|Forwards HTML response to| Engine
    Engine -->|Compares new SHA-256 hash against| State
    Engine -->|Updates changed hashes in| State
    Runner -->|Commits and pushes updated state.json| State
    Engine -->|Sends HTTP POST alert on hash change| Webhook
    Webhook -->|Delivers push notification to| Phone
```

---

## Features

- **Multi-Site Configuration:** Add, refresh, and delete unlimited monitoring targets from the React dashboard.
- **Redis Target Storage:** Stores target configuration in Upstash Redis through an authenticated Vercel API.
- **Authenticated Regional Proxy:** Routes requests through a private Vercel serverless function (`api/fetch.js`) pinned to Mumbai (`bom1`) and locked with an `x-api-key` header to bypass geo-blocks safely.
- **CSS Selector Targeting:** Hash only specific sections of a page (e.g., `#announcements`, `.price`) to avoid false alarms from ads or timestamps.
- **Silent Baseline Initialization:** Automatically records the initial hash for newly added targets without triggering a false alert.
- **Zero-Spam Change Detection:** Compares SHA-256 fingerprints against `state.json` and alerts only when content actually changes.
- **Pluggable Notifications:** Works with `ntfy.sh`, Discord, Slack, or a self-hosted private push service via `WEBHOOK_URL`.

---

## Project Structure

```text
.
├── .github/
│   └── workflows/
│       └── watch.yml      # Cron schedule, Python setup, and auto-commit workflow
├── api/
│   ├── fetch.js           # Authenticated dynamic proxy (Vercel serverless function)
│   └── targets.js         # Redis-backed target management API
├── src/
│   ├── App.jsx            # React target management dashboard
│   ├── App.css            # Dashboard styles
│   ├── index.css          # Global styles
│   └── main.jsx           # React entry point
├── vercel.json            # Pins Vercel compute region to Mumbai (bom1)
├── monitor.py             # Core scraping, hashing, and alerting engine
├── state.json             # Auto-generated JSON store of last known SHA-256 hashes
└── README.md
```

---

## Setup Guide

### 1. Deploy the Dynamic Proxy (Vercel)
1. Import this repository into [Vercel](https://vercel.com).
2. Go to **Settings → Environment Variables** and add:
   - **Key:** `PROXY_SECRET`
   - **Value:** A strong random string (e.g., `hw_secret_98234`)
   - **Key:** `UPSTASH_REDIS_REST_URL`
   - **Value:** Your Upstash Redis REST URL
   - **Key:** `UPSTASH_REDIS_REST_TOKEN`
   - **Value:** Your Upstash Redis REST token
3. Deploy the project. `vercel.json` automatically pins the proxy to Mumbai (`bom1`).

### 2. Configure GitHub Secrets & Permissions
1. Go to **Settings → Secrets and variables → Actions → New repository secret** and add:
   - `PROXY_URL`: `https://<your-vercel-app>.vercel.app/api/fetch`
   - `PROXY_SECRET`: The exact same secret set in Vercel
   - `WEBHOOK_URL`: Your notification endpoint (e.g., `https://ntfy.sh/your-topic` or custom Push API)
   - `PINGBOX_SECRET`: The API key required by your notification endpoint
2. Go to **Settings → Actions → General → Workflow permissions**, select **Read and write permissions**, and click **Save**.

### 3. Initialize & Test
1. Go to the **Actions** tab → **HashWatch Monitor** → **Run workflow**.
2. The first run silently saves the baseline hash into `state.json`.
3. To test notifications, edit any single character in `state.json`, commit, and trigger **Run workflow** again.

---

## Adding New Targets

Open the deployed HashWatch dashboard and enter the same `PROXY_SECRET` in Settings. Then add a target with:

- A display name
- A website URL
- A CSS selector (defaults to `body`)
- An optional comma-separated keyword list
- A notification topic
- The Mumbai proxy or direct-fetch option

Targets are validated and stored in Upstash Redis through `api/targets.js`. The monitor reads them from that API before every run, so no Python or JSON redeployment is required.

For reference, a target may contain:

```json
[
  {
    "name": "SIH 2026",
    "url": "https://www.sih.gov.in/",
    "selector": "body",
    "keywords": ["shortlisted", "grand finale 2026", "results out"],
    "topic": "sih-alert",
    "use_proxy": true
  },
  {
    "name": "Example Portal",
    "url": "https://example.com/updates",
    "selector": "#latest-news",
    "keywords": ["released", "notice"],
    "topic": "general",
    "use_proxy": false
  }
]
```

- Set `"use_proxy": false` for websites that do not block GitHub Actions IPs.
- Set `"selector"` to any valid CSS selector (defaults to `"body"`).
