# Live demo on Render (free tier, no card needed)

AICMS needs three things in production: the FastAPI backend, a PostgreSQL database, and the React frontend. `render.yaml` in this repo describes all three, so Render can create them in one go. The only secret to supply is a Groq API key.

## What it costs: nothing

- Render: Free web service (750 hours a month, sleeps after 15 minutes without traffic, wakes in about a minute), free static site, free PostgreSQL. No payment method is required. If you never add a card, Render cannot bill you; if outbound bandwidth runs out, it suspends the free services for the rest of the month instead.
- Free PostgreSQL expires 30 days after creation (14-day grace period before deletion). After that, create a new free database or switch `DATABASE_URL` to a free database that does not expire (Neon free plan is the usual swap).
- Groq: free plan, no card. Limits are per model and shown in your console under Settings > Limits. For `openai/gpt-oss-120b` the free limits are roughly 10 requests a minute and 100 requests a day, which is plenty for a demo.
- UptimeRobot: free plan, 50 monitors at a 5-minute interval, no card.

## 1. Groq API key

1. Sign in at https://console.groq.com.
2. API Keys -> Create API Key. A new key is shown once; copy it then. A key you cannot copy any more has to be replaced, so deleting the old one and making a new one is correct.
3. Where the model lives: Models in the console left menu, or https://console.groq.com/docs/models. The model ID this app is set to use is `openai/gpt-oss-120b` (shown as GPT-OSS 120B). The exact string matters and includes the `openai/` prefix. It is in `render.yaml` as `GROQ_MODEL`; you do not have to type it during setup. If you ever change it, use the ID string from the Models page, not the display name.

## 2. Render Blueprint

1. Sign in at https://dashboard.render.com with GitHub (Anmol-06 account).
2. New -> Blueprint -> connect GitHub -> choose `AICMS-Complain-Management-System` -> Connect.
3. Render lists `aicms-db`, `aicms-backend`, `aicms-frontend` and asks for `GROQ_API_KEY`; paste the key from step 1. Apply.
4. Database takes about a minute, backend builds for about 3 minutes, frontend for about 1 minute.

## 3. Confirm the URLs

The live services are:

- Frontend demo: https://aicms-frontend-d9ww.onrender.com
- Backend health: https://aicms-backend-yq6x.onrender.com/api/health

`render.yaml` now carries these two URLs in `CORS_ORIGINS` and `VITE_API_BASE_URL`. After the first Blueprint run those two env vars had the guessed hostnames, so the frontend called a host that does not exist and the backend refused the real origin. Syncing the Blueprint, or editing the two env vars and redeploying, corrects both.

## 4. Keep it awake with UptimeRobot

1. Create a free account at https://uptimerobot.com.
2. Add New Monitor -> HTTP(S).
3. Friendly name: AICMS backend. URL: `https://aicms-backend-yq6x.onrender.com/api/health`. Monitoring interval: 5 minutes. Save.
4. Leave alerts off or set them to your email. The 5-minute ping is shorter than Render's 15-minute sleep window, so the backend stays warm and the demo opens at once.

Ping the backend, not the frontend: static sites never sleep, and it is the backend that wakes slowly.

## 5. Check before sharing the link

1. `https://aicms-backend-yq6x.onrender.com/api/health` should show `"status": "ok"`, `"database": {"status": "connected"}`, `"ai_service": {"status": "configured", "provider": "Groq", "orchestrator": "LangGraph"}`.
2. Open the frontend in a private window, paste a complaint into the AI panel, run extraction, approve the fields, confirm the complaint saves.
3. The database starts empty; the complaint list fills as the demo is used.

## Alternative without Render

Any host that runs a Python web service works. Start command from the `backend` folder: `uvicorn app.main:app --host 0.0.0.0 --port $PORT`. The frontend builds with `npm ci && npm run build` and needs `VITE_API_BASE_URL` set to the backend URL. The backend needs `DATABASE_URL` (PostgreSQL), `GROQ_API_KEY`, `GROQ_MODEL` (`openai/gpt-oss-120b`), and `CORS_ORIGINS` set to the frontend URL.
