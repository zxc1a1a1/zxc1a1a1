# Pinrui Yan

M.S. student (expected 2028) working on **LLM inference infrastructure** and **AI agent systems** in Go and Python.
Open to 3–6 month engineering internships (available immediately).

[Email](mailto:yunqun6@gmail.com) · [All Pull Requests](https://github.com/search?q=author%3Azxc1a1a1+is%3Apr&type=pullrequests)

## Open Source Contributions

**7 merged**

### [vllm-project/aibrix](https://github.com/vllm-project/aibrix) (1 merged)

- [#4121](https://github.com/vllm-project/aibrix/pull/4121) — Scoped PD prefill prefix-cache matching by `cache_salt` across the shared prefix index (Issue [#4089](https://github.com/vllm-project/aibrix/issues/4089))

### [HarnessRouter/harnessrouter](https://github.com/HarnessRouter/harnessrouter) (2 merged)

- [#1076](https://github.com/HarnessRouter/harnessrouter/pull/1076) — Added opt-in DeepTutor harness backend wired to `round_loop.py` (Issue [#895](https://github.com/HarnessRouter/harnessrouter/issues/895))
- [#1067](https://github.com/HarnessRouter/harnessrouter/pull/1067) — Added generic round-level agent loop scheduler with cancellation and budget limits

### [inclusionAI/AntOmniEvo](https://github.com/inclusionAI/AntOmniEvo) (2 merged)

- [#72](https://github.com/inclusionAI/AntOmniEvo/pull/72) — Enforced `max_candidate_num` in MAP-Elites with two-tier archive trimming
- [#70](https://github.com/inclusionAI/AntOmniEvo/pull/70) — Enforced hard constraints before Pareto selection, adaptive binning, and reflection acceptance in MAP-Elites

### [NVlabs/nanolize](https://github.com/NVlabs/nanolize) (2 merged)

- [#125](https://github.com/NVlabs/nanolize/pull/125) — Prevented `OperationCancelled` from re-raising during `except`/`finally` unwinding and subprocess cleanup, fixing orphan/FD leaks and preserving cancel-time cleanup & usage records
- [#113](https://github.com/NVlabs/nanolize/pull/113) — Fixed AST static-import and self-check false negatives on bare annotations and `TYPE_CHECKING` blocks

## Technical Focus

- **Languages:** Go, Python, TypeScript
- **Systems:** LLM serving & KV-cache routing, Kubernetes (Kind), concurrency & cancellation lifecycle
- **Agents:** Agent harnesses (MCP / A2A / AG-UI), self-evolving agents / auto-evolution (MAP-Elites)
