# Implementation Playbook

This playbook describes how to build and operate a reusable LAN-distributed framework for multiple projects.

## 1) Core Principles

- Keep framework code separate from project logic.
- Use a stable task contract (`task_id`, `payload`, `attempt`).
- Make workers stateless; store progress externally.
- Design idempotent tasks so retries are safe.

## 2) Task Contract

Each task should define:

- `task_type`: string
- `task_id`: unique ID
- `input`: JSON-serializable payload
- `constraints`: optional resource hints
- `max_attempts`: integer

Each result should define:

- `task_id`
- `status`: success | failed
- `output`: JSON-serializable output
- `error`: optional message
- `duration_ms`

## 3) Reliability Features

Implement these first:

- lease timeout and reassignment
- exponential backoff retries
- dead-letter queue for hard failures
- worker heartbeats
- checkpointed progress reporting

## 4) Security Basics (LAN)

- Restrict traffic to trusted subnet.
- Use short-lived tokens for worker registration.
- Avoid hardcoding API keys in code/images.
- Keep secrets in `.env` or secret manager.

## 5) Docker Operating Model

- Build one worker image and reuse everywhere.
- Pin Python and key dependency versions.
- Mount project configs/artifact directories via volumes.
- Use compose profiles for `head` and `worker` roles.

## 6) Scaling Strategy

- Start with 1 head + 2 workers.
- Increase workers until API limits or network saturation.
- Tune task granularity to avoid too much overhead.
- Add batching for tiny tasks.

## 7) Observability

- Structured JSON logs with `job_id`, `task_id`, `worker_id`.
- Basic dashboard: queued, running, completed, failed.
- Export metrics: throughput, retry rate, p95 task latency.

## 8) Reuse Checklist For New Projects

- [ ] New project folder under `projects/<name>/`
- [ ] `tasks.py` implements task runner
- [ ] `config.yaml` defines job defaults
- [ ] Register project in submit CLI
- [ ] Add sample job and expected output

## 9) Suggested Milestones

- Milestone A: single-machine parity
- Milestone B: distributed execution + retries
- Milestone C: Dockerized cluster scripts
- Milestone D: metrics + dashboard + CI

---

Use this as the operating baseline for all future distributed projects.