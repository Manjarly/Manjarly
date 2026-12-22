# Amit Manjarly

**AI/ML Systems Engineer · Distributed Systems · LLM Inference · GPU Computing · PyTorch · Computer Vision**

M.S. in Data Science & Analytics Engineering, Arizona State University

I build and optimize the systems that run AI models reliably at scale—spanning LLM inference infrastructure, distributed workload orchestration, distributed ML training & kernel fusion, and applied machine learning under distribution shift.

[Portfolio](https://manjarly.vercel.app) · [LinkedIn](https://www.linkedin.com/in/manjarly) · [YouTube](https://www.youtube.com/@manjarly) · [LeetCode](https://leetcode.com/Manjarly/) · [Email](mailto:manjarly@asu.edu)

---

## Flagship AI Infrastructure & ML Systems

### 1. [LLM Inference System](https://github.com/Manjarly/llm-inference-system)
**Domain:** AI Inference Infrastructure · Continuous Batching · Quantization

High-throughput PyTorch/FastAPI serving engine with true batched prefill & decode (`BatchedKVCache` with dynamic slot compaction and leading-pad trimming), thread-safe scheduling with prefill token budgets, W8A16/W4A16 quantization, OpenAI-compatible SSE streaming, Prometheus metrics, and 4 ADRs.
- **Measured (Apple M3 MPS, `Qwen/Qwen2.5-0.5B`):** **37.4 tok/s** continuous batching (**1.67×** vs. sequential, **1.90×** vs. static), **8.7×** lower median TTFT (`6,193.7 ms → 715.2 ms`), and **4.17×** W4A16 memory compression (`1,884.6 MB → 451.8 MB`).

### 2. [Distributed AI Workload Orchestration Engine](https://github.com/Manjarly/Distributed_AI_Workload_Operator)
**Domain:** Distributed Systems · C++17 Scheduling · Fault Tolerance

Control plane and AsyncIO worker runtime featuring a compiled **C++17 native scheduler** (FIFO, Priority+Aging, 4D Best-Fit, Multi-Tenant DRF), ACID SQLite WAL state store, DAG dependency resolution, **lease-based ownership with monotonic fencing tokens**, full-jitter backoff + DLQ, Prometheus metrics, and 5 ADRs.
- **Measured (Single-Host Apple Silicon):** **11.02×** faster P50 scheduling in C++17 vs. Python at 100 jobs (**4.04×** at 2,500 jobs), **30.78×** local scaling across 1→32 workers (`1,307.7 jobs/s`), **4.8×** lower quiet-tenant P50 under DRF vs. FIFO, and **36/36** zero-loss recovery after killing 50% of workers mid-flight.

### 3. [Distributed ML Training & Performance Engineering Platform](https://github.com/Manjarly/Distributed_ML_Training_and_Performance_Engineering_Platform)
**Domain:** ML Systems · Distributed Training · Kernel Fusion

First-principles PyTorch + C++17 + Triton training platform implementing reverse-order **Bucketed Overlap DDP** (async backward-hook AllReduce), **ZeRO-1 sharded AdamW**, fused **RMSNorm & SwiGLU** kernels (Triton CUDA + multi-threaded C++17), activation checkpointing, atomic SHA-256 distributed checkpointing, and 5 ADRs.
- **Measured:** **2.9×** lower post-backward comm wait (`17.24 ms → 5.93 ms`) and **+16%** throughput with Bucketed Overlap DDP (4 ranks, CPU `gloo`), **4.09×** smaller Rank-0 optimizer state with ZeRO-1 (`16.51 MB → 4.04 MB`), and **1.91×** faster RMSNorm (`35.01 GB/s`) / **1.20×** faster SwiGLU in multi-threaded C++17 vs. PyTorch eager.

---

## Applied ML & Systems Research

- [**Multi-Agent Coordination & Scaling**](https://github.com/Manjarly/Multi-Agent-Coordination-and-Scaling) — Empirical scaling laws up to N=64, collision handling without state corruption, workload-split efficiency, and the SCEP protocol.
- [**Open-World Continual Learning for Autonomous Driving**](https://github.com/Manjarly/Autonomous_Driving_Continual_Learning_Waymo) — Waymo Open Dataset perception adaptation combining Elastic Weight Consolidation (EWC), zero-shot domain adaptation, and a 3D WebGL simulation engine.
- [**Counterfactual Policy Engine**](https://github.com/Manjarly/counterfactual-policy-engine) — Spatio-temporal dynamic pricing and causal policy platform with H3 grid simulation, Double ML elasticity estimation, and distributed Ray execution.
- [**GenRec-Implementation**](https://github.com/Manjarly/GenRec-Implementation) — LLM-backed recommendation ranker using prefill-only candidate scoring on Llama 3.2-1B targeting sub-25ms latency.
- [**interp-circuit-engine**](https://github.com/Manjarly/interp-circuit-engine) — Mechanistic interpretability suite in PyTorch with Top-K/Gated SAEs, Direct Logit Attribution, and causal activation steering.

---

## Open-Source Contributions

- **OpenCV ([`opencv/opencv`](https://github.com/opencv/opencv)):** Merged DNN sample fixes for YOLO NMS & empty-box handling ([PR #30687](https://github.com/opencv/opencv/pull/30687)) and Mask R-CNN preprocessing bounds ([PR #31865](https://github.com/opencv/opencv/pull/31865)).
- **Apple CoreML Tools ([`apple/coremltools`](https://github.com/apple/coremltools)):** PyTorch converter operator additions for `torch.hypot` ([PR #2896](https://github.com/apple/coremltools/pull/2896)) and `torch.deg2rad` / `torch.rad2deg` ([PR #2895](https://github.com/apple/coremltools/pull/2895)) *(in review)*.
- **OpenCV Zoo ([`opencv/opencv_zoo`](https://github.com/opencv/opencv_zoo)):** Bounding box format fix for `NMSBoxes` in `lpd_yunet` ([PR #321](https://github.com/opencv/opencv_zoo/pull/321)) *(in review)*.

---

## Technical Stack

| Area | Technologies |
|---|---|
| **Languages** | Python, C++17, SQL, Bash |
| **ML & GPU** | PyTorch, `torch.distributed`, CUDA, Triton, CoreML, OpenCV |
| **Systems & Infra** | AsyncIO, Ray, FastAPI, SQLite WAL, PostgreSQL, Redis, Docker, Kubernetes, Prometheus / OpenTelemetry |
| **Engineering Practices** | Reproducible benchmarking, failure/chaos injection, memory & bandwidth profiling, ADRs |
