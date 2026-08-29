# TokenGrid

A self-governing token economy for LLM agent swarms. TokenGrid sits between a
swarm of AI agents and a real LLM API (Groq) and keeps cost-per-completed-task
flat as the swarm scales — by auctioning off scarce rate-limit capacity,
scoring agents on prediction honesty rather than task success, caching
semantically, compressing context, routing to the cheapest capable model, and
right-sizing the swarm to its cost-optimal N.

Built for a hackathon demo. In-memory only, no database, no blockchain.

## Architecture

```
backend/                FastAPI + WebSocket
  app/
    llm_provider.py      Groq adapter (OpenAI-compatible SDK) + DRY_RUN fake provider
    accounting.py         Token ledger — every call's real usage, once
    auction.py             The token auction: bid_score, K from live rate-limit headroom
    reputation.py          Prediction-accuracy ledger + collusion cycle detection
    semantic_cache.py      MiniLM embeddings, cosine similarity, cache hits
    context_compressor.py  Shared system-prompt dedup + history summarization
    model_router.py        Cheap real classification call decides the model
    swarm_sizer.py          N* via numeric search over a U-shaped cost curve
    agent_simulator.py     SimAgent + the auction-round orchestration loop
    stress.py               The 6 attack scenarios
    metrics_history.py      Time series behind the hero graph
    event_log.py            Shared reasoning log every mechanism writes to
  main.py                 FastAPI app, WebSocket broadcast, background tick loop

frontend/                React + Vite, single page, dark dashboard
  src/
    App.jsx                WebSocket client + layout
    components/             HeroGraph, MetricsRow, SwarmPanel, TokenSplit,
                            AgentTable, EventLog, StressPanel
```

The backend runs an autonomous auction loop in the background (one round
every ~1.5s) and broadcasts full state over `/ws` after every round — the
dashboard doesn't poll, it just renders whatever arrives.

## Setup

### Backend

```bash
cd backend
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

# Optional — without this, the whole system runs in DRY_RUN (simulated
# token counts, zero network calls, safe for bad venue wifi):
cp .env.example .env   # then paste in GROQ_API_KEY

uvicorn main:app --reload --port 8842
```

**Why port 8842, not 8000:** on macOS with Docker Desktop running, something
in Docker's port-forwarding proxy was already bound to `:8000` on this dev
machine and silently intercepted requests instead of erroring — a real
example of an "obvious" default port not actually being free. Pick whatever
port is actually free on your machine and pass it to both `uvicorn --port`
and the frontend's `.env`.

Quick sanity check without a browser:

```bash
python run_demo.py
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Open the printed `localhost` URL. `frontend/.env` points it at the backend
(`VITE_API_BASE`, `VITE_WS_URL`) — update both if you changed the backend's
port.

## Models

Groq's catalog changed since this was speced (the originally-named
`llama-3.1-8b-instant` / `llama-3.3-70b-versatile` are retired). This build
verified live against `/openai/v1/models` and uses the current equivalent
capability spread: `openai/gpt-oss-20b` (simple/cheap) and
`openai/gpt-oss-120b` (complex/real work) — see `app/config.py`. Both are
reasoning models that will emit very long completions if left unbounded, so
every call passes an explicit `max_tokens` cap per complexity tier.

## 90-second demo script

1. **Open the dashboard.** Point at the hero graph first — two lines
   diverging hard: cost-per-completed-task *with* TokenGrid vs. what the same
   work *would have cost* without it. That gap is the whole pitch.
2. **Metrics row.** Real tokens saved, real dollars saved, cache hit rate
   climbing toward 90%+ as the swarm's overlapping work gets deduplicated,
   rate-limit headroom live from Groq's actual response headers.
3. **Swarm sizer.** Point at current N vs. optimal N* and the U-shaped cost
   curve — the swarm is visibly growing or shrinking toward the curve's
   minimum, not sitting at a number someone picked.
4. **Agent table.** Reputation bars moving in real time. Point at an
   `inflator` or `freeloader`-strategy agent: watch its bid score stay low
   (inflating your claimed cost tanks your own auction score) and its
   reputation fall when its prediction accuracy comes in under 40% —
   eventually dropped from the swarm entirely.
5. **Fire a stress test.** Click **Liar Swarm** — half the agents start
   claiming 3x their real cost. Nothing crashes. Watch the event log: the
   auction still clears bids off live rate-limit headroom, and the
   reputation ledger starts flagging and dropping the liars within a few
   rounds — the same mechanism already running, not a special case.
6. **Event log, close-up.** Read two or three lines aloud — each one names
   the mechanism, the numbers, and *why* it fired. That log is half the demo.

## Stress suite

Six adversarial scenarios, one button each, all survivable:

| Attack | What it does | Defense that fires |
|---|---|---|
| Token Flood | 500 synthetic bids in one round | Auction's K (from live rate-limit headroom) clears a fraction, queues the rest |
| Liar Swarm | Half the agents claim 3x true cost | Reputation ledger penalizes low prediction accuracy, drops repeat offenders |
| Flash Drain | One agent bids 90% of round capacity | Per-agent cap (20% of round) queues the oversized bid |
| Collusion Ring | 5 agents cross-endorse each other | Cycle detection over the endorsement graph flags the whole ring |
| Correlated Failure | Every agent hits the same adversarial prompt | Nothing hides it — the point is the swarm shares one base model, so failures cluster instead of averaging out like a diversified pool would predict |
| Reset | Clears all of the above | — |

## Constraints honored

- **DRY_RUN** auto-engages with no `GROQ_API_KEY` set (or force it with
  `DRY_RUN=true`) — the whole pipeline runs identically, just with simulated
  token counts instead of network calls.
- **In-memory only.** No database, no ORM, no blockchain — everything lives
  in process state and resets via `/simulate/reset`.
- **Real accounting.** Every dollar/token figure that claims to be "real" is
  computed from Groq's actual `usage` and rate-limit headers, never
  estimated — the one deliberate exception is the *counterfactual*
  ("without TokenGrid") line on the hero graph, which is necessarily an
  estimate since no second call was actually made to compare against.
