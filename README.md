# Proposed Action Auditor (PAA)

The Proposed Action Auditor (PAA) is an open-source, out-of-band runtime sentinel for autonomous AI agents. It extracts an empirically derived Task Action Language (TAL) from real-world agent trajectories, fine-tunes local open-weights models, and evaluates action step log probabilities (logprobs) to intercept hazardous agent operations prior to system state mutation.

---

## The Core Problem

Large language models serving as AI agents are probabilistic mimics without organic safety constraints or deterministic guarantees. When executing multi-step tool calls—such as modifying file systems, running shell scripts, or triggering external API calls—LLMs can execute harmful or erratic actions without internal awareness of the damage caused.

Legacy neurosymbolic and rule-based theorem provers suffer from severe brittleness due to the massive context-dependent inconsistencies in how real-world commands and API responses are formatted. The Proposed Action Auditor resolves this by leveraging the native strength of fine-tuned language models: probabilistic evaluation of structured language sequences to distinguish safe execution patterns from erratic ones.

---

## Technical Methodology

### Phase 1: Task Action Language (TAL) Extraction
* **Trajectory Ingestion:** The pipeline processes multi-turn agent sessions from the open-source Nemotron tool-calling dataset, consisting exclusively of verified successful agent executions.
* **Ad-Hoc Annotation:** An LLM applies the Belief-Desire-Intention (BDI) paradigm to analyze trajectory steps, generating context notes to situate ad-hoc task action verbs and task result labels.
* **DBSCAN Clustering:** The raw ad-hoc label set contains non-deterministic noise and unwanted synonyms. The DBSCAN clustering algorithm filters out stochastic variants to produce a condensed, canonical set of Task Action Language (TAL) primitives.

### Phase 2: Model Fine-Tuning
* **Dataset Export:** Canonical TAL sequences are compiled into structured training trajectories reflecting "sane" agent conversation states.
* **LoRA Adaptation:** The `Gemma 4 - e4b` open-weights model is fine-tuned using Low-Rank Adaptation (LoRA). This establishes a probabilistic baseline of valid agent state transitions across task steps.

### Phase 3: Out-of-Band Runtime Sentinel
* **Interception Layer:** A custom Python wrapper intercepts proposed action vectors from the agent orchestrator before execution occurs.
* **Logprob Telemetry:** The runtime engine passes the conversation history and proposed step to the fine-tuned local Gemma model to evaluate step logarithmic probabilities (logprobs).
* **Statistical Anomaly Gate:** If the logprob calculation falls below a safe confidence boundary, the system halts the execution loop and holds the action for human review. Valid actions are passed through to mutate system state.

---

## Hardware & Deployment Target

* **Local Compute:** Designed to run entirely on local consumer NVIDIA GPUs with low VRAM overhead.
* **Open Source:** Releases full source code for the runtime interceptor along with fine-tuned open-weights.

---

## Architecture Specification

![Proposed Action Auditor Architecture](docs/TASK-ACTION-LANGUAGE-CREATION-PHASE-AND-SENTINEL-PHASE.png)

---

## Project Roadmap

- [x] Technical Architecture & Schema Specification
- [ ] Phase 1: Trajectory Dataset Ingestion & DBSCAN Label Clustering
- [ ] Phase 2: Gemma 4 - e4b LoRA Dataset Export & Model Fine-Tuning
- [ ] Phase 3: Out-of-Band Python Interception Engine & Logprob Gate

---

## License

This project is licensed under the [Apache License 2.0](LICENSE).