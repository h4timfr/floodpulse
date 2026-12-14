# Contributing to FloodPulse

FloodPulse is a prototype for evaluating explainable flood-risk heuristics and incident tracking. Contributions should preserve the distinction between weather observations, simulated sensor readings, heuristic scores and validated forecasts. Do not describe the system as an operational emergency-warning service.

## Development workflow

1. Read the current implementation and inspect the working tree before changing files.
2. Make a focused change with a clear purpose; preserve existing behavior unless the change explicitly requires otherwise.
3. Run relevant local tests using `python -m unittest discover -s tests -t .`.
4. Report what was actually exercised, including any untested cloud paths or external dependencies.
5. Keep changes reviewable and do not rewrite published git history.

## Safety and data

- Use synthetic data for development and tests; clearly identify simulated readings.
- Validate incoming readings and keep ingestion endpoints authenticated in hosted environments.
- Never commit API keys, AWS credentials, private configuration, raw secrets or real personal data.
- Use least-privilege permissions, and do not disable security checks to make a demonstration pass.
- Do not use the AWS root account. Treat infrastructure changes, alert delivery and real-world deployments as separate, explicitly authorized operations.
- Review the resource and cost impact of AWS services before provisioning them.
- Do not delete cloud resources or change live alert subscriptions as part of routine development.

## Scope and scientific claims

Document which inputs are measured, externally sourced or simulated, and explain the risk-scoring logic. Do not claim that heuristic scores are scientifically validated predictions or that an AWS integration is currently available unless independently verified. Prioritize reproducible local behavior over claims based on stale deployments.

See the [README](README.md) for architecture, setup, test commands and current limitations.
