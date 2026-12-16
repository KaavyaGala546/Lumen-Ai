<div align="center">

# Lumen

**Floor intelligence for Indian restaurants and hotel F&B.**
Lumen watches the CCTV you already have and tells the floor team which table has been waiting, which one needs a reset, and when to add or cut staff.

![React](https://img.shields.io/badge/React_19-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Express](https://img.shields.io/badge/Express_5-000000?logo=express&logoColor=white)
![TensorFlow.js](https://img.shields.io/badge/TensorFlow.js-FF6F00?logo=tensorflow&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-635BFF?logo=stripe&logoColor=white)

<img src="docs/live.gif" alt="Lumen floor view: tables change state while the queue fills with alerts" width="900">

</div>

---

## The problem

On a busy Friday a host can't see every table. Guests wait five minutes for a menu, dirty tables sit while the waitlist grows, and the roster is built from last month's guess. Lumen turns the existing camera feed into a live floor map and a short, actionable queue.

## What it does

| | |
|---|---|
| **Live floor** | Every table is *Ready, In service, Needs waiter, Needs reset* or *Lingering*, with a timer. Alerts fire when a guest has waited past the threshold. |
| **Queue** | One list of what to do next: *Send busser*, *On my way*, *Mark ready*, so the host acts instead of scanning the room. |
| **Camera vision** | People detection runs in the browser with TensorFlow.js (COCO-SSD, MobileNet v2). Tables are boxes you draw on the feed, and occupancy updates the floor. |
| **Works with existing CCTV** | Builds RTSP and snapshot URLs for Hikvision, CP Plus, Uniview, Dahua and Axis. Frames are pulled with ffmpeg on the same LAN, so no new cameras are needed. |
| **Labour** | Covers against on-floor staff by hour, with suggested roster moves ("add two waiters 6:30 to 8:45"). |
| **Revenue** | Covers recovered, turns recaptured and walks prevented, summarised for the owner. |
| **A complete SaaS flow** | Signup, onboarding (restaurant or hotel, tables, cameras), plan recommendation, checkout in INR with 18% GST, team management and password reset. |

## Screenshots

<table>
<tr>
<td width="50%"><img src="docs/landing.png" alt="Landing page"><br><sub><b>Landing</b>: the pitch and a live floor preview</sub></td>
<td width="50%"><img src="docs/app-home.png" alt="Floor overview"><br><sub><b>Floor</b>: occupancy, queue, average wait and tonight's revenue</sub></td>
</tr>
<tr>
<td><img src="docs/app-labor.png" alt="Labour page"><br><sub><b>Labour</b>: covers vs. staff by hour, with roster suggestions</sub></td>
<td><img src="docs/app-revenue.png" alt="Revenue page"><br><sub><b>Revenue</b>: what the week recovered, ready to send to the owner</sub></td>
</tr>
<tr>
<td><img src="docs/app-live.png" alt="Live camera page"><br><sub><b>Live camera</b>: connect a DVR, map tables on the feed</sub></td>
<td><img src="docs/app-cameras.png" alt="Cameras page"><br><sub><b>Cameras</b>: add Hikvision / Dahua / Axis cameras by IP</sub></td>
</tr>
</table>

<sub>Screenshots use the built-in demo house (Aangan, Bandra West). All figures shown are demo data.</sub>

## Architecture

```
 Browser (React 19 + Vite + Tailwind 4)
 ├── Floor / Queue / Labour / Revenue UI
 ├── vision/detector.ts ── TensorFlow.js COCO-SSD ── person boxes → table occupancy
 └── /api  ──────────────────────────────┐
                                         ▼
 API (Express 5, TypeScript via tsx)     server/index.ts
 ├── Auth: bcrypt + JWT, forgot / reset password
 ├── Restaurant, team, onboarding
 ├── Billing: Lumen Pay (local UPI / card) or Stripe Checkout in INR
 ├── Cameras: RTSP / snapshot URL builder, frame grabbing via ffmpeg  (server/cameras.ts)
 └── SQLite via node:sqlite  (server/db.ts → data/lumen.db)
```

## Run it locally

Requirements: **Node 22.5+** (uses the built-in `node:sqlite`). ffmpeg is only needed for real cameras.

```bash
git clone https://github.com/KaavyaGala546/Lumen-Ai.git
cd Lumen-Ai
cp .env.example .env
npm install
npm run dev          # API on :8787, web on :5173
```

Open <http://localhost:5173> and choose **Walk Aangan as GM**, or sign in with the demo account:

| Email | Password |
|---|---|
| `gm@aangan.in` | `AanganFriday1` |

The demo house is *Aangan, The Banyan, Bandra West*: 16 tables on the Dining plan, already paid.

### Payments

- **Without Stripe keys**, *Lumen Pay* runs locally. UPI IDs and cards are authorised in-app, only brand and last four digits are stored, and the full card number is discarded. Test UPI `gm@okhdfcbank`, test card `4242 4242 4242 4242` (PIN `400050`), declined card `4000 0000 0000 0002`.
- **With Stripe**, set `STRIPE_SECRET_KEY` (and `STRIPE_WEBHOOK_SECRET`) in `.env`. Checkout redirects to Stripe in INR with GST included and returns to `/billing/success`.

## Pricing model

Plans follow table count and are priced against an Indian F&B P&L, not a USD conversion. Prices exclude 18% GST.

| Plan | Tables | Cameras | Price |
|---|---|---|---|
| Cafe | up to 12 | 2 | ₹2,999 / month |
| Dining | up to 28 | 4 | ₹6,999 / month |
| House | up to 60 | 8 | ₹12,999 / month |
| Property | hotel F&B, multi-room | 16 | ₹24,999 / property / month |
| Chain | 3+ outlets | 8 | ₹9,999 / outlet / month |

## Project structure

```
server/            Express API, SQLite schema, camera integration
src/pages/         Landing, auth, onboarding, checkout, floor, live, labour, revenue, cameras, settings
src/components/    Floor map, table drawer, alert list, live stage, app shell
src/vision/        In-browser person detection (TensorFlow.js)
src/lib/           API client, plans, money/GST formatting
```

## Scripts

| Command | What it does |
|---|---|
| `npm run dev` | API (tsx watch) and Vite together |
| `npm run build` | Type-check and production build |
| `npm start` | Serve the production build from the API |
| `npm run lint` | oxlint |

---

<div align="center">
Built by <a href="https://github.com/KaavyaGala546">Kaavya Gala</a>
</div>
