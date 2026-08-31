# Pretty Good AI — Automated Voice QA Agent

An automated voice testing framework built in Python to simulate patient scenarios, interact with Pretty Good AI's healthcare voice agent over live telephony (`+1-805-439-8008`), record multi-turn dialogues, and detect clinical/system defects.

---

## 🚀 Setup & Installation

### 1. Prerequisites
- Python `>= 3.12`
- [`uv`](https://github.com/astral-sh/uv) (recommended) or `pip`
- Twilio account with a configured E.164 phone number

### 2. Installation
```bash
# Clone the repository
git clone https://github.com/your-username/prettygood-ai.git
cd prettygood-ai

# Install dependencies
uv sync
```

### 3. Environment Configuration
Copy the example environment file and fill in your API credentials:
```bash
cp .env.example .env
```

Required keys in `.env`:
- `TWILIO_ACCOUNT_SID`
- `TWILIO_AUTH_TOKEN`
- `TWILIO_PHONE_NUMBER` (Single E.164 caller ID)
- `TARGET_PHONE_NUMBER` (+18054398008)
- `PUBLIC_SERVER_URL` (e.g. ngrok tunnel)
- `OPENAI_API_KEY`
- `DEEPGRAM_API_KEY`

---

## 📖 Documentation
- [Product Requirements Document (PRD.md)](PRD.md)
- [Challenge Specification (Pretty Good AI — AI Engineering Challenge.md)](Pretty%20Good%20AI%20%E2%80%94%20AI%20Engineering%20Challenge.md)
