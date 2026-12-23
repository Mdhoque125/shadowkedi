# Shadow Kedi

**Open-source detection of shadow IT, insider threats and AI data leakage for small and medium-sized businesses.**

Employees adopt AI tools, personal cloud storage and unapproved apps faster than small IT teams can track them. Shadow Kedi turns security events into explainable risk scores, so an analyst can see what happened, why it was flagged and what to do next. A person always makes the final decision.

![Shadow Kedi overview page with alert counts, severity mix and the highest-risk activity](docs/images/overview.png)

*All screenshots use built-in sample data. The people shown are fictional.*

## What it does

- **Finds unapproved tools**, including AI assistants, personal cloud storage and unauthorized SaaS
- **Learns normal behavior** for each user, then flags unusual login times, transfer volumes and destinations
- **Scores risk from 0 to 100** and shows the evidence behind each score
- **Recommends a response** on a six-step scale, from "log only" to "escalate to security"
- **Maps activity to MITRE ATT&CK** techniques
- **Protects privacy** by hashing domain names in behavior baselines and hiding peer comparisons for small groups

## Screenshots

| Alert detail: the evidence behind a score | Discovery map: which apps are in use |
|---|---|
| ![Alert detail page showing evidence and a recommended action](docs/images/alert-detail.png) | ![Discovery map showing approved and unapproved apps](docs/images/discovery-map.png) |
| **Alert queue** | **Trends and policy** |
| ![Alert queue with severity and score for each alert](docs/images/alerts.png) | ![Trends page with a recommended action for each category](docs/images/trends-policy.png) |

## How it works

```mermaid
flowchart LR
    A[Wazuh alerts] --> B[Connector]
    B --> C[FastAPI ingest API]
    C --> D[(PostgreSQL)]
    D --> E[Behavior baselines<br/>and anomaly detectors]
    D --> F[Daily ML scoring<br/>Celery]
    E --> G[Risk score and evidence]
    F --> G
    G --> H[React dashboard]
    H --> I[Human review]
```

| Area | Technology |
|---|---|
| Frontend | React, TypeScript, Vite, Chart.js |
| Backend | Python, FastAPI, SQLAlchemy, Celery |
| Data | PostgreSQL, Redis, SQLite for local development |
| Machine learning | scikit-learn, pandas, genetic-algorithm feature selection |
| Security | Wazuh, OpenSearch, MITRE ATT&CK |
| Deployment | Docker Compose |

## Quick start

### See the dashboard (no backend needed)

Requires Node.js 22.12 or later.

```bash
git clone https://github.com/Shadow-Kedi/Shadow-Kedi.git
cd Shadow-Kedi/shadowguard-dashboard
cp .env.example .env
npm ci
npm run dev
```

Open http://localhost:5173. It starts with sample data.

### Connect it to the backend

Requires Python 3.11 or later. In a second terminal, from the repository root:

```bash
cd "backend/shadow-kedi-anomaly-engine (1&2)"
cp .env.example .env        # then replace both keys
python3 -m venv .venv
source .venv/bin/activate
pip install -e .
uvicorn app.api:app --port 8000
```

In `shadowguard-dashboard/.env`, set `VITE_USE_MOCKS=false` and restart the dashboard. API documentation is at http://localhost:8000/docs.

To load four sample events, open a third terminal in the same backend folder:

```bash
source .venv/bin/activate
INGEST_API_KEY=your-key-from-.env python scripts/replay_events.py fixtures/canonical_events.jsonl
```

These events confirm that ingestion works. They show a score of 0 until behavior baselines exist.

### Run the full stack with Wazuh

Requires Docker and a running Wazuh indexer. From the same backend folder:

```bash
cp Wazuhconnector/.env.example Wazuhconnector/.env.wazuh-connector   # then add your Wazuh details
docker compose up --build
```

The trained ML model is not included in this repository. Without it, the daily ML scoring step is skipped and the behavior-based detectors still run.

## Tests

From the repository root, in a separate virtual environment:

```bash
pip install -r requirements.txt pytest
python -m pytest tests
```

## Project structure

| Folder | Contents |
|---|---|
| `shadowguard-dashboard/` | React dashboard |
| `backend/shadow-kedi-anomaly-engine (1&2)/` | API, baselines, detectors and Wazuh connector |
| `backend/shadowguard-detection-data/` | App catalogue and detection package |
| `pipeline/` | Data processing, model training and risk scoring |
| `tests/` | Pipeline tests |

## Team

Built by a team of four.

- **Md Mizanul Hoque** ([@Mdhoque125](https://github.com/Mdhoque125)): Deliverable Architect, frontend and backend development

See [all contributors](https://github.com/Shadow-Kedi/Shadow-Kedi/graphs/contributors).

## License

[MIT](LICENSE)
