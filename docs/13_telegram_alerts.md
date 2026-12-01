# MandiCast — Telegram bot and price alerts (Phase 6)

Date: 2026-11-27. Code: `src/mandicast/bot/` (client, commands, alerts, shared service), `src/mandicast/api/routes/
account.py` (sign-in and alert API). Schema: docs/04 (Alembic `0005`). API: docs/07 §6.

## 1. How it works

```mermaid
flowchart LR
    U["Farmer / trader<br/>(Telegram, private chat)"] <-->|long polling| B["mandicast bot"]
    B --> DB[("users, alert_subscriptions,<br/>login_codes")]
    B -->|/price, /forecast| P[("prices, forecasts")]
    W["worker 02:45 / 14:45 UTC<br/>mandicast alerts"] --> E{"new report or<br/>new forecast run?"}
    E -->|condition met| N[("notification_history<br/>idempotency key")]
    N -->|sendMessage| U
    B -->|/login: one-time link| D["dashboard (Phase 7)"]
    D -->|POST /v1/auth/session| API["API /v1/alerts …<br/>Bearer token"]
```

| Command | What it does |
|---|---|
| `/start`, `/help` | Registers the chat id, shows the commands and the privacy note |
| `/crops` | Crops covered |
| `/price onion lasalgaon` | Latest reported modal price (and min–max) with date, variety, grade and source; buttons when several mandis match |
| `/forecast onion lasalgaon` | Day 7 and day 14 forecast with the 80% range, whether the model or the last price served it, the measured hold-out accuracy, warnings and the disclaimer |
| `/alert <crop> <mandi> above\|below <₹>` | Message when a newly reported price is at or above / at or below the threshold (once per crossing, not every day) |
| `/alert <crop> <mandi> forecast <%>` | Message when a new weekly 7-day forecast moves at least that much from the last reported price (either direction) |
| `/alerts`, `/stop <n>` | List / remove my alerts (only my own) |
| `/login` | One-time dashboard link (15 minutes; code in the URL fragment) |
| `/privacy`, `/delete` | What is stored; delete everything (confirmed with a button) |
| Misspelled names (added 2026-12-01) | A mandi name that matches nothing ("lasalgoan") is compared with every mandi of that crop (`difflib` similarity ≥ 0.75 against the name or its words); the 4 closest are offered as buttons, and a tap completes `/price`, `/forecast` or `/alert`. A misspelled crop gets "Did you mean Onion?". Under 4 letters, or nothing close: no guess |

## 2. Design decisions

| Decision | Reason |
|---|---|
| Own small Bot API client on httpx instead of a bot framework | Four API methods are needed; the token handling, retries and test doubles stay fully under control |
| Long polling | No public HTTPS endpoint or open port needed on the laptop or in CI (architecture §4) |
| Private chats only; plain-text messages | No one's data appears in groups; market names or user text cannot inject formatting |
| Only the chat id is stored | Requirement: no personal data beyond what alerts need |
| Price alerts fire on crossing | A price that stays above a threshold would otherwise send a message every day |
| Idempotency keys (subscription + report date / forecast run) | A re-run, crash or retry never messages a user twice |
| Sign-in code in the URL fragment, hashed storage | The code never reaches server logs; a database leak exposes no usable code or token |
| Account endpoints never cached; separate writable connection | The shared Redis cache is keyed by URL, so per-user responses must bypass it; read endpoints stay read-only |

## 3. Security and privacy checks

| Requirement | Implementation | Test |
|---|---|---|
| Token never logged or leaked | Token only in the request URL; errors carry Telegram's description only; httpx URL logging at WARNING; redaction of anything shaped like a bot token; `.env` only | `test_client_retries_rate_limits_and_never_puts_the_token_in_errors` |
| Minimal personal data | `users` has no name/username/phone columns | `test_start_registers_only_the_chat_id_and_groups_are_ignored` |
| Authorization (IDOR) | Every query filtered by the caller's user id; foreign ids → 404 | `test_alert_commands_validate_and_only_touch_own_alerts`, `test_login_link_session_and_alert_api` |
| One-time, expiring sign-in | Code consumed atomically on exchange; expired codes refused; only hashes stored | `test_login_link_session_and_alert_api`, `test_expired_codes_and_sessions_are_refused_and_purged` |
| No caching of personal data | Gateway skips `/v1/alerts`, `/v1/me`, `/v1/auth` and any request with `Authorization`; `no-store` | `test_personal_responses_are_never_served_from_the_shared_cache` (real Redis) |
| Deletion and retention | `/delete` and `DELETE /v1/me` cascade; sessions/codes purged after expiry; notifications after 12 months | `test_delete_removes_everything`, `test_expired_codes_and_sessions_are_refused_and_purged` |
| Abuse limits | 20 commands per chat per minute; 20 alerts per user; input ≤ 200 characters; validated thresholds | `test_bot_rate_limit_per_chat` |
| Delivery robustness | 429 retried after `retry_after`; failures retried up to 5 runs; users who blocked the bot have their alerts paused | `test_blocked_user_alerts_are_paused_and_without_a_token_messages_wait` |

## 4. Verification (2026-11-27)

| Check | Result |
|---|---|
| `pytest` | **109 passed** (95 earlier + 14 Phase 6, with Telegram replaced by a recording mock transport) |
| `ruff check` | all checks passed |
| Simulated chat on the real database (mock transport, temporary chat id deleted afterwards) | `/price onion lasalgaon` offered 4 matching mandis; `/forecast onion lasalgaon(niphad)` returned day 7 ₹4,043 (80% range ₹3,738–₹4,575) and day 14 ₹4,013 with the hold-out accuracy (10.3% vs 11.1% at 14 days) and the disclaimer; `/alert … forecast 3` created an alert |
| **Real Telegram end-to-end run** | **passed on 2026-12-01** (§4a) |

## 4a. Live run with a real bot (2026-12-01)

The owner's bot (created with @BotFather), the Compose stack (`bot` and `worker` containers), the owner's own Telegram
account on a phone; prices up to 26 Nov 2026.

| Step | Result |
|---|---|
| `/start`, `/crops`, help | welcome with the commands and the privacy note; the crop list |
| Mistakes: `/price onion lasalgoan`, `/forecast` and `/alert` without arguments, `/ price …` | "No mandi matching 'lasalgoan' reports Onion"; usage messages; "Unknown command" with the help. Correct; a misspelled mandi got no suggestion, so suggestions were added the same day (§1) |
| `/forecast onion lasal` | 4 matching mandis as buttons; for Lasalgaon(Niphad): day 7 ₹4,043 (80% range ₹3,738–₹4,575), day 14 ₹4,013, hold-out accuracy 10.3% vs 11.1% at 14 days, disclaimer: the same numbers as the API and the dashboard |
| `/alert onion lasal above 1000` | buttons; alert 15 created for Lasalgaon(Vinchur) |
| `mandicast alerts` (job 30) | 1 price alert queued and **delivered through Telegram** on the first attempt (₹3,350 on 26 Nov ≥ ₹1,000); a second run queued and sent nothing |
| `/login` from Telegram on the computer running the stack → link | dashboard signed in for 30 days; alert 15 and its sent message on the Alerts page; 1 of 2 codes used (the first, opened on the phone, expired unused: the link points to `localhost`) |
| Network drop (13:47–13:50 IST) | the bot logged connection errors, retried every few seconds, and answered the messages sent meanwhile once reconnected |
| Secrets | the token appears in no container log |

## 5. Running it with a real bot

1. In Telegram, message **@BotFather**, send `/newbot`, choose a name and a username ending in `bot`.
2. Put the token in `mandicast/.env` as `TELEGRAM_BOT_TOKEN=…` (only there; `/revoke` in @BotFather replaces a
   leaked token).
3. Run `python -m mandicast bot` and message your bot `/start`, `/forecast onion lasalgaon`, `/alert …`.
4. `python -m mandicast alerts` (or the worker, 02:45 / 14:45 UTC) evaluates subscriptions and sends due messages.

## 6. Limitations

- English only (requirements §8 lists Hindi and other languages as an open question).
- Mandi search is by name substring; renamed mandis that Phase 2 could not link appear twice (e.g. "APMC Lasalgaon"
  and "Lasalgaon APMC"), shown as they appear in the source.
- Forecast alerts look at the 7-day point only and fire once per weekly publication.
- *Resolved in Phase 8:* the bot runs as the Compose service `bot` (profile `bot`, restarted by Docker). Still one process.
