# Golf App Product Plan (Amateur + Tournament + Betting + Voice)

## Vision
Build a mobile-first golf companion for amateur golfers that supports:
- **Casual and competitive rounds**.
- **Multiple game formats** (Wolf, Bingo Bango Bongo, 6-6-6, skins, Nassau, custom games).
- **Ryder Cup–style team events** with teams, pairings, handicap-adjusted scoring, and match play points.
- **Bet tracking and settlement** by game, hole, round, and event.
- **Voice-enabled score entry** to minimize phone interaction on course.

---

## Core User Types
1. **Weekend Golfer**
   - Wants easy score tracking, side games, and fair payouts.
2. **Group Organizer**
   - Sets up recurring games, handicaps, and formats for friend groups.
3. **Tournament Captain**
   - Runs Ryder Cup events with multiple rounds, teams, courses, and point systems.

---

## MVP Scope (Phase 1)

### 1) Player & Handicap Management
- Create players with:
  - Name
  - Optional GHIN / index value
  - Local group handicap override
  - Preferred tee
- Handicap model options:
  - Use stored index + course/slope/rating
  - Manual strokes per round
  - Match-level handicap allocation

### 2) Course Management
- Add custom courses or import common metadata:
  - Course name
  - Tee sets
  - Hole-by-hole pars and handicap stroke index
  - Course rating and slope
- Per-round setup:
  - Select course and tee
  - Weather/notes (optional)

### 3) Round Scoring
- Score entry per hole:
  - Strokes
  - Putts (optional)
  - FIR/GIR (optional)
  - Penalties (optional)
- Scoring views:
  - Gross
  - Net
  - Stableford (optional mode)
- Live leaderboard for current group

### 4) Game Engine (Prebuilt + Custom)
Prebuilt game templates:
- Wolf
- Bingo Bango Bongo
- 6-6-6 (formats rotate by 6-hole blocks)
- Skins
- Nassau

Custom game builder:
- Define unit of play: hole / 6-hole segment / 9 / 18 / match
- Define points rules:
  - Winner-take-all
  - Split ties
  - Carryovers
- Define handicap adjustment:
  - none / partial / full strokes
- Define payout model:
  - fixed per point
  - pooled pot split by points

### 5) Betting & Payouts
- Attach bets to round or specific game:
  - Amount
  - Stake type (per hole/per match/per point)
  - Presses / side bets support
- Live “who owes who” matrix
- Final settlement summary:
  - Net owed per player
  - Export/share summary

### 6) Voice-Enabled Score Entry
- Tap mic and say phrases like:
  - “Hole 7, Mike 5, Jen 4, Alex 6”
  - “Give me a bogey on 12”
  - “Start a press for the back nine”
- Required UX:
  - Real-time confirmation (“Recorded Jen 4 on Hole 7”)
  - Easy correction flow (“Change Jen to 5”)
  - Offline queue when signal is weak

---

## Ryder Cup Event Module (Phase 2)

### Event Configuration
- Create tournament:
  - Name, dates, location
  - Team A / Team B rosters
  - Captains
  - Courses and rounds
- Define schedule blocks:
  - Day 1 AM foursomes
  - Day 1 PM four-ball
  - Day 2 singles

### Match Setup
- Build pairings per session
- Format per match:
  - Match play
  - Best ball
  - Alternate shot
- Handicap application options by format
- Point values:
  - 1 point per match
  - Half points for ties
  - Optional weighted matches

### Live Tournament Scoring
- Hole-by-hole match status (“2 up through 11”)
- Session points and cumulative team total
- Clinch scenarios and projected outcomes

### Event Reporting
- Player records (W-L-H)
- Team points by format/day
- Exportable recap with payouts and awards

---

## System Design (Suggested)

### Client
- **React Native (Expo)** for iOS + Android.
- Local-first storage for on-course reliability (SQLite/WatermelonDB/Realm).
- Voice support via native speech-to-text APIs.

### Backend
- **PostgreSQL** data model.
- API layer (Node/TypeScript with NestJS or Fastify).
- Real-time updates (WebSockets) for live leaderboards.
- Auth options:
  - Email/password
  - Apple/Google sign-in

### Key Services
- **Game Rules Engine**: computes points, winners, carries, presses.
- **Handicap Engine**: resolves strokes by course + tee + format.
- **Betting Ledger**: immutable ledger entries and settlement balances.
- **Voice Parser**: intent extraction + score validation pipeline.

---

## Suggested Data Model (High-Level)
- users
- groups
- players
- courses
- tees
- holes
- rounds
- round_players
- hole_scores
- game_templates
- game_instances
- game_rules
- game_results
- bets
- bet_entries
- payouts
- events
- event_teams
- event_sessions
- event_matches
- match_scores

---

## UX Priorities
1. **Fast entry in < 10 seconds per hole**.
2. **One-screen current hole view** with quick player chips.
3. **Undo/easy corrections** without data loss.
4. **Readable sunlight mode** and large touch targets.
5. **No-network reliability** with later sync.

---

## Security & Trust
- Ledger-style history for all score and bet changes.
- Role permissions (captain, admin, scorer, viewer).
- Anti-cheat transparency: change logs with timestamp + editor.

---

## Monetization Ideas
- Free tier:
  - Basic rounds and a few game templates.
- Premium subscription:
  - Full custom game builder
  - Ryder Cup events
  - Advanced stats
  - Voice automation and exports
- Group/event pass for single tournament weekends.

---

## 12-Week Build Roadmap

### Weeks 1–2
- Product requirements
- Data model + API contracts
- Design system + clickable prototypes

### Weeks 3–5
- Auth + players + courses + rounds
- Hole scoring and live leaderboard

### Weeks 6–7
- Prebuilt game templates (Wolf, BBB, 6-6-6, Skins)
- Betting ledger + settlement view

### Weeks 8–9
- Custom game builder v1
- Rules engine abstraction

### Weeks 10–11
- Ryder Cup module v1 (teams, sessions, matches, points)

### Week 12
- Voice score entry v1 + QA hardening + beta launch

---

## Acceptance Criteria for MVP
- User can create round with 4 players and complete 18-hole scoring.
- User can run at least 3 prebuilt side games in one round.
- App calculates net scores correctly using selected handicap method.
- Bets settle to a final per-player owed amount with export.
- Voice can capture at least 85% of common score phrases with correction flow.
