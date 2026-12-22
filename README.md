# Amit Manjarly

**AI/ML Systems Engineer · Distributed Systems · LLM Inference · GPU Computing · PyTorch · Computer Vision**

M.S. in Data Science & Analytics Engineering, Arizona State University

I build and optimize the systems that run AI models reliably at scale—spanning LLM inference infrastructure, distributed workload execution, GPU performance engineering, and applied machine learning under distribution shift.

[Portfolio](https://manjarly.vercel.app) · [LinkedIn](https://www.linkedin.com/in/manjarly) · [YouTube](https://www.youtube.com/@manjarly) · [LeetCode](https://leetcode.com/Manjarly/) · [Email](mailto:manjarly@asu.edu)

---

## Focus Areas

- **AI Inference Infrastructure:** Continuous batching, KV-cache memory management, quantization, streaming serving APIs, and latency/throughput profiling.
- **Distributed Systems & Orchestration:** Concurrency, scheduling, fault tolerance, backpressure, coordination protocols, and empirical scaling laws.
- **ML Systems & GPU Performance:** PyTorch internals, distributed training, kernel/memory profiling, and reproducible benchmarking.
- **Applied ML & Perception:** Open-world continual learning, distribution shift, OOD detection, and causal policy optimization.

---

## Featured Systems

### 1. [LLM Inference System](https://github.com/Manjarly/llm-inference-system)
**Domain:** AI Inference Infrastructure · Model Serving · Performance Engineering

Production-oriented LLM inference engine exploring the full execution path from prompt ingestion to token streaming—covering continuous batching, INT4/INT8 quantization, GPU telemetry, OpenAI-compatible streaming APIs, and load testing.

### 2. [Multi-Agent Coordination & Scaling](https://github.com/Manjarly/Multi-Agent-Coordination-and-Scaling)
**Domain:** Distributed Systems · Concurrency · Empirical Scaling

Systems study of multi-agent workload coordination and scaling under contention: Amdahl scaling up to N=64, collision handling without state corruption, workload-split efficiency analysis, observability, and the SCEP coordination protocol.

### 3. [Open-World Continual Learning for Autonomous Driving](https://github.com/Manjarly/Autonomous_Driving_Continual_Learning_Waymo)
**Domain:** Applied ML · Computer Vision · Continual Learning

Perception adaptation framework on the Waymo Open Dataset combining Elastic Weight Consolidation (EWC), zero-shot domain adaptation, OOD handling, and a 3D WebGL simulation engine to study adaptation without catastrophic forgetting.

### 4. [Counterfactual Policy Engine](https://github.com/Manjarly/counterfactual-policy-engine)
**Domain:** Causal ML · Distributed Execution · Ray

Spatio-temporal dynamic pricing and causal policy platform combining H3 grid simulation, Double Machine Learning elasticity estimation, and distributed execution with Ray.

---

## Open-Source Contributions

- **OpenCV ([`opencv/opencv`](https://github.com/opencv/opencv)):** Merged DNN sample fixes for YOLO NMS & empty-box handling ([PR #30687](https://github.com/opencv/opencv/pull/30687)) and Mask R-CNN preprocessing bounds ([PR #31865](https://github.com/opencv/opencv/pull/31865)).
- **Apple CoreML Tools ([`apple/coremltools`](https://github.com/apple/coremltools)):** PyTorch converter operator additions for `torch.hypot` ([PR #2896](https://github.com/apple/coremltools/pull/2896)) and `torch.deg2rad` / `torch.rad2deg` ([PR #2895](https://github.com/apple/coremltools/pull/2895)) *(in review)*.
- **OpenCV Zoo ([`opencv/opencv_zoo`](https://github.com/opencv/opencv_zoo)):** Bounding box format fix for `NMSBoxes` in `lpd_yunet` ([PR #321](https://github.com/opencv/opencv_zoo/pull/321)) *(in review)*.

---

## Additional Engineering Work

- [**GenRec-Implementation**](https://github.com/Manjarly/GenRec-Implementation) — LLM-backed recommendation ranker using prefill-only candidate scoring on Llama 3.2-1B targeting sub-25ms latency.
- [**interp-circuit-engine**](https://github.com/Manjarly/interp-circuit-engine) — Mechanistic interpretability suite in PyTorch with Top-K/Gated SAEs, Direct Logit Attribution, and activation steering.
- [**LLM-Fine-Tuning-STaR**](https://github.com/Manjarly/LLM-Fine-Tuning-for-Enhanced-Mathematical-Reasoning-STaR) — Self-Taught Reasoner fine-tuning experiments for mathematical reasoning.

---

## Technical Stack

| Area | Technologies |
|---|---|
| **Languages** | Python, C++, SQL, Bash |
| **ML & GPU** | PyTorch, CUDA, Triton, CoreML, OpenCV |
| **Systems & Infra** | AsyncIO, Ray, Docker, Linux, FastAPI, Prometheus / OpenTelemetry |
| **Engineering Practices** | Load & latency benchmarking, failure injection, reproducible evaluation, ADRs |

---

## Engineering Principles

- **Systems over demos:** Every project is built around concrete engineering trade-offs, failure modes, and architecture decisions rather than wrapper scripts.
- **Honest, reproducible benchmarks:** Separate real hardware measurements from simulated runs, and measure P50/P95/P99 latency, throughput, memory, and scaling curves.
- **Reliability by design:** Design for contention, backpressure, crash recovery, and distribution shift from the start.
