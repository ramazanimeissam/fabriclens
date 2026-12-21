# fabriclens

A link, a switch port or a NIC in an RDMA fabric can get slower without reporting an error. Every collective that crosses it waits, and finding the culprit by hand takes time.

fabriclens finds degraded components in the fabric and explains the likely cause. Active probes say *where*, NIC and switch counters say *why*, and a topology map connects the two. It reuses existing open-source tools for probing and telemetry, and it will publish how accurate its diagnoses are against injected faults, misses included.

It watches the fabric rather than individual training jobs. Marking job runs on the same timeline is an optional later feature.

**Status:** early development. Nothing to run yet. The design, the alternatives considered and the open questions are in [docs/architecture.md](docs/architecture.md).

## Development

Requires [uv](https://docs.astral.sh/uv/).

```bash
uv sync
uv run ruff check . && uv run ruff format --check .
uv run mypy src tests
uv run pytest
```

## Licence

Apache-2.0
