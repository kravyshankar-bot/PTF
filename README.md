# Predict the Fall

A working POC microsite for the Younion × Elastic ABM concept around the 2026 tournament.

Five-step wager flow with a demo toggle for the Standard vs Strategic account experience. Wager certificate downloads as PNG via client-side SVG-to-canvas rendering — no external libraries, no server roundtrip.

---

## Quick start

Requires Node 18 or higher.

```bash
npm install
npm run dev
```

Opens at http://localhost:5173

To build a production bundle:

```bash
npm run build
npm run preview
```

The `dist/` folder is the deployable static build.

---

## Deploy to Vercel

### Option A — via Vercel dashboard (recommended, no CLI)

1. Push this folder to a new GitHub repository
2. Go to https://vercel.com/new and import the repo
3. Vercel auto-detects Vite. No configuration to change.
4. Click **Deploy**
5. Live URL within ~60 seconds (e.g. `predict-the-fall.vercel.app`)

### Option B — via Vercel CLI

```bash
npm install -g vercel
vercel
```

Follow the prompts. First run links the project. Subsequent `vercel --prod` ships changes.

### Custom domain

In **Vercel project settings → Domains**, add your subdomain (e.g. `predict-the-fall.younion.live`).

Add a CNAME at your DNS provider:

```
predict-the-fall  CNAME  cname.vercel-dns.com
```

Vercel handles SSL automatically.

---

## Project layout

```
predict-the-fall/
├── index.html              HTML entry, font preload, social meta
├── package.json            Dependencies: React 18, Vite 5
├── vite.config.js          Vite + React plugin
├── .gitignore
└── src/
    ├── main.jsx            React entry point
    ├── index.css           Minimal global styles
    └── App.jsx             The entire microsite (single file)
```

Everything lives in `src/App.jsx`. All copy, data, styling and logic in one place for easy editing.

---

## Editing the campaign

### Client and analyst names

Search-replace in `src/App.jsx`:

- `Elastic` — appears ~8 times. Replace if pitching to another client.
- `Fandi Ahmad` — appears in 3 places. Replace when analyst is confirmed.

### Data

Three constants at the top of `src/App.jsx`:

- `CHAMPIONS` — the eight former World Cup winners with titles, last year won, FIFA rank, current popularity-pick percentages.
- `ROUNDS` — five exit rounds with their historic frequency labels.
- `QUALIFIERS` — three ICP qualifier questions. Q2 is currently tuned to Elastic's product motions (search, observability, AI). Update for other clients.

### Strategic mode trigger

The top-right toggle is a demo control. In production, the `isStrategic` flag should be set by a UTM parameter or domain match on the invite link:

```jsx
// Example production trigger
const params = new URLSearchParams(window.location.search);
const [isStrategic, setIsStrategic] = useState(params.get('tier') === 'strategic');
```

The strategic invite link becomes `https://predict-the-fall.younion.live/?tier=strategic` — sent only by Elastic AEs to named strategic accounts.

---

## What works in this POC

- All five steps of the wager flow
- Standard / Strategic mode toggle (demo only)
- Wager certificate download (PNG, 1600×900, falls back to SVG on rare canvas errors)
- Mock leaderboard with the user's pick highlighted in amber
- Cadence preview adapted per mode
- Responsive down to mobile

## What's mocked

- Leaderboard percentages are hardcoded
- No backend, no persistence — refreshing resets the flow
- Form data goes nowhere

## Going to production

Before this becomes a live campaign, the missing pieces:

- **Backend submission** — Vercel serverless functions or Cloudflare Workers
- **Database** — Supabase or Neon for wager storage
- **Email cadence** — Mailgun, Postmark, or Resend
- **Real leaderboard** — aggregated from actual submissions, updates until kickoff
- **UTM routing** — strategic flag from invite link query param
- **Admin view** — Elastic AE dashboard showing aggregate predictions sliced by account and ICP qualifier (this is the data slide in the post-campaign report)

---

## Credits

Concept: Younion APAC
Built: 2026
