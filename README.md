# Menya

Learn it. Share it. Find help. No one should face cancer in silence.

Menya is a calm cancer-awareness app for families in Africa, starting in Rwanda. It helps people learn verified facts, meet demo survivor circles, and find local help.

## Stack

- Next.js (App Router), TypeScript, Tailwind CSS
- Supabase for data and auth
- Gemma via Google AI Studio for Ask Dada, survivor matching, and Find help
- Leaflet + OpenStreetMap for the map

## Run locally

1. Copy keys into `.env.local` (`NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`, `GOOGLE_AI_API_KEY`).
2. `npm install`
3. `npm run dev`

The demo falls back to `/data` JSON and keyword matching if Supabase or Gemma is unavailable.

## Project status

Menya is a prototype built during a hackathon. We are still improving it.
The survivor circles are demos and do not show real people.

## Health notice

Menya shares general information about cancer. It does not diagnose
and does not replace a doctor. If you are worried about a symptom,
please visit a health facility.

## Contributors

- Alexandre Bayanza
- Josue Ngolo
- Marie Malika
- Parfait

Built as a team during a hackathon, with help from AI coding tools.
