# Interview beta 💼

**Interview beta** is an AI-powered voice interviewer. Create an interview from a
job description or resume, share a link, and let the AI conduct a natural,
conversational interview with follow-up questions — then get an automatic
transcript, scoring, and analysis.

## Features

- 🎙️ **AI voice interviews** — conversational agent that adapts and asks follow-ups
- 📝 **Auto question generation** — from an objective + uploaded resume/JD (PDF)
- 🔗 **One-click sharing** — unique link per interview
- 📊 **Smart analysis** — per-response insights and scores
- 📋 **Dashboard** — track candidates and overall stats

## Tech stack

- **Framework:** Next.js + TypeScript
- **Auth:** Clerk
- **Database:** Supabase (Postgres)
- **Voice:** Retell AI
- **AI:** OpenAI

## Getting started

See **[STARTUP_GUIDE.md](./STARTUP_GUIDE.md)** for the full step-by-step setup
(API keys, database schema, and running the app locally).

Quick version:

```bash
cp .env.example .env      # fill in the 6 keys (see STARTUP_GUIDE.md)
# load supabase_schema.sql into your Supabase project (SQL Editor)
yarn                      # install dependencies
yarn dev                  # run at http://localhost:3000
```
