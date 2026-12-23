# pipeline-orchestrator

A small DAG scheduler in Python with a live visual view of each run.

## Roadmap

Finish and test each milestone before starting the next.

1. DAG model, cycle detection, topological execution
2. Task states, retries with backoff, idempotency
3. Workers, heartbeats, recovery when a worker dies
4. Persisted state, so a scheduler restart resumes runs
5. Live graph UI with node colours and a "kill worker" button

## Conventions

- Agree the design and its trade-offs before implementing, and record decisions in DESIGN.md.
- Every change to behaviour comes with tests.
- Use public data only. Never commit credentials or proprietary code.
