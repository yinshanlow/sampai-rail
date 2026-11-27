# Sampai

**Get to the office on time.** A Klang Valley public transport app for working adults.

## At a glance

**What it is:** a research prototype that helps commuters in the Klang Valley (KV, the Kuala
Lumpur metro area) get to work when trains let them down. It pairs group carpooling with the
tools needed to ride the Rapid KL network, and every number on screen says where it came from.

**Who it's for:** working adults who commute by rail and bus in the Klang Valley.

**Main features**
- **Carpool inside groups** you belong to (campus, employer, neighbourhood, line regulars),
  with *Right now*, *Regular* and a *disruption surge* when a line goes down
- **Journey planner** across rail, bus and walking
- **Live bus tracking** from the official realtime feed
- **Timetables and first/last train** per station
- **Community rail status**: commuters report delays and an engine turns them into a line status
- **Reliability record** set against the operator's published figures
- **Provenance badges** (`OFFICIAL`, `COMMUNITY`, `DERIVED`, `SEEDED`) on every number
- **Four AI components** (AI-1 to AI-4): disruption detection, free-text triage, network
  impact, carpool matching

**Tech stack:** Next.js 16 (App Router, API routes), React 19, TypeScript, Tailwind CSS 4,
Leaflet maps, SQLite via Node's built-in `node:sqlite`, `gtfs-realtime-bindings`. Open data
from data.gov.my. No API keys, no Docker, no cloud account.

**Run it:** `npm install && npm run dev` (details in [Run it](#run-it)).

### Local terms used below

| Term | Meaning |
|---|---|
| **KV** | Klang Valley, the Kuala Lumpur metropolitan area |
| **Rapid KL** | The public transport brand run by Prasarana: LRT Kelana Jaya, LRT Ampang / Sri Petaling, MRT Kajang and the other urban rail lines, plus Rapid KL buses and MRT feeder buses |
| **Prasarana** | The operator behind Rapid KL, and publisher of its GTFS feeds |
| **GTFS Static** | General Transit Feed Specification: a standard zip of stops, routes and timetables |
| **GTFS-Realtime** | The live companion format. In KV it only exists for buses (vehicle positions); trains have no realtime feed |
| **MyRapid PULSE** | The operator's official app. Sampai brings back what it removed (timetables, first/last train, moving/stationary bus indicator) |
| **MKBF** | Mean kilometres between failures, the operator's published reliability figure |
| **OD** | Origin-destination: station-to-station trip counts |
| **BM / Manglish** | Bahasa Melayu, and the everyday mix of Malay and English |

## What it does

Sampai is built around two things.

### 1. Carpool: the main feature, always on

- Rides live inside **groups** you belong to (campus, employer, neighbourhood, line regulars,
  events). The group-as-trust mechanic is borrowed from Flyte, credited in DECISIONS.md.
- **Group feed:** rides forming, with one-tap join.
- **Regular** mode: matches recurring commutes into stable crews ahead of time.
- **Right now** mode: for the stranded.
- **Disruption surge:** connects the two the moment a line dies.
- Sampai never books rides or touches money. Riders split a licensed Grab (LEGAL.md).

### 2. Everything needed to ride the network

- A multimodal journey planner.
- Live bus tracking, the only official realtime data KV transit has, with moving/stationary shown.
- Timetables and first/last train (the things MyRapid PULSE deleted).
- An interactive rail map.
- Community rail status, the only possible live rail source, because no official feed exists.
- An honest reliability record set against the operator's published figures.

### Provenance badges

Built as a research prototype. Every number in the UI carries a provenance badge:

| Badge | Meaning |
|---|---|
| `OFFICIAL` | From an operator or government source (cited) |
| `COMMUNITY` | From commuter reports (live but unverified) |
| `DERIVED` | Computed by this app from open data. The arithmetic is disclosed in-app |
| `SEEDED` | Demo data for this prototype, clearly flagged in the DB and UI |

## How it fits together

Open data is fetched once on the server and cached on disk, so the app never calls the
upstream API per user. Commuter reports and carpool activity live in a local SQLite file.

```mermaid
flowchart LR
  subgraph Sources["Open data, data.gov.my (no API key)"]
    GR["GTFS Static: Rapid Rail KL"]
    GB["GTFS Static: Rapid Bus KL"]
    RH["ridership_headline: daily trips per line"]
    OD["Rapid Rail OD file, 183 MB (optional)"]
    RT["GTFS-Realtime: bus and MRT feeder positions"]
  end

  subgraph Fetch["Fetch and cache (server side)"]
    FD["scripts/fetch-data.ts (runs before npm run dev)"]
    FO["scripts/fetch-od.ts (npm run fetch:od)"]
    RC["lib/realtime.ts: in-memory cache, 45 s minimum per feed"]
    Files[("data/: GTFS, ridership, OD aggregate")]
  end

  People["Commuter reports, carpool actions"]
  Seed["Seed script: SEEDED demo rows"]
  DB[("SQLite data/sampai.db: reports, incidents, rooms, groups")]

  subgraph App["Next.js app"]
    API["API routes (app/api)"]
    Engines["lib/: status + AI-1, triage AI-2, impact AI-3, match AI-4, planner, schedule"]
  end

  Screens["Screens: Carpool, Plan, Now, Report, Line, Station, Profile, Record, Why"]

  GR --> FD
  GB --> FD
  RH --> FD
  OD --> FO
  FD --> Files
  FO --> Files
  RT --> RC
  People --> API
  Seed --> DB
  API <--> DB
  Files --> Engines
  RC --> API
  API <--> Engines
  API --> Screens
```

## Run it

```bash
npm install
npm run dev
```

That's it: no API keys, no Docker, no cloud account. Scripts run `.ts` files directly with
Node and use the built-in `node:sqlite`, so use a recent Node.js release.

- **First run downloads real data.** `npm run dev` triggers `predev` (`fetch:data`), which
  downloads the real GTFS Static feed and real daily ridership from data.gov.my (~2 MB total).
- **API limit respected.** data.gov.my allows 4 requests per minute, so data is fetched
  server-side once and cached in `data/cache/`.
- **Demo scenario.** On first launch the app seeds a demo scenario modelled on the real
  24 February 2026 Kelana Jaya incident.

Optional extras:

```bash
npm run replay     # replay the demo scenario LIVE through the API (~2.5 min):
                   # watch Kelana Jaya escalate Normal → Reports coming in → Confirmed,
                   # driven by the real clustering engine, and the push poll fire
npm run fetch:od   # download + aggregate the 183 MB station-pair OD dataset (powers AI-3;
                   # until run, impact panels honestly say Unknown and why)
npm run seed       # re-create the demo scenario
npm run seed:clear # remove ALL seeded rows and measure from zero
```

If a data download fails, the app says so in the UI and renders `Unknown`. It never silently
falls back to fake data.

## What's real vs seeded

**Real, always:**
- Station names, line colours and topology (GTFS Static, Prasarana)
- Daily ridership 2019 to present (`ridership_headline`, CC BY 4.0)
- The weekday/weekend computation
- MKBF and official disruption counts (cited in-app)
- The OD aggregate, if fetched

**Seeded, flagged:**
- ~20 demo reports (EN/BM/Manglish) and one late official notice
- 12 demo user profiles, 4 demo carpool rooms, demo seekers
- Seeded users auto-accept compatible carpool matches so the flow is demoable solo. This is
  labelled in the UI.

**Community:** anything you report yourself.

## The screens

| Screen | What it shows |
|---|---|
| **Carpool** | Group feed front door · Right now · Regular · My crew |
| **Plan** | Multimodal journey planner |
| **Now** | Status board + live bus map |
| **Report** | 15-second yes/no, no account |
| **Line** / **Station** | Timetables, first/last train, reliability, impact |
| **Profile** | Tiered identity, rich profile, consents, data rights |
| **Record** | Our measurement vs their publications |
| **Why** | The evidence and verified absences |

## The four AI components

| | Method | Baseline it must beat | Where shown |
|---|---|---|---|
| AI-1 | DBSCAN over station-topology × time; NO-reports count against; reliability-weighted | 3+ reports/10 min at one station | Line screen, side by side |
| AI-2 | Free-text triage (BM/EN/Manglish), swappable LLM provider with deterministic offline fallback | the offline keyword matcher IS the no-key path | Line screen, provider labelled |
| AI-3 | GTFS network graph + real OD demand → affected trips, no-alternative pairs, stranding score | none (descriptive model; limits stated) | Line + Record screens |
| AI-4 | Constrained matching: hard filters, soft ranking, waiting-time urgency. **Optimisation, not ML** | greedy FCFS exact-destination match | Carpool deck, baseline pick shown |

More detail on each component is in [AI_AND_DATA.md](AI_AND_DATA.md).

### How a line's status escalates (AI-1)

Each line has one of four statuses, defined in `lib/status.ts`. Status is recomputed from the
last 45 minutes of reports on every request, so a line can skip a step.

```mermaid
stateDiagram-v2
  state "Normal" as Normal
  state "Reports coming in" as Reports
  state "Confirmed disruption" as Confirmed
  state "Recovering" as Recovering

  [*] --> Normal
  Normal --> Reports: a YES report in the last 20 min, or a report cluster
  Reports --> Confirmed: cluster from 2+ devices, confidence at least 0.35, fresh YES
  Confirmed --> Reports: evidence weakens
  Reports --> Normal: reports age out
  Confirmed --> Recovering: no YES for 20 min and 2+ NO reports in 12 min
  Recovering --> Confirmed: fresh YES cluster
  Recovering --> Normal: reports age out, incident resolved

  note right of Reports
    Anti-abuse gate: never escalates past here
    unless reports come from 2+ distinct devices
  end note
  note right of Confirmed
    Fires the carpool disruption surge
    and AI-2 summarises the likely cause
  end note
```

- **Confidence** grows with reliable reports, distinct stations and distinct devices, and
  shrinks with contradicting NO reports. The formula is shown in the UI.
- **Reporter reliability:** each device is weighted 0.25 to 1.5 by how often it agreed with
  past consensus. It down-weights, never bans.

### How carpool matching works (AI-4)

Based on `lib/ai/match.ts` and `lib/carpool.ts`. Hard filters remove candidates, soft signals
rank the rest, and waiting time widens the search.

```mermaid
flowchart TD
  S["Seeker: station, destination area, party size, room preference"] --> C["Candidates on the same line: other seekers and forming rooms"]
  W["Waiting 15+ min"] -.->|"widens search"| F1
  C --> F1{"Station within 1 stop? (2 stops after 15 min waiting)"}
  F1 -- no --> X["Filtered out (hard fail)"]
  F1 -- yes --> F2{"Party fits the seats left? (car of 4, a party is never split)"}
  F2 -- no --> X
  F2 -- yes --> F3{"Room rules met? (women-only and employer rooms)"}
  F3 -- no --> X
  F3 -- yes --> R["Soft ranking, weighted sum capped at 1"]
  R --> R1["Destination overlap (primary, 0.45)"]
  R --> R2["Shared group (verified 0.30, open 0.22)"]
  R --> R3["Trust: completion rate, rating, verified phone"]
  R --> R4["Small bonuses: same employer, station closeness, language, mood, music, walking"]
  R1 --> L["Ranked cards with reasons, beside the baseline pick (greedy FCFS)"]
  R2 --> L
  R3 --> L
  R4 --> L
  L --> D{"Both sides accept?"}
  D -- yes --> Room["Room forms, riders split a Grab"]
  D -- no --> Next["Next card"]
```

- **Women-only rooms** need a woman with a verified phone and at least 1 completed carpool.
- **Employer rooms** need a verified email domain that matches the room.
- **The model ranks, the person decides.** Nobody is placed in a car without both sides agreeing.
- **Known limit:** destination "distance" is word overlap between area names, not geometry,
  because the no-API-key build has no geocoder (see LIMITATIONS.md).

## Docs

[DECISIONS.md](DECISIONS.md) · [AI_AND_DATA.md](AI_AND_DATA.md) · [LEGAL.md](LEGAL.md) ·
[PRIVACY.md](PRIVACY.md) · [LIMITATIONS.md](LIMITATIONS.md) · [EVIDENCE.md](EVIDENCE.md)
