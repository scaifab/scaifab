# scaifab

**Control plane for disaggregated scientific AI across on-prem and neocloud fleets for Zero Trust orchestration and heterogeneous observability.**

[![License](https://img.shields.io/badge/License-Apache_2.0-0D7377.svg)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Pre--Alpha_%7C_ISC_2027_Preview-0F2744.svg)](#roadmap)
[![Website](https://img.shields.io/badge/Docs-scaifab.github.io-blue.svg)](https://scaifab.github.io)

**scaifab** ([scaifab.github.io](https://scaifab.github.io)) is an open-source, vendor-neutral control plane that eliminates GPU starvation, power waste, and data-governance friction for disaggregated scientific AI workloads across heterogeneous on-premises HPC (Slurm) and neocloud (Kubernetes / Slurm-on-K8s) infrastructure.

---

## Why `scaifab`?

Modern scientific AI workflows, spanning Numerical Weather Prediction (NWP) / climate foundation models, AI-coupled Computational Fluid Dynamics (CFD) surrogates, and long-context multi-modal reasoning, break traditional cluster boundaries:

1. **Compute & Power Mismatch:** Monolithic serving forces research centres to over-provision costly on-premises GPUs for peak memory bandwidth, leaving clusters underutilized (30–50%) off-peak while burning baseline power.
2. **Trust & Sovereignty Deficit:** Traditional HPC schedulers (such as Slurm) rely on perimeter-based trust models, blocking teams from bursting workloads to elastic neoclouds when sovereign atmospheric grids or proprietary CFD geometry meshes are involved.
3. **Blind Cross-Boundary Bottlenecks:** Splitting models across clusters (e.g., Prefill–Decode or Attention–FFN disaggregation) exposes intermediate KV caches and activations across wide-area networks (WANs), where static routing and network jitter starve expensive GPUs.

---

## Core Design Principles

* **Zero Trust Orchestration First (Negotiate -> Provision -> Expose):** Before any compute is allocated, `scaifab` lines up latency SLAs, inline Data Loss Prevention (DLP) policies, and cryptographic workload identities (SPIFFE/SPIRE). Once verified, it dynamically provisions neocloud Pods/VMs, wires micro-segmented mTLS/WireGuard tunnels, and registers them cleanly into Slurm so researchers keep their familiar UX.
* **Zero-Touch Wrapped in Zero-Trust:** Every automated edge or cloud provisioning action ("zero-touch") introduces a potential trust deficit. `scaifab` wraps future zero-touch edge onboarding inside a strict Zero-Trust cryptographic envelope, ensuring autonomous instruments and burst nodes self-assemble only after hardware/workload attestation and DLP verification.
* **Heterogeneous Observability Across Every Hop:** Correlates hardware metrics (NVIDIA DCGM, AMD SMI), inference stage queues (`vLLM` / `Dynamo`), and live WAN telemetry (`RTT`, jitter, effective throughput) across mixed silicon and schedulers.

---

## Architecture

```text
+-----------------------------------+       Zero-Trust WAN Overlay       +-----------------------------------+
|  TRUSTED ON-PREM / EDGE ENCLAVE   |      (SPIFFE mTLS + Inline DLP)    |   NEOCLOUD SPOT POOL (K8s/Slurm)  |
|                                   |  Transport-Agnostic: Internet,     |   (e.g., Soperator, Slinky, SUNK) |
|  [Sensitive Scientific Storage]   |  Direct Connect, SD-WAN, or NREN   |                                   |
|  (ERA5 Grids, CFD Meshes, Lab IO) |                                    |  [Memory-Bandwidth GPU Fleet]     |
|        | (0 Bytes Raw Egress)     |                                    |        ^                          |
|        v                          |                                    |        |                          |
|  [PREFILL WORKER (Compute-Bound)] | ===> Encrypted FP8/INT4 KV Cache =>|  [DECODE WORKER (High-Concurrency)]|
+-----------------------------------+                                    +-----------------------------------+
                 ^                                                                        ^
                 |                  +----------------------------------+                  |
                 +------------------|      scaifab CONTROL PLANE       |------------------+
                                    |  1. Zero-Trust & SLA Broker      |
                                    |  2. Dynamic Slurm/K8s Provisioner|
                                    |  3. Hop-by-Hop Telemetry Spine   |
                                    +----------------------------------+
                                           |                    |
                          +----------------+                    +----------------+
                          v                                                      v
    [SciAI Researchers & SciFM App Builders]                    [Enterprise / Platform UX]
    • CLI (scaifabctl trace) + Python SDK                       • Kubernetes Operator & CRDs
    • TTFT, TPOT, jitter & queue depth                          • Prometheus & Grafana dashboards
```

### Routing Modes (`v0.1` Reference: Hybrid Prefill–Decode)

* **Route A — Local Monolithic:** Selected for short contexts (`< 8k` tokens) where WAN transfer delay exceeds remote decode savings, or under `Air-Gapped Strict` DLP policies.
* **Route B — Hybrid Split PD (On-Prem Prefill -> Neocloud Decode):** Selected for long-context sovereign workloads (`8k–1M+` tokens) where local Prefill saturates sunk-cost FLOPs over massive ERA5/CFD contexts and compressed KV states stream securely to spot Decode workers (`0 Bytes` raw grid/mesh egress).
* **Route C — Full Neocloud Burst:** Selected for public/non-sensitive datasets during peak ensemble or submission spikes.

---

## Personas & UX

### 1. SciAI Researchers, HPC Admins & SciFM App Builders (`scaifabctl` + Python SDK)

* **For SciAI Researchers & HPC Admins:** Submit standard `sbatch` jobs while `scaifab` transparently provisions zero-trust neocloud burst capacity and exposes `mtr`-style hop-by-hop diagnostics (`scaifabctl trace`) across storage, Prefill, WAN, and Decode stages.
* **For SciFM Users & App Builders:** Call domain-specific Scientific Foundation Models (weather/climate, CFD aerodynamics, materials, genomics) via a lightweight **Python SDK (`import scaifab`)** or **OpenAI-compatible endpoint**, automatically enforcing per-app latency SLAs (`TTFT` / `TPOT`), spot-cost caps, and inline DLP protection so sovereign telemetry or proprietary CAD/CFD meshes never leak to external clouds.

```text
$ scaifabctl trace --job era5-ensemble-019 --route hybrid-pd

PIPELINE HOP                  ROLE            DELAY (RTT)   JITTER    QUEUE   THROUGHPUT    TRUST / DLP
──────────────────────────────────────────────────────────────────────────────────────────────────────────
 lustre-era5-zarr01 (UK)      Data Source     1.1 ms        0.1 ms    0/32    22.6 GB/s     OK (Local)
 slurm-gpu-node04 (On-Prem)   Prefill (FLOP)  138.4 ms      2.9 ms    2/8     5,140 tok/s   SPIFFE Verified
 scaifab-zt-gw01 (Edge)       DLP + INT4 KV   4.5 ms        0.3 ms    0/64    13.8 GB/s     0B Raw Grid Egress
 wan-eu-west-2 (Overlay)      mTLS Tunnel     18.2 ms       1.9 ms    —       108.6 Mbps    mTLS Active
 neocloud-spot-pod09 (K8s)    Decode (MemBW)  23.7 ms       1.6 ms    4/64    66.8 tok/s    SPIFFE Verified
──────────────────────────────────────────────────────────────────────────────────────────────────────────
END-TO-END KPIs:  TTFT: 185.9 ms  |  TPOT: 14.9 ms/tok  |  On-Prem GPU Util: 93%  |  Est. Cost: $0.0039
BOTTLENECK HINT: WAN uplink at 98.7% capacity (108.6/110 Mbps) — INT4 KV compression active (4.2x)
```

### 2. HPC Grid, Neocloud & Enterprise Platform Teams (Kubernetes Operator + Prometheus/Grafana)

* **For Enterprise Platform Teams:** Manage routing and compliance policies declaratively via Kubernetes CRDs (`DisaggregatedPipeline`, `TrustPolicy`) and monitor fleet-wide SLA compliance, power efficiency (`Watts/token`), spot cost attribution, and SPIFFE/DLP audit logs via OpenTelemetry, Prometheus, and Grafana. 
* **For HPC Grid & Neocloud Operators:** Federate idle university, national lab, and neocloud GPU cycles into a shared compute grid, enforcing zero-trust tenant isolation and instant Slurm preemption failover when local priority jobs arrive.

---

## Quickstart: Policy Simulation (`v0.1-alpha`)

> **Project Status:** `scaifab` is currently in active **Pre-Alpha (v0.1)** development ahead of **ISC High Performance 2027**. Interfaces and policies are evolving rapidly and are intended for research evaluation and pilot testing rather than production clusters.

```bash
# v0.1-alpha DevX ... **coming soon** 
git clone https://github.com/scaifab/scaifab.git
cd scaifab
go build -o bin/scaifabctl ./cmd/scaifabctl

# Dry-run routing decision across a 110 Mbps institutional uplink
./bin/scaifabctl simulate \
  --model Qwen/Qwen2.5-7B-Instruct \
  --context-tokens 16384 \
  --kv-quant int4 \
  --wan-mbps 110 \
  --dlp-tier sovereign
```

---

## Roadmap

* **Q1 2027 (`v0.1` Alpha):** Core Go policy decision engine, `scaifabctl` (`simulate` & `trace` CLI) + Python SciFM SDK, SPIFFE/SPIRE workload attestation, and `vLLM` split Prefill–Decode reference connector.
* **Q2 2027 (`v0.2` Pilot Release):** Bare-metal Slurm (`slurmrestd`) + Kubernetes/Slurm-on-K8s dynamic provisioning adapters, inline DLP metadata inspection, and Prometheus/Grafana dashboards for **ISC 2027 (Hamburg)**.
* **H2 2027 (`v0.3` Zero-Touch Edge & Attention–FFN):** Zero-touch edge instrument onboarding inside the Zero-Trust envelope, Attention–FFN disaggregation, and multi-silicon telemetry (NVIDIA, AMD Instinct, SRAM/LPU pools).

---

## Design Partners & Contributing

Looking for **2–3 HPC centres, university RSE groups, or regulated R&D teams** as early design partners for `v0.1` pilot testing.

* Open an issue at [github.com/scaifab/scaifab/issues](https://github.com/scaifab/scaifab/issues) to collaborate.
* Licensed under the [Apache License 2.0](LICENSE).
