# ThinkTank

**Danillo Felixdaal's concept lab (stuff that needs to get out of our heads) — a monorepo of inventions: sparred, prototyped, verdicted.**


Every concept here follows the same lifecycle:

1. **Spar** — the idea is attacked before it is built (peer-debated, prior art mapped, weakest leg named).
2. **Prototype** — the smallest complete instance that can prove or kill the thesis, built from scratch.
3. **Verdict** — an honest call: what held, what didn't, what it's worth, what to stop doing.

Nothing in this repo is a product. Status is explicit; verdicts include the negative parts.

## The house thesis: receipts over vibes

AI is becoming cheap, fluent, and unaccountable. Our concepts cluster around making it
*provable*: verified delivery of work, verified price of cognition.
Language at the edges, verification at the core.

---

## How it fits together

Most of this repo is not a set of separate bets. It is **one settlement stack for machine work**,
assembled from the outside in — each layer answering the question the layer beneath it cannot.

```mermaid
flowchart TB
    subgraph SPINE["the settlement stack"]
        direction TB
        COG["<b>cog</b> — what is it worth?<br/>depth-verified unit of account, frozen workload<br/>at frozen capability"]
        DP["<b>deliveryproof</b> — did it happen?<br/>objective verifier over the delivery<br/>→ <b>signed release / refund receipt</b>"]
        VO["<b>vouch</b> — who eats the loss, and what does that cost?<br/>a stranger's capital stands behind the promise;<br/>the price they charge <i>is</i> the live probability of delivery"]

        COG -->|"a priced contract"| DP
        DP -->|"the refund receipt<br/><b>is</b> the trigger"| VO
    end

    IRO["<b>iro</b> — Eyes · Search · Run<br/>closed-loop intelligence under partial observability<br/><i>architecture research — outside the spine</i>"]
    ST["<b>stratum</b> — context runtime for coding agents<br/>fewer tokens per model call, output archived on disk<br/><i>agent tooling — outside the spine</i>"]

    IRO -.->|"shares fail-closed DNA;<br/>not a settlement layer"| SPINE
    ST -.->|"trims what an agent sends;<br/>not a settlement layer"| SPINE

    classDef out fill:#2a2a2a,stroke:#777,color:#ccc,stroke-dasharray:4 3
    class IRO,ST out
```

### Read it as a single transaction

A buyer pays **4 USDC** for a market signal and trades **5,000 USDC** on the answer.

- **cog** priced the job against a frozen workload at frozen capability, so "4 USDC" means something
  stable as models get cheaper.
- The agent returns schema-valid but wrong data. **deliveryproof** catches it and refunds the fee.
  It worked perfectly. **The buyer is still out 4,996 USDC.**
- No escrow can close that, because escrow only ever holds the fee. Closing it needs *someone else's*
  capital, committed before the work and priced. That is **vouch** — and DeliveryProof's signed refund
  receipt is literally the trigger it settles on. Bill of lading, then marine insurance; shipping
  needed both.

The composition is real, not aspirational: vouch consumes DeliveryProof through an injected adapter
(`createDeliveryProofAdapter(dp)`) rather than an import, so it carries zero dependencies and does
not break when DeliveryProof changes.

### The one invariant they all share

Every layer **fails closed**. Absence of proof is never treated as proof.

| Layer | What it refuses to do |
|---|---|
| **cog** | price capability that hasn't passed the exam gate |
| **deliveryproof** | capture funds on a failing verdict |
| **vouch** | settle by claims process or vote — only a deterministic verifier over a receipt |

This is the actual through-line, and it's sharper than "receipts over vibes": *a system that cannot
verify must refuse, not warn.* Warnings get clicked through — that's the entire history of internet
security.

### Why iro and stratum sit outside

Everything in the spine *adjudicates* work. Two concepts sit deliberately **off the settlement path**:

| Concept | Why outside the spine |
|---------|------------------------|
| **iro** | *Redesigns* intelligence as Eyes · Search · Run (closed loop under partial observability). Architecture research; shares fail-closed DNA, is not a settlement layer. |
| **stratum** | *Trims* what a coding agent sends to the model on every call and keeps what it leaves out on disk. Agent tooling with its own pre-registered benchmark; it makes work cheaper, it does not settle it. |

Wiring either of them into the spine would couple a working stack to an unfinished or domain-foreign kernel. They join when (and if) composition is real, not aspirational.

---

## Concepts

| Concept | One-liner | Status | Verdict |
|---|---|---|---|
| [`concepts/cog`](concepts/cog/) | The COG — deflation-native unit of account for AI contracts: 1 cog = depth-verified price of a frozen workload at frozen capability; daily ssh-signed fix, exam-gated qualification, MCP server, hybrid contract riders | **Concept — operating prototype** (fix published daily since 2026-06-09) | Unit sound, 2× novelty-verified (nearest prior art: arXiv "Standard Inference Token"); hybrid fixed-USD+cog is the adoption shape; open: real exam runs, receipted buys, public hosting |
| [`concepts/deliveryproof`](concepts/deliveryproof/) | Receipts for delivered work: objective delivery checks produce signed release/refund evidence for rail-neutral settlement | **Concept — working prototype** (v0.10, 310 core + 57 adapter tests green) | The *did-it-happen* half of the house thesis; complements COG's *what-is-it-worth* half. Core invariant (no capture on a failing verdict) survived two adversarial agent passes; those passes found 7 exploitable defects at the *boundaries* — unauthenticated receipts, signed-but-unchecked assurance claims, and a mutable contract handed to seller code — all closed in v0.10 with PoC-derived regressions. Verdict: [`concept/VERDICT.md`](concepts/deliveryproof/concept/VERDICT.md) |
| [`concepts/vouch`](concepts/vouch/) | Permissionless surety for machine work: anyone can underwrite anyone else's promise, settlement is a deterministic verifier over a receipt — never a claims process, never a vote. Closes the consequential-loss gap escrow structurally cannot | **Concept — working prototype** (adversarial proofs in `test/`; runnable `examples/demo-deliveryproof.mjs`) | The gatekeeper still standing in 2026 is *the right to make a credible promise* — a new agent must either rent reputation from a platform that gates it or post capital it doesn't have. vouch lets a stranger's balance sheet substitute, and the premium *is* the market's live probability of delivery — the most valuable output of the system. Runs on no layer, deliberately |
| [`concepts/iro`](concepts/iro/) | **IRO** (Eyes · Search · Run): closed-loop intelligence under partial observability — precision-weighted prediction error, info-gain sensing policy, transactional verify-before-commit. Not a bigger transformer; not RAG-as-search | **Concept — locked + POMDP prototype** (`new-llm-loop/experiments/iro_pomdp/`) | Concept-locked; full agent beats random_sense; Search + no_verify ablations causal on hardened toy; Eyes ablation still undifferentiable. Outside the spine. See [`README.md`](concepts/iro/README.md) |
| [`concepts/stratum`](concepts/stratum/) | Local context runtime for the [OMP](https://omp.sh) coding agent: a single TypeScript extension that trims what the agent sends to the model on every call, archives what it leaves out on disk, and can stop tasks that run far past the point where tasks normally get solved | **Concept — v1.1.0, stable** (tested with OMP 18.2.9) | In a pre-registered benchmark of 5 long multi-issue sessions on sealed tasks: 30.4% fewer tokens, 24.2% lower cost, 27 of 30 issues solved against 25 of 30 for plain OMP (one model, GLM-5.3-flash; turn budget on). It fails open: if any part errors, OMP's original data passes through unchanged. Open: cleaner wrap-ups, the turn budget on by default. See [`screen-3 results`](concepts/stratum/docs/proposals/long-session-gate-screen3-results.md) |

## Layout

```
brainfarts/
  README.md              # this file — house thesis + concept index
  concepts/
    cog/                 # settlement spine
    deliveryproof/
    vouch/
    iro/                 # outside spine — Eyes · Search · Run
    stratum/             # outside spine — context runtime for coding agents
```

```
concepts/<name>/         self-contained prototype: README, whitepaper, code, docs/
```

ThinkTank is a git/docs monorepo. Package-manager workspaces, when a concept needs
them, live inside that concept directory; for example `concepts/deliveryproof` is
its own npm-workspaces package with `concept/` and `adapters/*`. **iro** is design +
Python POMDP prototype under `concepts/iro/new-llm-loop/`; **stratum** is a Bun/TypeScript
extension (`extension/`) plus a Python harness (`pip install -e .` from `concepts/stratum/`).

A concept graduates out when something earns its own repo; the write-up stays as the trail.
