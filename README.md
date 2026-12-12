# fabriclens

When a GPU training job slows down, the cause is often in the network: a flapping optic, a congested port, a wrong ECN threshold. It shows up as slower steps, not as errors.

fabriclens joins what the job sees (NCCL) with NIC counters, switch telemetry and topology to name the link, switch or NIC most likely behind a slow collective, or to say the network is not the cause. It publishes how accurately it does this against injected faults, misses included.

**Status:** early development. Nothing to run yet. Target for v0.5: October 2027.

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
