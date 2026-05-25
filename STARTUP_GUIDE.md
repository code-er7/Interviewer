# Interview beta — Startup & Setup Guide

This document records every step taken to get **Interview beta** (an AI-powered
voice interviewer) running locally, so anyone on the team can reproduce it.

> **What it does:** Create an interview from an objective + a candidate's resume,
> share a link, and an AI voice agent conducts the interview (with follow-up
> questions), then produces a transcript, scoring, and analysis.

---

## 1. Prerequisites

| Tool | Version used | Notes |
|------|--------------|-------|
| Node.js | v22.x | `node -v` |
| Yarn | 1.22.x | Run via `corepack yarn` (ships with Node, no global install needed) |
| A browser | — | Chrome/Firefox for the mic-based interview |

---

## 2. External services & API keys

The app connects to **4 services**. Create an account for each and copy the keys
into `.env` (see step 3).

| Service | What it's for | Keys needed | Cost |
|---------|---------------|-------------|------|
| **Clerk** | Login / user accounts / organizations | `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY` | Free tier |
| **Supabase** | Database (Postgres) | `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Free tier |
| **Retell AI** | The live voice-interview engine | `RETELL_API_KEY` | Pay per minute (trial credits to start) |
| **OpenAI** | Generates questions + scores answers | `OPENAI_API_KEY` | Pay-as-you-go |

**Where to get each:**

- Clerk → https://dashboard.clerk.com → *API Keys*
  - ⚠️ Also enable **Organizations** (Configure → Organizations → *Membership required*). The app requires it.
- Supabase → https://supabase.com/dashboard → project → *Settings → API*
- Retell AI → https://dashboard.retellai.com → *API Keys*
- OpenAI → https://platform.openai.com/api-keys (add a few $ of credit)

---

## 3. Configure environment

From the project root:

```bash
cp .env.example .env
```

Fill in `.env` with the 6 keys above. The remaining variables
(`NEXT_PUBLIC_LIVE_URL`, Clerk redirect URLs) are pre-filled for local dev.

> `.env` is git-ignored, so keys are never committed.

---

## 4. Set up the database

In your Supabase project → **SQL Editor** → **New query**, paste the contents of
[`supabase_schema.sql`](./supabase_schema.sql) and click **Run**.

This creates the tables: `organization`, `user`, `interviewer`, `interview`,
`response`, `feedback`.

> If you hit `function uuid_generate_v4() does not exist`, run this first, then
> re-run the schema:
> ```sql
> create extension if not exists "uuid-ossp";
> ```

---

## 5. Install & run

```bash
corepack yarn install     # install dependencies (~2 min)
corepack yarn dev         # start the app
```

App runs at **http://localhost:3000**.

---

## 6. First-run setup (one time, in the UI)

1. Open http://localhost:3000 → **Sign up** (creates your first account).
2. When prompted, **create an Organization** (e.g. "Wiingy").
3. Go to the **Interviewers** page (`/dashboard/interviewers`) and click the
   button to **create the default interviewers** (Lisa & Bob). This creates the
   underlying Retell voice agents — so it also confirms the Retell key works.

---

## 7. Create and run an interview

1. Dashboard → **Create an Interview**.
2. Enter a name, pick an interviewer, set an objective, optionally **upload a
   resume (PDF)**, set number of questions and duration.
3. Click **Generate Questions** (OpenAI auto-writes them from the objective +
   resume). Edit if needed, then save.
4. On the interview page, click the **👁️ eye (Preview)** icon (or the share icon
   for the candidate link).
5. Allow **microphone** access and start — the AI voice interview begins.
6. After it ends, the **recording, transcript, and AI analysis** appear on the
   interview's admin page.

---

## 8. How the AI behaves (reference)

- The generated questions are a **guide**, not a fixed script — the agent asks
  **follow-up questions** dynamically and stays on-topic.
- Interview **length** is driven by the duration you set (keep it ≥ 5 min for a
  realistic interview).
- The uploaded resume is used to **generate** the questions. (Deeper resume use
  and persona/domain locking are planned customizations — see notes below.)

---

## Notes / known cleanup items

- This project was bootstrapped from an open-source MIT-licensed base and
  rebranded to **Interview beta**. The `LICENSE` file retains the original
  copyright notice as required by the MIT license (it is not shown anywhere in
  the product UI).
- Planned customizations: (1) inject the full resume into the live interview,
  (2) enforce a persona/domain (e.g. a "Mathematics" interview ignores
  off-domain resume content).
