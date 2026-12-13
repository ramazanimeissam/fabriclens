# fabriclens architecture: options and decision

Status: **draft for review**, 13 Dec 2026. A living document: each validation gate below can change it, and every change gets an ADR in `docs/adr/`.

**Evidence rule:** every claim about another tool either links a public source or is marked *unknown*. We only know what vendors publish; where their docs are silent, we say so instead of guessing.

## 1. Goal

Continuously find **degraded components in an RDMA fabric** (a link, a switch port, a NIC), **explain the likely cause** (errors, congestion, flapping, misconfiguration), and give the operator the evidence to fix it. Do it openly, for any switch vendor, and **publish how accurate it is** against injected faults.

The fabric is shared: a bottleneck gets fixed regardless of which workloads it hurts. Job context is an optional convenience, not the core (section 5).

## 2. Requirements

| # | Requirement | Why |
| --- | --- | --- |
| R1 | Detect fabric degradations continuously, not only when someone complains | Grey failures (slow but not down) hurt every collective that crosses them |
| R2 | Localize to a component: link, switch port or NIC | "Something in the network" is not actionable |
| R3 | Explain the likely cause from counters and telemetry | The operator needs to know whether to swap an optic, fix a config or rebalance traffic |
| R4 | Work with any switch vendor and commodity hardware | Vendor tools already cover their own switches |
| R5 | Open, reproducible, with published accuracy against injected faults | No open tool publishes this (see positioning) |
| R6 | Buildable by one person at about 8 h/week, mostly by reusing existing tools | Hard constraint |
| R7 (optional, later) | Show when jobs ran on the same timeline | Lets an operator line up "the job got slow" with fabric history at a glance |

## 3. Four candidate architectures

### A. Active probing mesh

Small agents on every host send test packets between NIC pairs, constantly. Each probe's path through the fabric is known or inferred. When probes that share one link all get slower or lossy, that link is the suspect ("network tomography").

- **Who does this:** Clockwork FleetLens (one-way delay every 10 ms with its own sub-microsecond clock sync, per [StorageNewsletter, Oct 2026](https://www.storagenewsletter.com/2026/10/13/it-press-tour-70-clockwork/)); Microsoft's Pingmesh; R-Pingmesh (SIGCOMM'24, RDMA-specific) and its open reimplementation **rpingmesh**.
- **Strengths:** used in production at large operators; finds grey failures that raise no error counter; vendor-neutral.
- **Weaknesses:** one-way delay needs very precise clock sync, which is research-grade work; round-trip probing avoids it but is less precise. Probes must follow the same ECMP paths as real traffic, or they measure the wrong path. Probing finds *where*, but says little about *why*.

### B. Job-centric correlation

Start from the job's own performance data (NCCL Inspector and profiler), find the slow ranks and the moment, map them to NICs and switch ports, and check which counters moved.

- **Who does this:** NVIDIA Minerva (commercial, NVIDIA stack; its telemetry rates and accuracy are *unknown* from public material), CoreWeave Straggler Detection (stops at node), research such as Mycroft and Holmes.
- **Strengths:** starts from a symptom users report; adds no traffic.
- **Weaknesses for our goal:** only sees problems when a job notices them (fails R1); whether job data can localize to a link is unproven.

### C. Switch-centric telemetry

Read the fabric directly: streaming telemetry (gNMI), port and queue counters, drops, pause frames, sampled flows (sFlow), or per-packet path telemetry (INT).

- **Who does this:** Arista CloudVision, Juniper Apstra, Cisco Nexus Dashboard, NVIDIA NetQ/UFM; research such as Hawkeye.
- **Strengths:** sees inside the switches; best source for *why* (R3).
- **Weaknesses:** fine-grained features (INT, high-rate queue telemetry) need specific hardware and are vendor-specific; basic gNMI counters are vendor-neutral but say little about *where* a grey failure sits on its own.

### D. Hybrid

Probes say **where**, NIC and switch counters say **why**, topology connects them. Job data is optional.

## 4. Comparison

| | A. Probing | B. Job-centric | C. Switch-centric | D. Hybrid (A + C-lite + NIC counters) |
| --- | --- | --- | --- | --- |
| R1 continuous detection | Yes | No, only when a job notices | Yes | Yes |
| R2 localizes a component | Yes | Unproven | Partly; INT needs special hardware | Yes |
| R3 explains the cause | Weak | Partly | Yes | Yes |
| R4 vendor-neutral, commodity | Yes | Yes | Basic counters yes, INT no | Yes |
| R5 open and benchmarked | rpingmesh open, no benchmark | Not available openly | Not available openly | This project |
| R6 solo-buildable by reuse | Yes (rpingmesh) | Yes | Partly | Yes, in stages |

## 5. Decision (proposed)

**D: fabric-centric hybrid.** Probes (rpingmesh) localize, NIC counters (rdma_exporter) and switch counters (gNMI) explain the cause, a topology map connects them, and the results are benchmarked against injected faults.

**Job context is out of the core.** Arguments considered and rejected as reasons to make it core:

- *Prioritizing issues by job impact:* a fabric with many simultaneous issues needs all of them fixed; ranking is not the product.
- *Answering the ML team's "is it the network?":* fabric history answers it. If the fabric was healthy in that time window, it wasn't the network.
- *Problems that only appear under a job's traffic:* monitoring history plus the job's run time localizes them; the job can be rerun while watching.

R7 (job runs marked on the timeline, for example as Grafana annotations) stays as a small optional feature.

**Open decision: inside rpingmesh, or a separate project?** Link localization is on rpingmesh's own roadmap (issue #145). Options:

1. Contribute localization **to rpingmesh**; fabriclens becomes the cause-analysis and benchmark layer around it.
2. Build localization **in fabriclens**, using rpingmesh only as a probe source.

Decided in January 2027 after reading rpingmesh's code and talking with its maintainer. Option 1 is preferred if the maintainer agrees: contributing to the existing open tool beats competing with it.

## 6. Components

| Layer | Chosen | Alternatives considered | Why |
| --- | --- | --- | --- |
| Probing | rpingmesh | own probe mesh; one-way-delay probing | Open, RDMA-specific, runs on Soft-RoCE; one-way delay needs clock sync we can't build |
| NIC counters | rdma_exporter | own exporter; node_exporter | Already exports sysfs, ethtool PFC/FEC and mlx5 congestion counters; works on Soft-RoCE; node_exporter's collector failed on rxe |
| Switch counters | gnmic (gNMI/OpenConfig) | vendor APIs (NVUE, eAPI); SNMP | Vendor-neutral (R4); streaming; SNMP too coarse |
| Store and query | Prometheus + PromQL | InfluxDB, ClickHouse | Every source above speaks Prometheus; standard in GPU clusters |
| Dashboards | Grafana | own UI | Standard; operators already have it |
| Topology | **build**: LLDP (lldpd) + rpingmesh's view + config | manual files | Connecting probe paths, NICs and switch ports is gap 1 |
| Localization and cause | **build or contribute** (section 5) | ML anomaly detection | Must explain its evidence and confidence; gap 2 |
| Benchmark | **build**: fault injection + ground truth | none exists | Gap 3; the public credibility |
| Job timeline (R7, optional) | Grafana annotations from the scheduler | full job correlation | Enough for the operator's own correlation |

## 7. What we build

1. **Topology:** probe paths ↔ NICs ↔ switch ports ↔ links.
2. **Localization and cause analysis:** combine probe results with NIC and switch counters; report *where* and *why* with a confidence; keep "detected", "correlated" and "localized" separate. Possibly as a contribution to rpingmesh (section 5).
3. **Benchmark:** reproducible fault injection with ground truth and published hit rates, misses included.

Everything else is reused and integrated.

## 8. Validation gates and pivot triggers

| Gate | When | Question | Pivot if the answer is bad |
| --- | --- | --- | --- |
| G0 | Jan 2027 | Do GPU-cluster operators struggle to find degraded links today? Do they care about job context, or only fabric health? (2–3 conversations) | Rethink the problem before building |
| G1 | Jan–Feb 2027 | Does rpingmesh run in our lab, and can probes plus counters localize an injected bad link in emulation? Soft-RoCE traffic passes through the kernel, so `tc netem` loss and delay should work as fault injection (to verify) | If probing can't localize in emulation, lean on counters and switch telemetry |
| G2 | Mar 2027 | The rented-cluster spike: re-scope it by ADR now that job-side signals are no longer core (for example, test probes and counters on a real RDMA fabric, if the provider allows it) | If no provider allows it, move real-hardware validation to the home lab |
| G3 | May–Jun 2027 | On real ConnectX hardware and a switch: do probes and counters agree on the faulty port? | If not, the benchmark reports it honestly; adjust the analysis |
| G4 | ongoing | Does rpingmesh ship localization, Minerva open its collector, or Clockwork offer a free tier? | Integrate instead of compete; focus on the benchmark |

## 9. Open questions

- How does rpingmesh map probes to links today, and how well does it follow real ECMP paths?
- What does the rpingmesh maintainer think of contributed localization?
- How much probe traffic is acceptable on a production fabric?
- RoCE first (yes); when does InfiniBand follow?
