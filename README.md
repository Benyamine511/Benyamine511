### Hi, I'm Benyamine Mazouni

Passionate AI Engineer building open-source Python infrastructure for **reliable, verifiable AI agents** — turning fragile LLM workflows into deterministic, production-ready systems you can trust.

#### Open-Source Stack

| Package | Focus | Install |
| :--- | :--- | :--- |
| **[petri-decide](https://github.com/Benyamine511/petri-decide)** | Verifiable agent orchestration: formal Petri-net verification before execution, local non-generative routing with conformal calibration, PII/egress guard, and HMAC-signed audit trails | `pip install petri-decide` |
| **[cjson-context](https://github.com/Benyamine511/cjson-context)** | Stateful context engineering: two-channel architecture (data + reasoning), delta sync, and token-budgeted context projection for multi-agent Python pipelines | `pip install cjson-context` |
| **[tool-once](https://github.com/Benyamine511/tool-once)** | Zero-dependency idempotency guard, duplicate-loop breaker, and deterministic cassette replay for LLM agent tool calls | `pip install tool-once` |

#### Engineering Principles

- **Verify before executing** — catch deadlocks, policy violations, and runaway loops before they hit production.
- **Measure, don't guess** — back every claim with reproducible tests, benchmarks, and adversarial edge-case coverage.
- **Minimal surface** — strict typing, clean APIs, and zero unnecessary runtime dependencies.
