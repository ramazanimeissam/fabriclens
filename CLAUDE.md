# fabriclens: notes for coding agents

## What this project is

fabriclens is the open reference implementation and public benchmark for one question: when a GPU training job's collectives slow down, which link, switch or NIC is behind it? Or is the network not the cause at all?

It joins what the job sees (NCCL Inspector and profiler data) with commodity NIC counters, switch telemetry (gNMI/OpenConfig) and topology (rank → host → NIC → switch port). It publishes how accurately it localizes faults against injected ground truth, misses included.

Related tools, so you don't suggest rebuilding them:
- NVIDIA Minerva: commercial, NVIDIA stack only.
- Clockwork FleetLens: commercial, probe-based, uses its own clock sync.
- Cisco Nexus Dashboard, Arista CloudVision, Juniper Apstra: one switch vendor each.
- rpingmesh: open-source RDMA probing. fabriclens integrates it and contributes link localization upstream; it does not replace it.

## Scope for v0.5 (due Oct 2027)

- Python only, 3.12, managed with uv.
- One environment: RoCEv2 on ConnectX NICs with a Spectrum or SONiC switch.
- P0:
  - NCCL integration
  - rank → host → NIC → port mapping
  - counter correlation with stated uncertainty
  - three reproducible network faults
  - one host-side negative control ("not the network")
- Reports keep three levels separate: **detected**, **correlated** and **localized**.
- Out of scope:
  - our own Go agent or probe mesh
  - PFC root-cause tracing
  - high-precision clock sync
  - Kubernetes packaging before v1.0

## How we work

- **The maintainer owns every line; you write most of them.** He writes the design note and the intent of the tests. You implement, and he reviews every diff. Nothing merges that he couldn't explain or rewrite without you.
- Work in small steps he can review: one function or module at a time, never a big drop. Explain non-obvious choices and the alternatives you rejected.
- Exceptions: when he says he's writing a piece himself for practice, review and question it but don't write it. Do the same for the core localization and confidence logic, unless asked: draft options and trade-offs, and let him decide and write them.
- Point out bugs, missing tests, type holes and unclear names, in his code and in your own.
- When you're unsure about RDMA, NCCL or switch-telemetry behaviour, say so and point to the docs to check. Don't guess.
- Every change passes `uv run ruff check .`, `uv run ruff format --check .`, `uv run mypy src tests` (strict) and `uv run pytest`.
- Small commits, one topic per PR, even when working solo.
- Tests run on recorded fixture files, not on live hardware. Hardware tests are marked and skipped in CI.
- Every real design decision gets an ADR in `docs/adr/`.
- Keep a log in `docs/agent-errors.md` of what coding agents got wrong. Add to it when you're corrected.

## Hard rules

- No secrets, IPs, configs or data from any employer, past or present, ever. This repo is public.
- No robot-fleet or multi-WAN topics.
