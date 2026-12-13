# fabriclens architecture: options and decision

Status: **draft for review**, 13 Dec 2026. A living document: each validation gate below can change it, and every change gets an ADR in `docs/adr/`.

**Evidence rule:** every claim about another tool either links a public source or is marked *unknown*. We only know what vendors publish; where their docs are silent, we say so instead of guessing.

## 1. Goal

When a distributed GPU training job slows down, tell the operator **which network component is most likely responsible** (a link, a switch port, a NIC), with the evidence and a confidence level, **or say that the network is not the cause.** Publish how often that answer is right.

## 2. Requirements

| # | Requirement | Why |
| --- | --- | --- |
| R1 | Find and help remediate fabric degradations that slow the cluster down, whichever jobs are affected | The fabric is shared; a bottleneck must be fixed regardless of who notices it. **Open decision:** whether job context is core or optional enrichment (see section 5) |
| R2 | Localize to a component (link, port, NIC), not just "the network" | Stopping at node or rank is what existing open tools already do |
| R3 | Rule the network out when it's innocent (GPU, host, config) | Half the value is not sending network engineers on a wasted hunt |
| R4 | Work with any switch vendor and with commodity hardware | Vendor tools already cover their own switches |
| R5 | Open, reproducible, with published accuracy against injected faults | The gap Minerva and Clockwork leave (see positioning) |
| R6 | Buildable by one person at about 8 h/week, mostly by reusing existing tools | Hard constraint |

## 3. Four candidate architectures

### A. Active probing mesh (the Clockwork approach)

Small agents on every host send test packets between NIC pairs, constantly. Each probe's path through the fabric is known or inferred. When probes that share one link all get slower or lossy, that link is the suspect ("network tomography").

- **Who does this:** Clockwork FleetLens (one-way delay every 10 ms, with its own sub-microsecond clock sync), Microsoft's Pingmesh, Alibaba's R-Pingmesh (SIGCOMM'24, RDMA-specific), and its open reimplementation **rpingmesh**.
- **Strengths:** proven in production at large operators; finds grey failures that raise no counter; independent of any job; vendor-neutral.
- **Weaknesses:** one-way delay needs very precise clock sync across hosts, which is research-grade work. Round-trip probing (R-Pingmesh) avoids that but is less precise. Probes must follow the same ECMP paths as real traffic or they measure the wrong path. Probing by itself doesn't need or use job data; whether a given product adds it is a product question.
- **Clockwork specifically:** it is not probing only. Its FleetIQ suite also ships an NCCL plugin (LinkPass) that sits inside the job's traffic path, and a GPU cloud is piloting FleetLens "to prove or clear the network when jobs slow down" ([StorageNewsletter, Oct 2026](https://www.storagenewsletter.com/2026/10/13/it-press-tour-70-clockwork/)). So it has some job awareness; how FleetLens uses it is *unknown* from public material.

**"Can we just build Clockwork in the open?"** The probing part mostly exists already: rpingmesh is the open version of the approach, minus link localization (its issue #145) and minus Clockwork's clock sync. Rebuilding it would duplicate rpingmesh; contributing the localization upstream is the better move.

### B. Job-centric correlation (the plan in the strategy doc so far)

Start from the job's own performance data (NCCL Inspector and profiler), find the slow ranks and the moment, map them to hosts, NICs and switch ports, and check which NIC and switch counters moved at that moment.

- **Who does this:** NVIDIA Minerva (commercial, NVIDIA stack; its telemetry rates and localization accuracy are *unknown* from public material), CoreWeave Straggler Detection (stops at node), research such as Mycroft and Holmes.
- **Strengths:** starts from a symptom users report; can rule the network out using GPU and host signals (R3); adds no traffic.
- **Weaknesses, for our build** (not claims about Minerva): our counter pipeline samples every few seconds (5 s in our Prometheus lab) while collectives take milliseconds. Faster collection is possible (gNMI streaming, faster scraping), at a cost we haven't measured. Grey failures such as ECMP collisions or a marginal optic may move no error counter at all. **Whether job data alone can localize is unproven**; the March 2027 spike tests it.

### C. Switch-centric telemetry

Read the fabric directly: streaming switch telemetry (gNMI), queue depths, drops, sampled flows (sFlow), or per-packet path telemetry (INT, in-band network telemetry).

- **Who does this:** Arista CloudVision, Juniper Apstra, Cisco Nexus Dashboard, NVIDIA NetQ/UFM; research such as Hawkeye.
- **Strengths:** sees inside the switches; INT shows the exact path and queue of real packets.
- **Weaknesses:** the fine-grained parts (INT, high-rate queue telemetry) need specific hardware and are vendor-specific (fails R4); no job context (fails R1); the vendors already sell it.

### D. Hybrid: job as trigger, probes and counters as evidence

Combine the three, each doing what it is best at:

1. **Job data (B)** detects that a job slowed, when, and which hosts are involved. It scopes the search and supplies the "not the network" evidence.
2. **Probes (A, via rpingmesh)** localize the path segment that degraded at that time.
3. **Counters (B and C-lite: rdma_exporter on hosts, gNMI on switches)** explain the cause: errors, congestion signals, pause frames, link flaps.
4. **Topology** joins them: job → host → NIC → switch port → link.

## 4. Comparison

| | A. Probing | B. Job-centric | C. Switch-centric | D. Hybrid |
| --- | --- | --- | --- | --- |
| R1 finds fabric degradations | Yes | Only when a job notices | Yes | Yes |
| R2 localizes a component | Yes, proven | Unproven | Yes, with special hardware | Yes, via probes |
| R3 rules the network out | No | Yes | No | Yes |
| R4 vendor-neutral, commodity | Yes | Yes | Partly | Yes |
| R5 open and benchmarked | rpingmesh open, no benchmark | Not available openly | Not available openly | This project |
| R6 solo-buildable by reuse | Yes (reuse rpingmesh) | Yes | Partly | Yes, if built in stages |
| Main risk | Path accuracy (ECMP) | Job data may not localize | Hardware and vendor lock | Integration effort |

## 5. Decision (proposed)

**D, the hybrid, built in stages, with probing as the localization backbone.**

**Open decision: is job context core or optional?** Two primary users are possible:

- **The network team** wants every degraded link found and fixed, whoever it affects. For them, probes plus counters are the product, and job context is optional enrichment.
- **The ML-infrastructure team** sees "training got slower" and needs to know whether to call the network team at all. For them, the job view and the "not the network" verdict are the product.

Job context still adds three things for the network team: it ranks many small issues by which ones are hurting expensive work right now; it answers the ML team's "is it you?" quickly; and some problems only appear under the job's own traffic (for example its elephant flows colliding under ECMP), which generic probes may not reproduce. Whether those justify making it core, rather than an add-on after the fabric-centric part works, is decided after G0 (operator conversations).

This changes one thing from the strategy doc. The strategy made job data plus counters the core and added probing later (P1, v0.6). Probing is the method proven in production for localization; job-side localization is not. So the localization evidence should come from probes plus counters from the start, and the job side should do what only it can: trigger, scope, impact, and the "not the network" verdict. The March spike still measures how much job data adds.

What makes fabriclens different from each existing tool is the **join** and the **benchmark**: no open tool combines the job's view with probe and counter evidence and publishes how often it is right.

## 6. Components

| Layer | Chosen | Alternatives considered | Why |
| --- | --- | --- | --- |
| NIC counters | rdma_exporter | own exporter; node_exporter | Already exports sysfs, ethtool PFC/FEC and mlx5 congestion counters; works on Soft-RoCE; node_exporter's collector failed on rxe |
| Switch counters | gnmic (gNMI/OpenConfig) | vendor APIs (NVUE, eAPI); SNMP | Vendor-neutral (R4); streaming; SNMP too coarse |
| Probing | rpingmesh | own probe mesh; Clockwork-style one-way delay | Open, RDMA-specific, runs on Soft-RoCE; one-way delay needs clock sync we can't build |
| Job data | NCCL Inspector, NCCL profiler plugin | parsing training logs | Official, Prometheus-friendly, also exists for AMD (RCCL) |
| Store and query | Prometheus + PromQL | InfluxDB, ClickHouse | Every exporter above speaks Prometheus; standard in GPU clusters |
| Dashboards | Grafana | own UI | Standard; operators already have it |
| Topology | **build**: LLDP (lldpd) + NCCL topology output + scheduler job info | manual config files | No tool joins job → port; this is gap 1 |
| Analysis and decision | **build** (Python) | ML anomaly detection | Must explain its evidence and confidence; gap 2 |
| Benchmark | **build**: fault injection + ground truth | none exists | Gap 3; the public credibility |

## 7. What we build

1. **Topology join:** job → ranks → hosts → NICs → switch ports → links.
2. **Diagnosis engine:** detected / correlated / localized as separate levels; a confidence that reflects sampling resolution and how many independent signals agree; an explicit "not the network" verdict.
3. **Benchmark:** reproducible fault injection with ground truth and published hit rates, misses included.

Everything else is reused and integrated.

## 8. Validation gates and pivot triggers

| Gate | When | Question | Pivot if the answer is bad |
| --- | --- | --- | --- |
| G0 | Jan 2027 | Do GPU-cluster operators find "is it the network, and where?" painful today? (2–3 conversations) | Rethink the problem before building the engine |
| G1 | Jan–Feb 2027 | Does rpingmesh run in our lab, and can probes plus counters localize an injected bad link in emulation? Soft-RoCE traffic goes through the kernel, so `tc netem` loss and delay should work as fault injection there (to verify) | If probing can't localize in emulation, lean on counters and switch telemetry (C-lite) |
| G2 | Mar 2027 | On a rented GPU cluster: what do job-side signals show when one rail degrades, and can they tell network from GPU? | If they can't scope or rule out, reduce the job side to time correlation and narrow the claims |
| G3 | May–Jun 2027 | On real ConnectX hardware and a switch: do probes and counters agree on the faulty port? | If not, the benchmark reports it honestly; adjust the engine |
| G4 | ongoing | Does Minerva open its collector, Clockwork offer a free tier, or rpingmesh add job correlation? | Integrate instead of compete; revisit the gap |

## 9. Open questions

- How well does rpingmesh follow real ECMP paths, and how does it map probes to links today?
- Which NCCL signals survive on the rented cluster (Inspector only, or profiler and NetInspector too)?
- How much probe traffic is acceptable on a production fabric?
- Should the first release target RoCE only (yes, per strategy) and when does InfiniBand follow?
