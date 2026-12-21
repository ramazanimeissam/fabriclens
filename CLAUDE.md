# fabriclens: notes for coding agents

## What this project is

fabriclens continuously finds degraded components in an RDMA fabric (a link, a switch port, a NIC), explains the likely cause, and publishes how accurate it is against injected faults, misses included.

[docs/architecture.md](docs/architecture.md) is the source of truth for the design. If this file disagrees with it, follow the architecture and say so.

- **Fabric-centric.** Probes say where, NIC and switch counters say why, topology connects them. Job context (NCCL data, slow ranks) is optional and not part of the core. Don't design around it.
- **Reuse first.** rpingmesh for probing, rdma_exporter for NIC counters, gnmic for switch counters, Prometheus and Grafana for storage and display. Build only what none of them does: topology, cause analysis, the fault-injection benchmark.
- **rpingmesh now has its own localization.** Since December 2026 it can localize packet loss; its [docs](https://github.com/yuuki/rpingmesh/blob/main/docs/architecture.md#limitations) describe this as opt-in and validated in simulation only. Don't build a second localizer. Measure that one, and contribute upstream.
- **Build order is still open.** The proposal is to build the benchmark first. An ADR will decide it.

## Scope

- Python only, 3.12, managed with uv.
- RoCEv2 first: emulated on Soft-RoCE, then on real NICs.
- Reports keep three levels separate: **detected**, **correlated** and **localized**.
- Out of scope: our own probe mesh, high-precision clock sync, PFC root-cause tracing, Kubernetes packaging.

## How we work

- **The maintainer owns every line.** Nothing merges that he couldn't explain or rewrite without you.
- **He writes these parts himself for now:** the fault runner, the scenario model, the scorer and the cause rules. Review and question them, but don't write or rewrite them unless he asks. Offer options and trade-offs instead.
- **You may write the rest:** CI, testbed configuration, plots, boilerplate. Work in small steps he can review, one function or module at a time. Explain non-obvious choices and the alternatives you rejected.
- Explain the structure and the data flow before writing substantial code.
- Point out bugs, missing tests, type holes and unclear names, in his code and in your own.
- When you're unsure about RDMA or telemetry behaviour, say so and point to the docs to check. Don't guess.
- **Evidence rule:** a claim about another tool links a public source or is marked *unknown*.
- Every change passes `uv run ruff check .`, `uv run ruff format --check .`, `uv run mypy src tests` (strict) and `uv run pytest`.
- Small commits, one topic per PR, even when working solo.
- Tests run on recorded fixture files, not on live hardware. Hardware tests are marked and skipped in CI.
- Every real design decision gets an ADR in `docs/adr/`.
- Keep a log in `docs/agent-errors.md` of what coding agents got wrong. Add to it when you're corrected.

## Hard rules

- No secrets, IPs, configs or data from any employer, past or present, ever. This repo is public.
- No robot-fleet or multi-WAN topics.
