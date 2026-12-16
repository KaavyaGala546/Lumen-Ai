<div align="center">

# Lumen

**Floor intelligence for Indian restaurants and hotel F&B**

Lumen turns the CCTV a restaurant already owns into a live floor map. It tells the team which table has waited too long, which one needs a reset, and when to add or cut staff.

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

## Contents

- [The problem](#the-problem)
- [Capabilities](#capabilities)
- [Architecture](#architecture)
- [Table lifecycle](#table-lifecycle)
- [Screenshots](#screenshots)
- [Technology](#technology)
- [Getting started](#getting-started)
- [Pricing model](#pricing-model)
- [Project structure](#project-structure)

## The problem

On a busy Friday a host cannot see every table. Guests wait five minutes for a menu, dirty tables sit while the waitlist grows, and the roster is built on last month's guess. Lumen watches the floor continuously and reduces it to a short queue of actions.

## Capabilities

| Area | What Lumen does |
|---|---|
| **Live floor** | Tracks every table through its service cycle with a timer, and raises an alert when a guest has waited past the threshold. |
| **Action queue** | One prioritised list of next steps (*Send busser*, *On my way*, *Mark ready*), so the host acts instead of scanning the room. |
| **Computer vision** | Person detection runs in the browser with TensorFlow.js (COCO-SSD on MobileNet v2). Tables are zones drawn on the feed, and occupancy drives the floor state. |
| **Existing CCTV** | Builds RTSP and snapshot URLs for Hikvision, CP Plus, Uniview, Dahua and Axis. The API pulls frames with ffmpeg on the same LAN, so no new hardware is needed. |
| **Labour planning** | Compares covers with on-floor staff by hour and suggests roster changes, for example "add two waiters 6:30 to 8:45". |
| **Revenue** | Reports covers recovered, turns recaptured and walk-outs prevented, summarised for the owner. |
| **Complete SaaS flow** | Sign-up, onboarding (restaurant or hotel, tables, cameras), plan recommendation, INR checkout with 18% GST, team management and password reset. |

## Architecture

```mermaid
flowchart LR
    subgraph LAN["Restaurant network"]
        CCTV["Existing CCTV / DVR<br/>Hikvision, CP Plus, Uniview,<br/>Dahua, Axis"]
    end

    subgraph API["API: Express 5 + TypeScript"]
        CAMS["cameras.ts<br/>RTSP and snapshot URLs,<br/>frame grab via ffmpeg"]
        AUTH["Auth<br/>bcrypt + JWT"]
        ORG["Restaurant, team,<br/>onboarding"]
        BILL["Billing<br/>Stripe Checkout or Lumen Pay"]
        DB[("SQLite<br/>node:sqlite")]
    end

    subgraph WEB["Browser: React 19 + Vite"]
        DET["vision/detector.ts<br/>TensorFlow.js COCO-SSD"]
        ZONES["vision/zones.ts<br/>people to table occupancy"]
        FLOOR["FloorContext<br/>table state machine"]
        VIEWS["Floor, Queue, Labour,<br/>Revenue views"]
    end

    CCTV -- "RTSP / HTTP snapshot" --> CAMS
    CAMS -- "GET /api/cameras/:id/frame" --> DET
    DET --> ZONES --> FLOOR --> VIEWS
    VIEWS -- REST --> AUTH
    VIEWS -- REST --> ORG
    VIEWS -- REST --> BILL
    AUTH --> DB
    ORG --> DB
    BILL --> DB
    CAMS --> DB
```

Video is not uploaded anywhere for analysis: frames are fetched on the local network and inference runs in the manager's browser. A laptop webcam can stand in for a CCTV feed during demos.

## Table lifecycle

Each table moves through a state machine in `src/state/FloorContext.tsx`. Alerts fire on the transitions that cost money: a party nobody has greeted, and a table left dirty while guests wait.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Ready
    Ready --> Occupied: party detected
    state Occupied {
        direction LR
        Seated --> Awaiting: no greet within threshold
        Seated --> Dining: server visit
        Awaiting --> Dining: server arrives
        Check
        Lingering
    }
    Occupied --> Dirty: table empties
    Dirty --> Bussing: busser assigned
    Bussing --> Ready: reset complete
```

## Screenshots

<table>
<tr>
<td width="50%"><img src="docs/landing.png" alt="Landing page"><br><sub><b>Landing</b>: product pitch with a live floor preview</sub></td>
<td width="50%"><img src="docs/app-home.png" alt="Floor overview"><br><sub><b>Floor</b>: occupancy, queue, average wait and revenue for the night</sub></td>
</tr>
<tr>
<td><img src="docs/app-labor.png" alt="Labour page"><br><sub><b>Labour</b>: covers against staff by hour, with roster suggestions</sub></td>
<td><img src="docs/app-revenue.png" alt="Revenue page"><br><sub><b>Revenue</b>: weekly recovery summary for the owner</sub></td>
</tr>
<tr>
<td><img src="docs/app-live.png" alt="Live camera page"><br><sub><b>Live camera</b>: connect a DVR and map tables on the feed</sub></td>
<td><img src="docs/app-cameras.png" alt="Cameras page"><br><sub><b>Cameras</b>: add cameras by brand and IP</sub></td>
</tr>
</table>

<sub>Screenshots use the built-in demo restaurant (Aangan, Bandra West). All figures shown are demo data.</sub>

## Technology

| Layer | Choice | Reason |
|---|---|---|
| Frontend | React 19, TypeScript, Vite, Tailwind CSS 4 | Fast iteration and a typed model of the floor |
| Vision | TensorFlow.js, COCO-SSD (MobileNet v2) | Runs on the manager's device: no GPU server, no video upload |
| API | Express 5, TypeScript (tsx) | One small service for auth, billing and camera access |
| Storage | SQLite through the built-in `node:sqlite` | Zero-dependency persistence for a single venue |
| Cameras | ffmpeg, vendor RTSP and snapshot URL formats | Works with the DVRs Indian restaurants already have |
| Payments | Stripe Checkout in INR, or a local mock processor | Real billing when keys are set, a complete demo when they are not |

## Getting started

**Requirements:** Node 22.5 or later (for `node:sqlite`). ffmpeg is needed only for real cameras.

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

The demo restaurant is *Aangan, The Banyan, Bandra West*: 16 tables on the Dining plan, already paid.

### Payments

- **Without Stripe keys**, *Lumen Pay* runs locally. UPI IDs and cards are authorised in the app; only the brand and last four digits are stored. Test UPI `gm@okhdfcbank`, test card `4242 4242 4242 4242` (PIN `400050`), declined card `4000 0000 0000 0002`.
- **With Stripe**, set `STRIPE_SECRET_KEY` and `STRIPE_WEBHOOK_SECRET` in `.env`. Checkout redirects to Stripe in INR with GST included and returns to `/billing/success`.

### Scripts

| Command | Purpose |
|---|---|
| `npm run dev` | API (tsx watch) and Vite together |
| `npm run build` | Type-check and production build |
| `npm start` | Serve the production build from the API |
| `npm run lint` | oxlint |

## Pricing model

Plans scale with table count and are priced against an Indian F&B P&L rather than converted from USD. Prices exclude 18% GST.

| Plan | Tables | Cameras | Price |
|---|---|---|---|
| Cafe | up to 12 | 2 | INR 2,999 / month |
| Dining | up to 28 | 4 | INR 6,999 / month |
| House | up to 60 | 8 | INR 12,999 / month |
| Property | hotel F&B, multi-room | 16 | INR 24,999 / property / month |
| Chain | 3 or more outlets | 8 | INR 9,999 / outlet / month |

## Project structure

```
server/
  index.ts          REST API: auth, restaurant, team, billing, cameras
  cameras.ts        vendor URL builders and ffmpeg frame capture
  db.ts             SQLite schema and queries
src/
  pages/            landing, auth, onboarding, checkout, floor, live, labour, revenue, cameras, settings
  components/       floor map, table drawer, alert list, live stage, app shell
  state/            auth context and the floor state machine
  vision/           in-browser person detection and table zones
  lib/              API client, plans, money and GST formatting
```

---

<div align="center">
<sub>Designed and built by <a href="https://github.com/KaavyaGala546">Kaavya Gala</a></sub>
</div>
