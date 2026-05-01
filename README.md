# LAN Distributed Compute Framework

A reusable framework pattern for running compute-heavy Python jobs across multiple machines in the same local network (Windows/macOS/Linux), with optional Docker packaging for consistency.

## Goals

- Reuse one distributed architecture across many projects
- Scale from 1 machine to N laptops/desktops on LAN
- Keep project-specific logic small (plug-in task modules)
- Support direct Python mode and Docker mode

## Recommended Stack

- Runtime: Python 3.11+
- Distributed engine: Ray (recommended for Python projects)
- API/Control plane: FastAPI (optional)
- Packaging: Docker
- Local orchestration: Docker Compose

## Architecture

- Head node (coordinator)
  - Accepts job submissions
  - Splits job into task units
  - Schedules work to workers
  - Tracks retries and progress
  - Aggregates outputs/artifacts
- Worker nodes
  - Join cluster from any LAN machine
  - Execute task units in parallel
  - Report status and partial results

## Repository Structure (Template)

```text
framework/
  cluster/
    start_head.py
    join_worker.py
  runtime/
    task_contract.py
    executor.py
projects/
  <project_name>/
    tasks.py
    config.yaml
scripts/
  submit_job.py
  monitor_job.py
docker/
  Dockerfile
compose/
  docker-compose.yml
```

## Workflow For Any Project

1. Define project task unit and input/output schema.
2. Implement `run_task(task_payload) -> result_payload`.
3. Register task module in submit pipeline.
4. Start head node.
5. Join workers from all available machines.
6. Submit job and monitor completion.
7. Collect final artifacts.

## Network Requirements

- All machines must be on same LAN/VPN.
- Open required ports between head and workers.
- Use static/reserved IP for head node when possible.
- Keep clocks/timezone reasonably in sync.

## Docker vs Direct Python

- Direct Python:
  - Faster to start for one-off tasks
  - Less overhead
- Docker:
  - Best for repeatability across mixed OS machines
  - Strongly recommended for long-term reuse

Best practice: use the same framework API either way; only deployment method changes.

## Suggested Standard Commands

### Start head node

```bash
python scripts/start_head.py --host 0.0.0.0 --port 8787
```

### Join worker (run on each machine)

```bash
python scripts/join_worker.py --head-host 192.168.1.50 --port 8787 --worker-id worker-01
```

### Submit project job

```bash
python scripts/submit_job.py --project timelapse --config projects/timelapse/config.yaml
```

## Roadmap

- [ ] Base template repo scaffolding
- [ ] Pluggable project registry
- [ ] Retry/lease timeout policies
- [ ] Structured logs + metrics
- [ ] Artifact storage abstraction
- [ ] CI checks and sample project

## Notes

This repository is documentation-first and meant to be extended into a reusable template for future distributed projects.