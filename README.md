# FloodPulse

A serverless flood-monitoring prototype with a map dashboard, explainable risk scores and an incident lifecycle. Python handlers run locally with an in-memory store or on AWS Lambda with DynamoDB; a plain JavaScript dashboard consumes the same API.

## What is implemented

- A live-weather mode covering 12 selected Indian coastal cities, with weather ingestion from Open-Meteo and explicit freshness and source labels.
- A deterministic `heuristic-v1` risk model, rolling readings, hysteresis between alert states and incident opening, escalation and closure.
- Zone summaries, reading history and incident endpoints, plus authenticated reading ingestion.
- Optional SNS email subscriptions with confirmation and rate limiting. Subscriptions and alert delivery require separately configured AWS services.
- A seeded, in-process sensor simulator for repeatable demonstrations without AWS or network calls.

**The dashboard is a prototype, not a flood forecast or an emergency warning service.** Weather-derived inputs and simulated water/drainage signals are distinguished in the interface. The heuristic has not been validated against real flood outcomes.

## Try it locally — no cloud account needed

Python 3.11 or newer; the local path uses the standard library.

```bash
git clone https://github.com/h4timfr/floodpulse.git
cd floodpulse
python tools/local_demo.py --steps 40 --seed 7 --quiet
python -m unittest discover -s tests -t .
```

The demo drives synthetic readings through the handler and local store and prints risk explanations. It does not launch the web dashboard or call a deployed API. Keep `-t .` in the test command so package-relative test imports resolve.

## Architecture and API

```text
sensor/weather adapters -> Lambda handler -> risk + temporal state
                                      -> LocalStore / DynamoDB
                                      -> incidents / optional SNS
web/index.html ---------- GET API -----^
```

| Endpoint | Purpose |
| --- | --- |
| `GET /zones` | Latest zone state and source/freshness information |
| `GET /history` | Retained zone readings |
| `GET /incidents` | Incident lifecycle records |
| `POST /readings` | Validate and ingest readings; cloud mode requires `x-fp-key` |
| `POST /subscriptions` | Request a configured SNS email subscription |

`src/floodpulse/` contains the handlers, risk model, storage backends and weather adapter. `web/` contains HTML/CSS/JavaScript; `tests/` exercises validation, authentication, storage, stale data, incident transitions and tooling. AWS infrastructure and deployment tooling live under `infra/`.

## Hosting and configuration

The repository includes a deployed-dashboard configuration in `web/index.html`. Its S3 website endpoint uses HTTP; no HTTPS or availability guarantee is implied. AWS deployment is manual and is not required for local review. Running infrastructure scripts can create billable resources; inspect them and configure an AWS account before considering deployment.

For exact environment variables, defaults, retention settings and deployment steps, consult the [development history and configuration guide](DEVELOPMENT_HISTORY.md), `src/floodpulse/config.py` and the checked-in infrastructure scripts. Never commit ingestion secrets or AWS credentials. The guide retains dated deployment evidence separately from this overview.

## Validation and limits

The package-aware unittest command passed **773 tests** during the December 14, 2026 portfolio review. Tests use synthetic fixtures and mocked services; this is not evidence of field accuracy, current AWS availability or successful real email delivery. Local simulation and live-weather deployment are separate modes.

Open-Meteo supplies weather data; AWS provides the optional cloud runtime and messaging. No repository-wide license grant is currently included.
