# JadSe: grievance root-cause intelligence for smart cities
**Problem:** complaints get closed, then come back. JadSe (PS05 + grievance root-cause analytics) aims to reduce repeats.

- Citizens report in Hindi or English by voice, text or photo
- Gemini triages category, department and urgency
- Recurring hotspots grouped by category and place, shown on a map
- Gemini suggests root-cause hypotheses and preventive actions
- Citizens confirm or reject each fix; officers see new complaints since a plan

**Stack:** HTML/JS, Vercel Functions, Upstash Redis, Gemini API, Leaflet.

**Env:** `GEMINI_API_KEY`, `OFFICER_CODE`, Upstash Redis variables (added by the Vercel integration).

**Limits:** prototype, not connected to CM Helpline 181. Sample data is fictional. AI output must be verified on site.
