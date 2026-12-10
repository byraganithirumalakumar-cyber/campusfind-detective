# CampusFind Detective
AI-assisted campus lost-and-found reporting and matching prototype.

## Stack
React + TypeScript + Vite; Express API; Supabase Auth/Postgres; Docker / Cloud Run.

## Local demo
```bash
npm install
npm run dev
```
The browser demo stores reports in localStorage so it can be explored without credentials.

## Supabase
1. Create a Supabase project and run `supabase/schema.sql`.
2. Set `SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY` only as server environment variables.
3. Set public build-time `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` if integrating client auth.
Never expose the service-role key in frontend variables or commit real secrets.

## Deployment
Container listens on `PORT` (8080 by default), serves the Vite build and API. Deploy to Cloud Run with public invocations; protect write routes with Supabase Auth.

## Current prototype scope
The included matching is transparent keyword/category scoring (not a Gemini/vision model). Review and identity verification are human-operated; do not treat suggested matches as proof of ownership.