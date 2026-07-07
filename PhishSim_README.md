# 🎣 PhishSim — Phishing Simulation & Security Awareness Platform

> Train humans, not just tech. A self-hosted phishing simulation tool for running authorized, internal security-awareness campaigns — send realistic phishing emails, track opens/clicks/submissions, and redirect employees to an educational debrief instead of a real credential trap.

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.100-009688?logo=fastapi&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Active-brightgreen)

---

## 📖 Overview

PhishSim simulates a real phishing attack end-to-end — from the email landing in an inbox, to a fake credential-capture page, to a redirect that teaches the recipient exactly what red flags they missed. It's built for security teams, students, and awareness trainers who need a lightweight, self-hosted alternative to commercial phishing-simulation platforms (like GoPhish or KnowBe4) for **authorized, internal testing only**.

**How a simulation runs:**

```
Admin creates campaign → Email sent via SMTP → Target opens email (tracked)
    → Target clicks link (tracked) → Fake login page shown
    → Target submits credentials (tracked, NOT stored) → Awareness/debrief page shown
```

---

## ✨ Features

| Feature | Description |
|---|---|
| 📧 Real Email Delivery | Sends via any SMTP provider (Gmail, Outlook, custom SMTP) |
| 🎯 Campaign Wizard | 4-step flow: Info → Template → Targets → Launch |
| 📝 Built-in Templates | Password reset, CEO fraud, HR document, MFA, invoice, software update |
| 👁️ Open Tracking | Invisible 1×1 pixel tracks when an email is opened |
| 🖱️ Click Tracking | Tracks when a target clicks the phishing link |
| 🔐 Fake Login Page | Realistic credential-capture page for the simulation |
| ⚠️ Awareness Page | Shown after submission — explains the red flags they missed |
| 📊 Results Dashboard | Per-target status: Sent → Opened → Clicked → Submitted, with rates |
| 🔑 Optional API Key | Lock down write endpoints for shared/production deployments |
| 🛡️ Ethical by Design | Only records *whether* credentials were entered — never the actual values |

---

## 🏗️ Architecture

```
PhishSim/
├── backend/
│   ├── main.py            # FastAPI server — campaigns, SMTP, tracking, results
│   └── requirements.txt
├── frontend/
│   └── index.html         # Single-page UI — no build step, just open in a browser
└── README.md
```

**Stack:** FastAPI (Python) backend · vanilla HTML/JS/CSS frontend · SMTP for delivery · JSON file for persistence.

---

## 🚀 Getting Started

### Prerequisites
- Python 3.10+
- An SMTP account (Gmail with an [App Password](https://myaccount.google.com/apppasswords) works well for testing)

### 1. Clone and set up the backend
```bash
git clone https://github.com/<your-username>/PhishSim.git
cd PhishSim/backend
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
python -m uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

### 2. Open the frontend
Open `frontend/index.html` directly in your browser. It connects to the backend at `http://localhost:8000`.

### 3. Configure SMTP
In the **Settings** tab, enter your SMTP host/port/username/app password, then click **Test Connection** to verify before launching a campaign.

### 4. Launch a test campaign
Add yourself as the only target first, launch, and walk through the full flow (open → click → submit → awareness page) to confirm everything works before running it on real recipients.

---

## ⚙️ Configuration (environment variables)

| Variable | Default | Purpose |
|---|---|---|
| `PHISHSIM_BASE_URL` | `http://localhost:8000` | Base URL used to build tracking links |
| `PHISHSIM_CORS_ORIGINS` | `*` | Comma-separated allowed origins for production |
| `PHISHSIM_API_KEY` | *(unset)* | If set, required as `X-API-Key` header on write endpoints |
| `PHISHSIM_SEND_DELAY` | `0.4` | Seconds between sends in a batch (avoids provider rate-limits) |
| `PHISHSIM_MAX_TARGETS` | `500` | Max targets allowed per campaign launch |
| `PHISHSIM_DATA_FILE` | `phishsim_data.json` | Path to the persistence file |

---

## 🔌 API Reference

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/campaigns/launch` | Create a campaign and send emails to all targets |
| `GET` | `/campaigns` | List all campaigns |
| `GET` | `/campaigns/{id}/results` | Get per-target results + rates for a campaign |
| `DELETE` | `/campaigns/{id}` | Delete a campaign |
| `GET` | `/track/open/{campaign_id}/{target_id}` | Tracking pixel (open event) |
| `GET` | `/track/click/{campaign_id}/{target_id}` | Click tracking → redirects to landing page |
| `POST` | `/track/submit/{campaign_id}/{target_id}` | Credential submission → redirects to awareness page |
| `POST` | `/smtp/test` | Verify SMTP connection without sending an email |
| `GET` | `/health` | Health check |

Full interactive docs available at `http://localhost:8000/docs` once the backend is running.

---

## 🛡️ Security & Ethics Notes

- **No real credentials are ever stored.** The submission endpoint only records `true`/`false` for whether fields were filled in — never the actual values typed.
- All user-supplied text rendered back into HTML (e.g. target names) is escaped to prevent XSS.
- Write endpoints (`launch`, `delete`, `smtp/test`) support an optional shared-secret `X-API-Key` gate for shared/production deployments.
- This tool is intended **only** for authorized security-awareness training within organizations you have explicit permission to test. Do not use it to target individuals or organizations without consent — unauthorized phishing is illegal in most jurisdictions.

---

## 🗺️ Roadmap

- [ ] Multiple landing-page templates (currently one login-style page)
- [ ] CSV import/export for target lists and results
- [ ] Multi-user authentication with roles (admin/viewer)
- [ ] Dockerized deployment
- [ ] Webhook/Slack notifications on high-risk clicks

---

## 📄 License

MIT — see [LICENSE](LICENSE) for details.

---

## 🙋 Author

Built as part of a self-directed cybersecurity project series covering phishing simulation, network discovery, threat intelligence dashboards, GRC compliance tooling, and more.

⭐ If you find this useful, consider starring the repo!
