# What coding agents got wrong

A running log of mistakes AI coding agents made in this repo and how they were caught. Newest first.

| Date | What the agent did | How it was caught | Fix |
| --- | --- | --- | --- |
| 2026-12-13 | Architecture draft claimed probing (Clockwork's approach) "knows nothing about jobs" and listed "counters are coarse" next to NVIDIA Minerva, without sources | Maintainer review of PR #3 | Added an evidence rule: claims about other tools need a public source or are marked unknown; corrected both statements |
| 2026-12-13 | Planned a Python counter exporter and then a "counters moved" module that existing tools (rdma_exporter, a PromQL query) already cover | Maintainer questions | Reuse-first principle recorded; Python only for real gaps |
