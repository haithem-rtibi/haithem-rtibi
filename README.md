# `haithem-rtibi`

**AI-First Full-Stack & AI Agent Harness Engineer**  
Building test-gated `TypeScript / Next.js` systems, `Harness-of-Harnesses` multi-agent workflows, and zero-unsafe `Rust` backends.

[![Email](https://img.shields.io/badge/MAIL-haitjemrtibi%40gmail.com-0F172A?style=flat-square&labelColor=1E293B&color=0F172A)](mailto:haitjemrtibi@gmail.com)
[![Timezone](https://img.shields.io/badge/TZ-Tunisia_UTC%2B1_CET-0F172A?style=flat-square&labelColor=1E293B&color=0F172A)](https://github.com/haithem-rtibi)
[![Status](https://img.shields.io/badge/STATUS-Open_to_100%25_Remote-059669?style=flat-square&labelColor=064E3B&color=059669)](mailto:haitjemrtibi@gmail.com)

```toml
[engineer]
name     = "Haithem Rtibi"
role     = "AI-First Full-Stack & AI Agent Harness Engineer"
focus    = ["Systems Architecture", "Harness-of-Harnesses", "TypeScript / Next.js", "Rust Protocols", "MCP"]
delivery = "High-velocity AI-first shipping backed by automated test & security gates"
```

---

### `01.` Engineering Workflow (`Harness-of-Harnesses`)

I design **AI Agent Harnesses** to ship test-gated software fast without sacrificing reliability — moving beyond single-prompt coding into structured **Human-to-Harness** and **Harness-to-Harness** execution.

| Stage | Mechanism | Engineering Outcome |
| :--- | :--- | :--- |
| **`01` Human-to-Harness** | Architecture Decision Records (`ADRs`), typed contracts, and explicit system invariants | Explicit invariants before code generation |
| **`02` Harness-of-Harnesses** | Scoped multi-agent orchestration across planning, implementation, and adversarial review | High-velocity shipping across multi-division codebases without bottlenecks |
| **`03` Deterministic Gates** | Automated unit/E2E suites, RBAC boundaries, causal guardrails, and human-in-the-loop checks | Automated test & security boundaries before merge |
| **`04` CI-Gated Ship** | Iterative delivery, strict CI checks, and zero-drift specs across `TypeScript`, `Rust`, and `MCP` | Pragmatic, maintainable systems built to evolve fast |

---

### `02.` Flagship Systems Engineering — **AgroVolt AI** *(Private Team Monorepo)*

> **Role:** Division Lead (`packages/smp`, `services`, `firmware`) · System Architect *(separate Hardware PCB & SaaS tracks; co-reviewed PRs)*  
> **Period:** Nov–Dec 2026 · **Context:** Multi-disciplinary team for **Horizon'UP 2027** (*AI & Energy*, ENSIIE Paris)  
> **Verification:** [Official Horizon University Announcement — Horizon'UP 2027](https://www.facebook.com/share/p/1L2BX8uW3k/) · *`PR #82` snapshot; live architecture, code & preprint `v1.4` walkthrough on request.*  
> **Verified Baseline (`PR #82`):** `13` Rust workspace crates (`+1` excluded `smp-esp32`) · `7` `#![no_std]` · `#![forbid(unsafe_code)]` · `0` Clippy/Rustdoc warnings · `191/191` host/E2E tests · **Host/SIL simulated only (`0%` physical HW tested)**

| Subsystem | Architecture & Engineering Scope | Status |
| :--- | :--- | :---: |
| **`SMP/1` Binary Protocol** | `7` crates (`5` `#![no_std]`), `#![forbid(unsafe_code)]`, `Noise_IK`, `Ed25519`, `BLAKE2s` · `110/110` tests · `62 B` vs `179 B` JSON (`-65.4%`) | ![Host Verified](https://img.shields.io/badge/HOST_VERIFIED-059669?style=flat-square) |
| **Rust Services & Gateway** | `axum`, `tokio`, `sqlx` (`SQLite WAL` / `PostgreSQL`), encrypted cloud-relay tunnel, passive `Shadow Twin` · `45/45` tests · `99 µs` TCP `p99` (`90 µs` under `16` tarpits, SIL) | ![Host Verified](https://img.shields.io/badge/HOST_VERIFIED-059669?style=flat-square) |
| **AI Bridge & Guardrails** | Rust `services/smp-ai-bridge` (`10/10` within `services/` tests) enforcing proposal & confirmation guardrails for agent tool commands | ![Bridge Done](https://img.shields.io/badge/BRIDGE_DONE-059669?style=flat-square) |
| **Embedded MCU Runtime** | `#![no_std]` `smp-esp32` logic & fail-safe policy (`0%` AI on MCU) · `36/36` host tests · `0%` physically tested on silicon (`Board v1.2` / `Pi 2` / `380V` pending `[FW-05]`) | ![HW Pending](https://img.shields.io/badge/HW_PENDING-D97706?style=flat-square) |
| **Multi-Tenant SaaS & PWA** | Architecture & contracts designed by me; implemented by separate SaaS track (`Next.js 16`, `React 19`, `PostgreSQL`, `Drizzle ORM`, `Better Auth`, offline failover / outbox queue design) | ![Architected](https://img.shields.io/badge/ARCHITECTED-0F4C81?style=flat-square) |
| **5-Layer AI, MCP & Bring-Up** | `ai/` track (5-layer AI, RBAC-isolated `MCP`, hybrid RAG `pgvector` / `sqlite-vec` / FTS5: `[AI-01]` unlocked → `[AI-00, AI-02..06]`), hardware bring-up `[FW-05]`, and ENSIIE Paris jury demo | ![In Progress](https://img.shields.io/badge/IN_PROGRESS-D97706?style=flat-square) |

*Host/SIL benchmarks (`smp-bench --release`, `PR #82`): `9 / 10 / 19 µs` InMemory RTT · `10,000/10,000` 1-bit + `2,000/2,000` 3-bit EMI & `256/256` truncated UART rejected · `0.0%` stale replay · `100%` `BLAKE2s` tamper detection · `250 ms` dry-run / `400 ms` USB cutoffs (`<500 ms`). Earlier preprint `v1.4` snapshots `152/152` tests (paper text MIT-licensed).*

---

### `03.` Selected Open-Source Work

| Repository | Scope | Artifacts |
| :--- | :--- | :--- |
| [**`Competition-Platform`**](https://github.com/haithem-rtibi/Competition-Platform) *(`v1.0.0`)* | Open-source competition/hackathon monorepo (`Turborepo`, `Next.js 16`, `React 19`, `Supabase PostgreSQL + RLS`): `12` SQL migrations, triggers, hardened `SECURITY DEFINER` RPCs, leader-only auth, flexible judge modes, and `@dnd-kit` roster board. **Green GitHub Actions CI (`148/148` `Vitest` tests; action guards mocked, not live PG RLS integration tests).** *Not deployed live yet; `v2.0` roadmap in planning.* | `TypeScript` · `MIT` · [CI Green](https://github.com/haithem-rtibi/Competition-Platform/actions) |
| [**`eco-lave`**](https://github.com/haithem-rtibi/eco-lave) | Hybrid physical/digital e-commerce platform (`Laravel 13`, `Filament v5`, `Alpine.js`, `Tailwind CSS`): dual-factor tracking with server-side redaction, private receipt storage, `lockForUpdate()` atomic stock, `FR/AR/TN/EN` RTL/LTR, PWA, and `12` `PHPUnit` feature test files. *Base deployed for a live Tunisian storefront; GitHub CI & repo cleanup pending.* | `PHP` · `Laravel 13` · `12` test files |
| [**`gemma-4-e4b-tunisian-lora`**](https://github.com/haithem-rtibi/gemma-4-e4b-tunisian-lora) | 4-bit `QLoRA` fine-tune of Google **Gemma 4 E4B** for Tunisian Arabic & Arabizi reasoning, with CPU-only `GGUF` (`llama.cpp`) benchmarks. | `Python` · `Unsloth` · [Hugging Face Weights](https://huggingface.co/haithem-rtibi/gemma-4-e4b-tunisian-lora) |
| [**`antigravity-arabic-rtl`**](https://github.com/haithem-rtibi/antigravity-arabic-rtl) | Open-source plugin enforcing Right-to-Left (RTL) & Bidirectional (BiDi) isolation for mixed Arabic/code AI engineering workflows. | `MIT` · `6 ★` |
| [**`BlindCell`**](https://github.com/haithem-rtibi/BlindCell) *(Open R&D Sandbox)* | Non-production research lab & multi-agent planning workflow (`v1 → v3`, **docs & specs only — no code/benchmarks**). Orchestrated a 4-agent adversarial technical roundtable and a 2-agent Human+AI workflow debate, opening the result for human and AI contributors. | `R&D` · `MIT` · [`STATUS.md`](https://github.com/haithem-rtibi/BlindCell/blob/main/STATUS.md) |

---

### `04.` Stack & Tooling

**AI & Agent Harnesses**  
<kbd>AI Agent Harness Engineering</kbd> <kbd>Harness-of-Harnesses</kbd> <kbd>Human-to-Harness</kbd> <kbd>MCP</kbd> <kbd>RAG (pgvector / sqlite-vec / FTS5)</kbd> <kbd>Tool-Calling Guardrails</kbd> <kbd>QLoRA / GGUF (llama.cpp)</kbd>

**Full-Stack & Web**  
<kbd>TypeScript</kbd> <kbd>Next.js 16</kbd> <kbd>React 19</kbd> <kbd>Turborepo</kbd> <kbd>Tailwind CSS</kbd> <kbd>shadcn/ui</kbd> <kbd>Alpine.js</kbd> <kbd>Laravel 13 / Filament v5</kbd> <kbd>REST / WebSockets</kbd> <kbd>Offline-First PWA</kbd>

**Backend, Data, Testing & Systems**  
<kbd>Rust (tokio · axum · sqlx · no_std)</kbd> <kbd>PostgreSQL</kbd> <kbd>Supabase (RLS)</kbd> <kbd>Drizzle ORM</kbd> <kbd>SQLite WAL</kbd> <kbd>Better Auth</kbd> <kbd>Durable Queues</kbd> <kbd>Vitest</kbd> <kbd>PHPUnit</kbd> <kbd>GitHub Actions CI</kbd> <kbd>Docker</kbd>
