# CollabBridge Studio — Interactive Frontend Demo

A responsive, interactive creator-collaboration marketplace prototype built with React, Vite, Framer Motion and Lucide icons.

## Run locally

Requirements: Node.js 18+ (Node 20+ recommended).

```bash
npm install
npm run dev
```

Open the local URL printed by Vite (usually `http://localhost:5173`).

## Production build

```bash
npm run build
npm run preview
```

## What you can try

- **Overview:** view demo campaign metrics, performance chart, creator suggestions, recent activity, and quick actions.
- **Discover creators:** search by name, handle, niche or location; filter by category, platform, location and budget; sort by price, followers or engagement; save favourites; open creator profiles; prepare invitations.
- **Campaigns:** filter campaign statuses, expand campaign briefs and deliverables, and create campaign drafts.
- **Agreements:** view sample agreement records, filter them, accept the sample terms or request changes.
- **Messages:** switch between sample creator conversations and send local demo messages with Enter or the send button.
- **Payments:** inspect sample transaction history and payment summaries.
- **Analytics:** switch the reporting period and review sample audience/reach visualisations.
- **Global search:** click the top search field or press `Ctrl + K` / `Cmd + K`.
- **Presentation mode:** use the profile menu to switch between light and dark themes.

## Project structure

```text
collabridge-studio/
├── index.html
├── package.json
├── vite.config.js
├── README.md
└── src/
    ├── App.jsx
    ├── data.js
    ├── index.css
    └── main.jsx
```

## Demo scope and production notes

This is a **frontend-only prototype**. Data is fictional and interaction state is held in the browser session. It does not include a backend, database, real authentication, real creator/social verification, external message delivery, payment processing, legally executed e-signatures, or contract validation. The profile photos and sample campaign image load from Unsplash and therefore need an internet connection.

Before launching to real customers, connect an API and database, implement role-based access for businesses and creators, add creator metric verification and moderation, integrate a payment provider, and have collaboration agreements reviewed for the intended jurisdictions. Never treat the sample figures or agreement screens as verified legal/financial records.

## Deploy to Vercel

1. Push this folder to a GitHub repository.
2. In Vercel, choose **Add New → Project** and import that repository.
3. Keep the root directory as `./` and use these settings:
   - Framework preset: **Vite**
   - Build command: `npm run build`
   - Output directory: `dist`
   - Install command: `npm install`
4. Select **Deploy**. No environment variables are required for this demo.

The included `vercel.json` keeps the single-page application route working on refresh.
