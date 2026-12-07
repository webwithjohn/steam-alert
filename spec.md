# Soccer Steam Alerts — Technical Specification

Dec 1, 2026 · @John Bouakhasith

## Overview

The app watches soccer odds for sharp price moves and alerts the owner when a recreational book has not yet followed. That lag is the only part of a steam move that can still be bet at an old price. Other moves are reported as market context.

**Assumptions carried over from the +EV scanner spec**

- Personal tool for one user, built so it can become a paid Telegram/Discord product later.
- Soccer only: top five European leagues plus the Champions League (list in config).
- Delivery: Telegram and web push, a web dashboard, SMS for the strongest alerts.
- Same stack, database and poller as the +EV scanner. Built alone, this spec stands on its own; built together, both share one data pipeline.

**In scope for v1**

- Pre-match moves in 1X2, Asian handicap and goal totals (main lines).
- Three alert types: lagging-book (actionable), market-wide steam (context), and slow drift (daily digest).
- A line-movement history per match, and stats on how long each book takes to follow a sharp move.

**Out of scope for v1**

- In-play moves. The API's in-play refresh is too slow for live steam.
- Corners and BTTS. Sharp coverage is thin, so moves there are hard to confirm.
- Reverse line movement. It needs public betting-percentage data, which The Odds API does not provide.
- Automatic bet placement.

**Success criteria**

- A backtest on historical snapshots shows soft books lag sharp moves by longer than the poll interval often enough to produce actionable alerts (target: at least a few per match week).
- Actionable alerts show positive average closing-line value (CLV) after 200+ alerts.
- Fewer than 10% of alerts are reversed within 15 minutes (false steam).
- Running cost stays under about $150 a month.

## Data source and latency limits

The Odds API refreshes pre-match odds about every 5 minutes, faster in the hours before kickoff, so the app cannot catch the first seconds of a move. It is built around the window after the sharp books move and before the soft books follow.

| Fact (from The Odds API docs) | Consequence for the design |
| --- | --- |
| Pre-match odds update about every 5 minutes; the interval shortens several hours before kickoff; some bookmakers update more slowly | Polling faster than the refresh adds cost, not data. The poller adapts to the observed refresh rate |
| In-play odds update about every 40 seconds | Too slow for live steam; in-play is out of scope |
| Each market carries a `last_update` timestamp | Move timing uses the book's timestamp, not the poll time |
| `/odds` costs markets × regions per call; `/events` is free | One call per league covers all its matches; budget scales with league count and poll rate |
| Historical snapshots go back to June 2020 at 5-minute intervals (paid plans) | Lag between sharp and soft books can be measured before any alert code is written |

**Bookmaker roles**

- **Sharp leaders:** Pinnacle (region `eu`) and Betfair Exchange (region `uk`). A move must start here to count as steam.
- **Followers / targets:** books the user can legally bet with, for example DraftKings, FanDuel, BetMGM and Caesars (region `us`). Configurable.
- **Market breadth:** every other book returned, used only to judge whether a move is market-wide.

**Markets:** `h2h` (soccer includes the draw), `spreads` (Asian handicap) and `totals`, requested together on `/v4/sports/{sport}/odds` with `regions=eu,uk,us`.

Sources: [update intervals](https://the-odds-api.com/sports-odds-data/update-intervals.html), [API v4 guide](https://the-odds-api.com/liveapi/guides/v4/), [market keys](https://the-odds-api.com/sports-odds-data/betting-markets.html), [pricing](https://the-odds-api.com/).

## Architecture

One Python worker polls, detects and alerts; a small API and dashboard read the same database. Each poll runs the full pipeline below in a few seconds.

&#91;embedded content: detection pipeline · poll, detect, confirm, classify, alert\]

The detector writes every move to Postgres whatever its outcome, so the dashboard and the lag study see noise and market moves as well as alerts.

**Stack**

| Layer | Choice | Why |
| --- | --- | --- |
| Worker | Python 3.12, `httpx` (async), APScheduler, NumPy | Same code as the +EV scanner; good numerics |
| Database | Postgres 16, managed (e.g. Neon, Supabase or Railway) | Time-series snapshots plus relational data |
| API | FastAPI with SSE | Shares domain code with the worker |
| Dashboard | Next.js PWA, a charting library for line history | Mobile-first; web push |
| Alerts | Telegram Bot API, Web Push (VAPID), Twilio SMS | Telegram supports editing a sent message, used for “closed” updates |
| Hosting | Worker + API on Fly.io or Railway; dashboard on Vercel | Low fixed cost for one user |

## Polling schedule and credit budget

The planned schedule uses about 490K credits a month, so v1 needs the 5M plan ($119/month). Polling is densest in the 90 minutes before kickoff, when confirmed lineups drive the biggest soccer moves.

**Polling tiers** (per league, set by its nearest upcoming match)

| Window before kickoff | Poll interval | Why |
| --- | --- | --- |
| More than 48 h | Not polled | Prices thin and slow |
| 6–48 h | 15 min | Catches drift and early team news |
| 90 min–6 h | 3 min | Sharp money increases |
| Final 90 min | 1 min, or the observed refresh rate if slower | Lineup announcements; most steam |
| Kickoff | Final snapshot saved as the closing line | Used to grade alerts |

**Adaptive interval.** The poller tracks how often Pinnacle's `last_update` actually changes for each league. If the API refreshes every 2 minutes, polling every minute wastes half the calls, so the interval is raised to match. The free `/events` call runs every 6 hours to refresh fixtures.

**Monthly budget estimate**

| Tier | Assumption per league per week | Calls |
| --- | --- | --- |
| 6–48 h | \~100 h at 15 min | \~400 |
| 90 min–6 h | \~30 h at 3 min | \~600 |
| Final 90 min | \~18 h at 1 min (3 match days × \~4 kickoff slots) | \~1,080 |
| **Per league** | \~2,080 calls × 9 credits (3 markets × 3 regions) | **\~18.7K credits** |

Six leagues × 18.7K ≈ 112K credits a week, or about 490K a month. The governor reads `x-requests-remaining` after each call and slows the 6–48 h tier first if the month's projection passes 90% of quota. It never slows the final-90-minute tier.

**Shared with the +EV scanner.** Both apps request the same featured markets and regions, so one poller serves both. Running them together costs little more than steam alone.

## Move detection

A move is a change in a book's vig-free probability for one outcome, measured in percentage points over a fixed time window. Probability is used instead of raw odds because the same 0.05 odds change means far more at 1.50 than at 5.00.

**1. Normalize.** Prices are grouped by match key `(event_id, market_family, outcome, line)`, using the same normalization as the +EV spec. Home/away come from the event's `home_team` / `away_team`, and handicap lines are stored from the home side in quarter-goal units.

**2. Remove the vig per book.** Each book's own prices for all sides of a market are devigged with the power method (qᵢ = 1/dᵢ, find k so that Σqᵢᵏ = 1). A move is then the change in that book's own vig-free probability, so a book widening or tightening its margin is not mistaken for a move.

**3. Measure the move.** For each sharp book and match key:

```latex
\Delta_{w} = p_{\text{now}} - p_{\text{now} - w}, \qquad w \in \{5\text{ min},\ 15\text{ min},\ 24\text{ h}\}
```

Times come from the book's `last_update`, and the reference price is the last snapshot at or before now − w.

**4. Main-line changes.** In Asian handicap and totals, books often move the line instead of the price (home −0.5 becomes −0.75). Each main-line change of a quarter goal or more is recorded as a line-move event and counts as a move on its own. Where the old line is still quoted, the probability change at that line is measured too.

**5. Confirm.** A sharp move is confirmed when:

- Pinnacle moves at least the threshold T in the 15-minute window, **and**
- Betfair moves the same direction by at least T/2 within the same window, or has no price (alert carries a “single-source” label).
- A move reversed by more than half within the next poll is downgraded to noise and not alerted.

**6. Starting thresholds** (all in config; tuned by the backtest)

| Market | T, sharp move (15 min) | Lag threshold for a target book | Drift (24 h) |
| --- | --- | --- | --- |
| 1X2 | 3.0 points | 2.0 points from new fair | 5.0 points |
| Asian handicap | 3.0 points, or any quarter-goal line move | 2.0 points, or line still at the old value | 5.0 points |
| Goal totals | 3.0 points, or any quarter-goal line move | 2.0 points, or line still at the old value | 5.0 points |

**7. Classify.** After a confirmed sharp move, the classifier checks every target book (rules for each type in Alerts):

- **Lagging book:** target price unchanged since before the move, and its implied probability is at least the lag threshold away from the new sharp fair price, in the bettor's favour.
- **Market-wide steam:** at least 60% of all books with prices have moved the same direction by T/2 or more within 15 minutes.
- **Drift:** a 24-hour change past the drift threshold without a confirmed 15-minute move.

**Context tag.** Moves in the final 75 minutes are tagged “likely team news,” since that is when confirmed lineups are usually published.

## Alerts

Only lagging-book alerts interrupt the user. Market-wide steam is sent silently, and drift arrives as one daily digest.

| Alert type | Trigger | Channels | Urgency |
| --- | --- | --- | --- |
| Lagging book | Confirmed sharp move + a target book still at the old price | Telegram (with sound), web push; SMS if EV ≥ 5% and kickoff within 6 h | Act within minutes |
| Market-wide steam | Confirmed move followed by 60%+ of books | Telegram (silent), dashboard feed | Context only |
| Drift | 24 h change past the drift threshold | Daily digest at 09:00 local, dashboard | Background |

**Lagging-book alert example**

```
STEAM · lagging book  |  Arsenal v Chelsea (EPL, Sat 12:30)
Arsenal to win: Pinnacle 46.0% -> 50.5% in 9 min (Betfair confirms)
DraftKings still 2.10 (+110)  ·  EV vs new fair: +6.1%
Stake: ¼ Kelly = $14  ·  tag: likely team news  ·  price age 40s
```

EV is computed against the new sharp fair probability: 0.505 × 2.10 − 1 = +6.1%. Stake uses the same quarter-Kelly rule and caps as the +EV spec.

**Market-wide steam example**

```
Market move · Chelsea drifting  |  Arsenal v Chelsea
Chelsea to win: Pinnacle 34.5% -> 30.0% in 12 min; 9 of 12 books followed
No target book lagging.
```

**Rules**

- **One alert per move.** A move is identified by match key and the time it was confirmed. Follow-up polls update the same Telegram message instead of sending new ones.
- **Gone edits.** When the lagging book moves, the message is edited to “CLOSED after 3m 40s”. This builds the lag record without extra noise.
- **Throttle.** At most 20 lagging alerts an hour; further moves queue on the dashboard.
- **Quiet hours.** User-set window (default 23:00–07:00 local); only silent Telegram messages go out.
- **Filters.** Minimum move size, minimum EV, leagues, markets and target books, stored in user settings.

## Data model

Postgres 16, partitioned price history, and `user_id` on every per-person table. The first five tables are identical to the +EV scanner's, so both apps can share one database.

| Table | Key columns | Purpose |
| --- | --- | --- |
| `leagues` | `sport_key`, `enabled`, `poll_override` | Competitions watched |
| `events` | `id`, `sport_key`, `home_team`, `away_team`, `commence_time` | One row per match |
| `bookmakers` | `key`, `region`, `role` (`sharp` / `target` / `breadth`) | Who leads, who is bet, who counts toward breadth |
| `price_snapshots` | `event_id`, `bookmaker_key`, `market_family`, `outcome`, `line_q`, `price`, `book_updated_at`, `fetched_at` | Change-only price history, partitioned by month |
| `current_prices` | Same key, latest values | Fast lookup each poll |
| `devig_snapshots` | match key, `bookmaker_key`, `vigfree_prob`, `margin`, `book_updated_at` | Each book's vig-free probability over time; feeds move detection |
| `line_moves` | `event_id`, `market_family`, `bookmaker_key`, `old_line_q`, `new_line_q`, `at` | Main-line changes |
| `moves` | `id`, match key, `window`, `p_from`, `p_to`, `delta`, `confirmed_by` (jsonb), `type` (`lagging` / `market` / `drift` / `noise`), `confirmed_at`, `context_tag` | Every detected move |
| `lags` | `move_id`, `bookmaker_key`, `followed_at` (nullable), `lag_seconds`, `price_at_move` | How long each target book took to follow |
| `alerts` | `id`, `move_id`, `user_id`, `channel`, `message_ref`, `sent_at`, `closed_at` | What was sent, and the Telegram message to edit |
| `alert_outcomes` | `alert_id`, `closing_fair_prob`, `clv`, `move_held` (bool) | Grading after kickoff |
| `bets` | `id`, `user_id`, `alert_id`, `bookmaker_key`, `price_taken`, `stake`, `result`, `pnl`, `clv` | Bets placed from alerts |
| `users` | `id`, `telegram_chat_id`, `phone`, `push_subscription`, `bankroll`, `settings` (jsonb) | One row in v1 |
| `api_usage` | `called_at`, `sport_key`, `cost`, `remaining` | Budget governor input |

`lags` is the key research table. Its distribution per book and league decides whether lagging-book alerts are worth sending at all (see Measuring value).

## Dashboard

A mobile-first Next.js app with four views, fed live by a server-sent events (SSE) stream from the FastAPI backend.

1. **Move feed.** Newest moves first: match, kickoff countdown, market, sharp probability before and after, move size, confirming sources, type badge (lagging / market / drift), and for lagging moves the stale book, its price, EV and seconds since the move. Lagging rows stay pinned until the book follows. A “Log bet” button pre-fills the bet form.
2. **Match chart.** Each book's vig-free probability for an outcome over the last 48 hours on one line chart, sharp books highlighted. Detected moves are marked on the timeline, and line changes are shown as steps.
3. **Lag stats.** For each target book: share of sharp moves followed within 1, 5 and 15 minutes, and the median lag in seconds, by league and market. This view tells the user where alerts can actually be acted on.
4. **Performance and settings.** Alert counts by type, CLV of lagging alerts, bet log with P&L. Settings for thresholds, books, leagues, channels, quiet hours, bankroll and Kelly fraction. A health panel shows last poll per league, observed refresh interval and credits remaining.

**Backend endpoints** (FastAPI)

| Method and path | Purpose |
| --- | --- |
| `GET /api/moves?type=&since=` | Move feed with filters |
| `GET /api/stream` | SSE: new moves, lag closures |
| `GET /api/events/{id}/history?market=&outcome=` | Chart data per book |
| `GET /api/lags?book=&league=&market=` | Lag statistics |
| `GET /api/performance` | CLV and alert stats |
| `POST /api/bets`, `PATCH /api/bets/{id}` | Log and settle bets |
| `GET` / `PUT /api/settings` | User settings |
| `POST /api/push/subscribe` | Web-push registration |
| `GET /api/health` | Poller and quota status |

Sign-in is a single-user magic link or passkey; every query already filters by `user_id`.

## Measuring value

The project rests on one question: do target books lag sharp moves for longer than the app's detection delay? It is answered from historical data before any alert code is built, then tracked live.

**Step 1: Lag study on historical data (before building alerts).** Pull historical snapshots for one season of two leagues. Run the detector over them and fill `lags`. Because historical snapshots are 5 minutes apart, this gives a lower-resolution view, but it shows whether lags of 5+ minutes are common. Check the historical endpoint's credit cost in the API docs before sizing the pull.

Detection delay is roughly half the poll interval plus API refresh time plus alert delivery, so a few minutes in the final 90 minutes. A book is worth alerting on only if a meaningful share of its lags exceed that.

| Lag-study result | Decision |
| --- | --- |
| Target books often lag 5+ minutes in some markets | Build lagging-book alerts for those books and markets |
| Lags mostly under 5 minutes | Ship market-wide steam and drift as context only; rely on the +EV scanner for bets |
| Lags vary widely by book | Alert only on the slow books; show lag stats in the dashboard |

**Step 2: Live metrics**

- **Alert CLV.** For each lagging alert, CLV = stale price × closing sharp fair probability − 1. Positive average CLV over 200+ alerts means the alerts are worth acting on.
- **Move persistence.** Share of confirmed moves that hold or extend to kickoff. Low persistence means thresholds are catching noise.
- **Actionable window.** Median time from alert to the target book following (from `lags.followed_at`). If it is shorter than the time the user needs to place a bet, the alert has no practical value.
- **False steam rate.** Share of alerts reversed within 15 minutes; target under 10%.

## Reliability, config and testing

A missed poll during lineup time loses the most valuable alerts, so the poller is watched as closely as the odds.

**Reliability**

- Idempotent jobs: a restart re-fetches current prices and re-runs detection without duplicate alerts (moves are keyed by match key and confirmation time).
- Retries: 3 attempts with exponential backoff; a 429 response backs off from 5 seconds.
- Watchdog: no successful poll for 5 minutes during a final-90-minute window sends a Telegram health alert.
- Gap handling: if a poll is missed, the next one compares against the last real snapshot and labels any move “spans a data gap”.
- Daily summary: credits used, moves detected by type, alerts sent, polls missed.

**Configuration.** Secrets (API key, Telegram token, Twilio credentials, VAPID keys, database URL) in environment variables. Tunables (leagues, tiers, thresholds, book roles, quiet hours) in `config.yaml`, editable later from Settings.

**Compliance.** The Odds API terms forbid redistributing raw odds as a data product. Alerts and the dashboard show derived values (move sizes, fair probabilities, EV) to a private user. A future paid channel must keep to derived alerts, not a price feed. Bet only with books licensed where you live; Pinnacle and Betfair are price references only.

**Testing**

- Unit tests: power-method devig, move windows, line normalization, quarter-goal line-move detection, classifier rules.
- Replay tests: recorded API responses fed through the pipeline, including a margin change with no real move, a one-poll spike that reverses, a missing Betfair price and a data gap.
- Backtest: the lag study (Measuring value) doubles as the threshold-tuning run.
- Paper period: two weeks of alerts graded for CLV before any real bets.

## Milestones, open questions and risks

The lag study in week 1 is a go/no-go gate: it decides whether the app sends bettable alerts or only market context. Durations assume one developer and are estimates.

**Milestones**

1. **Lag study (week 1).** Historical pull for two leagues, devig, move detector, `lags` table, a notebook of results. **Gate:** lags long enough to act on for at least one target book.
2. **Live poller (week 2).** Adaptive tiers, change-only snapshots, budget governor, watchdog.
3. **Detection and alerts (week 3).** Confirmation, classifier, Telegram lagging and market alerts with message edits, daily drift digest.
4. **Dashboard (weeks 4–5).** Move feed, match chart, lag stats, settings, web push, bet logging.
5. **Paper period (weeks 5–7).** Grade alerts by CLV and persistence; tune thresholds. **Gate:** positive alert CLV, false-steam rate under 10%.
6. **Go live (week 7+).** All leagues, SMS for top alerts, optional merge with the +EV scanner.

**Open questions**

- [ ] Which state or country will you bet from, and which books are legal there? This sets the target list.
- [ ] Build steam alerts alone, or together with the +EV scanner on one poller and database?
- [ ] How fast can you realistically place a bet after an alert (1 minute? 5?)? This sets the minimum useful lag.
- [ ] Leagues beyond the top five and the Champions League?

**Risks**

| Risk | Impact | Mitigation |
| --- | --- | --- |
| Soft books follow sharp moves faster than the API refresh | Few or no bettable alerts | Lag study before building; fall back to context alerts plus the +EV scanner |
| Books limit accounts that bet right after sharp moves | Earnings capped per book | Spread bets; track max accepted stake; avoid betting every alert at the same book |
| Margin changes or one-off glitches read as moves | False steam alerts | Per-book devig; two-source confirmation; reversal check |
| Missed polls during lineup time | Most valuable alerts lost | Watchdog, retries, gap labelling |
| API quota overrun | Polling slows mid-month | Budget governor protects the final-90-minute tier |
