# Alpha Hunter

Alpha Hunter is a Python and SQLite Web3 intelligence prototype that monitors curated X accounts and GitHub activity, extracts early-stage project candidates, classifies them against historical airdrop patterns, and sends Telegram briefs.

**Status:** Built prototype, version 2.0. Development history in the repository runs from January to May 2026. The code is packaged as a worker process, but this repository does not prove that an instance is currently running.

**Stack:** Python, SQLite, Telegram Bot API, RapidAPI, GitHub API

## What it does

Alpha Hunter focuses on four verticals:

- ZK / Layer 2
- PerpDEX
- Solana DeFi
- Cosmos / data availability

It has two scheduled scan designs:

1. **X monitor:** checks 10 curated accounts through RapidAPI's `twitter241` service. The default interval is four hours.
2. **GitHub scanner:** searches for testnet-related repositories across the four verticals. The scheduler design runs this daily.

Candidate projects pass through an extract, research, classify, and alert pipeline. Classification is heuristic pattern matching, not a prediction or financial recommendation. Results are grouped as:

- `GRIND NOW`
- `WATCH CLOSELY`
- `MONITOR`
- `SKIP`

Signals and project records are stored in SQLite, and Telegram briefs summarize the project, vertical, source, classification rationale, and suggested next actions.

## Architecture

The runnable application is in [`alpha-hunter/`](alpha-hunter/).

| Path | Purpose |
| --- | --- |
| `alpha-hunter/main.py` | Application entry point |
| `alpha-hunter/config/settings.py` | Environment-backed settings and paths |
| `alpha-hunter/config/watchlist.json` | Curated X accounts and verticals |
| `alpha-hunter/modules/x_monitor.py` | X fetching through RapidAPI |
| `alpha-hunter/modules/github_scanner.py` | GitHub searches by vertical |
| `alpha-hunter/modules/project_extractor.py` | Candidate extraction from source text |
| `alpha-hunter/modules/researcher.py` | Project research and signal checks |
| `alpha-hunter/modules/scorer.py` | Historical-pattern classification |
| `alpha-hunter/modules/pipeline.py` | Extract, research, classify, and alert flow |
| `alpha-hunter/modules/action_planner.py` | Telegram brief formatting |
| `alpha-hunter/modules/telegram_bot.py` | Telegram commands and alerts |
| `alpha-hunter/modules/database.py` | SQLite persistence |
| `alpha-hunter/modules/scheduler.py` | X and GitHub scan scheduling |
| `alpha-hunter/modules/watchdog.py` | Health and silence checks |
| `alpha-hunter/Procfile` | Worker-process definition |

The SQLite database path is `alpha-hunter/data/alpha_hunter.db`.

## Setup

Requirements are listed in `alpha-hunter/requirements.txt`.

```bash
cd alpha-hunter
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python main.py
```

Configure environment variables before starting the bot. There is currently no `.env.example` file.

Required:

```text
TELEGRAM_BOT_TOKEN
TELEGRAM_CHAT_ID
RAPIDAPI_KEY
```

Optional:

```text
GITHUB_TOKEN
CMC_API_KEY
SCAN_INTERVAL_HOURS
MAX_ALERTS_PER_DAY
MAX_PROJECTS_PER_TWEET
MAX_PROJECTS_PER_SCAN
MAX_CANDIDATES_PER_TWEET
HTTP_TIMEOUT
MAX_SCRAPE_BYTES
CONCURRENT_REQUESTS
MAX_RETRIES
RETRY_BACKOFF_BASE
RESEARCH_CACHE_TTL
USER_ID_CACHE_TTL
LOG_LEVEL
```

Do not commit real tokens or API keys.

## Deployment packaging

`alpha-hunter/Procfile` defines a worker:

```text
worker: python main.py
```

That packaging is suitable for Procfile-based worker platforms. The repository contains no platform-specific deployment configuration, Dockerfile, live URL, or current uptime evidence. A persistent volume or equivalent storage is needed if the SQLite database must survive restarts.

## Limitations

- Classification is heuristic and based on incomplete public signals; it can produce false positives and false negatives.
- X access depends on a third-party RapidAPI service rather than the official X API.
- Some research fields, including community-size signals, may not be populated for every candidate.
- Some Telegram listing paths are likely affected by a row-access bug and need runtime verification.
- Some planned commands are not fully implemented.
- Watchdog heartbeat behavior may not match the scheduler's actual activity pattern.
- Legacy environment-variable names remain in settings even where the related v2 pipeline no longer uses them.
- There are no automated tests or CI workflows in the repository.
- Telegram briefs are research prompts, not financial advice.

## Author

Built by Ajibola Malik Olaleke.

- GitHub: https://github.com/ajibola-dev
- Portfolio: https://devajibola.me/
