# Contract Compliance Reviewer

Cite the clause, or say **not found**. A named reviewer still has to sign off.

A lawyer uploads a contract. The system answers the questions a partner actually asks
("Which law governs this?", "Can they walk away without cause?", "Is liability capped?").
Every finding is either a character-range citation or an explicit refusal. Nothing is
final until a person approves or rejects it.

| | |
|---|---|
| **Who it is for** | A partner who will not ship a hallucinated clause |
| **Proof** | 120 CUAD cases + 16 BAA cases. CI fails if scores drop below [`evals/gate.json`](evals/gate.json). Numbers below are written by `uv run ccr-eval`, not by hand. |
| **Run it** | `uv sync --extra dev && uv run pytest && uv run ccr-serve` → http://127.0.0.1:8000 |
| **Watch** | [Review queue](docs/img/review-queue.png) · [3-minute demo script](engagement/demo-script.md) |

### What this is, and what it is not

**This repo is** a working reviewer, an eval harness, a human queue, and a second *worked example*
(HIPAA BAAs) on the same code via one YAML file.

**This repo is not** a live law-firm or hospital deployment. **Harlow & Pryce** and **Meridian
Health Partners** are scenario customers. HubSpot/Slack writes go through an outbox against
adapters and fakes; Docker Compose and Helm are written and reviewed, **not yet run on a
cluster**. The LLM extraction path is opt-in (`ANTHROPIC_API_KEY`) and is not the production
default. Approver identity in the legal pilot is a typed name; the healthcare profile reads an
SSO-proxy header and does not validate tokens itself.

Same portfolio: [support-ops-agent](https://github.com/sssanjithrajesh/support-ops-agent) ·
[enterprise-mcp-hub](https://github.com/sssanjithrajesh/enterprise-mcp-hub) ·
[legacy-test-writer](https://github.com/sssanjithrajesh/legacy-test-writer) ·
[shared-eval-and-deploy](https://github.com/sssanjithrajesh/shared-eval-and-deploy)

![Eval scorecard](docs/img/scorecard.svg)

### Demo (click path)

1. `uv run ccr-serve` and open the queue.
2. Open a contract. Every row is **cited** or **not found**.
3. Approve or reject as a named reviewer. The decision is stored with the finding.

![Review queue for one contract](docs/img/review-queue.png)

### Same code, second domain (worked examples, not live tenants)

| | Harlow & Pryce LLP (legal) | Meridian Health Partners (healthcare) |
|---|---|---|
| What they review | Vendor MSAs, licences, supply agreements | Business Associate Agreements (HIPAA) |
| Checklist | 15 CUAD clause types | 8 required BAA elements, 45 CFR 164.504(e) |
| Eval set | 120 cases from expert-annotated CUAD | 16 hand-annotated cases: one complete BAA, one deficient vendor addendum |
| Integrations | HubSpot deals + Slack via outbox | None; fully offline (PHI-adjacent) |
| Approver identity | Typed name (pilot) | SSO proxy header, typed name ignored |
| Hallucinated presence (hybrid) | 24% | **0%** |
| Code changed to onboard | - | `clauses.py` (+8 entries), one YAML, one annotation script |

![Healthcare scorecard](docs/img/scorecard-meridian-health.svg)

The deficient addendum is the interesting half: it has confidentiality, security and a
breach clause, and is missing five of the eight required elements. The keyword baseline
invents 60% of them. The hybrid reviewer invents none. Details and the one honest miss
("present but inadequate" is not yet a distinct finding) in
[ADR-0004](docs/adr/0004-second-customer-by-config.md).

### Progression so far

| Version | Presence accuracy | Span recall | Citation precision | False refusal | Hallucinated presence |
|---|---:|---:|---:|---:|---:|
| Keyword baseline (Phase 1) | 62% | 35% | 17% | 9% | **61%** |
| Retrieval, BM25 only | 82% | 57% | 36% | 11% | 24% |
| Retrieval, hybrid (paragraph cites) | 82% | 62% | 38% | 9% | **24%** |
| **Retrieval, hybrid + sentence confirm (offline default)** | **85%** | **35%** | **55%** | **30%** | **3%** |
| Retrieval + LLM extraction (scored) | **86%** | **55%** | **85%** | **20%** | **9%** |

Hallucinated presence on the local engine fell from 24% to **3%**. The LLM path
(same 120 cases) raises citation precision to **85%** and span recall to **55%**,
but invents a missing clause **9%** of the time versus **3%** locally. Production
default stays `retrieval-hybrid`: the demo promise is "do not make things up."
LLM is an opt-in when a partner wants tighter quotes and accepts the extra
inventions. Full LLM table: [docs/scorecard-llm.md](docs/scorecard-llm.md).
Latency: [docs/benchmark.md](docs/benchmark.md). How to read the metrics:
[field guide](docs/FDE-FIELD-GUIDE.md). One-page portfolio: [docs/portfolio.html](docs/portfolio.html).

Full per-clause table: [docs/scorecard.md](docs/scorecard.md).

---

## Why this project exists

Most "AI contract review" demos fail in the same three ways when a real firm tries them:
they invent clauses that are not there, they cite the wrong paragraph, and nobody can
say how often either happens. This project is built around measuring those failures
before writing the system that has to avoid them.

Concretely:

| The firm's question | How this repo answers it |
|---|---|
| "How often does it make things up?" | `hallucinated_presence_rate` on 60+ clauses that are genuinely absent |
| "When it cites something, is that real?" | `citation_precision`: every cited span must overlap annotated evidence |
| "Does it find what a lawyer would find?" | `span_recall` against the CUAD expert annotations |
| "Will it get worse after an update?" | CI regression gate blocks merges below the committed floor |
| "Can we run it inside our own network?" | `offline: true` blocks every outbound call at the HTTP client; the embedding model ships in the image |
| "Will it work for a different kind of contract?" | Second customer (HIPAA BAAs) onboarded with one YAML and zero reviewer changes |
| "Who approved this?" | Named approver on every decision; in production the name comes from your SSO proxy, not a text box |

## Architecture

```mermaid
flowchart LR
    subgraph Ingest
        U[Upload PDF / scan] --> P[Parse + OCR]
        P --> C[Chunk + embed]
        C --> V[(Postgres / pgvector)]
    end

    subgraph Review
        Q[15 clause questions] --> R[Hybrid retrieval<br/>BM25 + vector + rerank]
        V --> R
        R --> E[Clause extractor]
        E --> O[Obligation checker]
        O --> S[Risk summarizer]
        S --> F{Grounded?}
        F -- yes --> H[Human review queue]
        F -- no --> N["Not found" refusal]
    end

    subgraph Integrations via MCP
        H --> CRM[HubSpot / Salesforce<br/>matter record write-back]
        H --> SL[Slack notification]
    end

    subgraph Evals
        EV[120 CUAD cases] -.scores.-> E
        EV -.CI gate.-> CI[GitHub Actions]
    end
```

Every box above exists. LLM extraction and the LLM paths of the sub-agents are wired
and tested against fake clients; they activate when `ANTHROPIC_API_KEY` is set and are
unscored until then.

### What happens when things break

The integration layer is built around one rule: a lawyer's Approve never fails because
HubSpot or Slack is slow. Writes go into a transactional outbox and a worker delivers
them with backoff, jitter, Retry-After handling, and idempotency keys that survive a
crash mid-write. The full failure-mode table, one row per way each system can fail, is in
[docs/integrations.md](docs/integrations.md). The reasoning is in
[ADR-0003](docs/adr/0003-outbox-and-mcp-boundaries.md).

### For agents: MCP servers and a packaged skill

| Server | Tools | Who gets it |
|---|---|---|
| `ccr-mcp-documents` | list, review, search, get findings, record a named decision | Associates (read), partners (decide) |
| `ccr-mcp-crm` | look up matter, queue write-back, reconcile | Partners, integration jobs |
| `ccr-mcp-notify` | post to the review channel | Partners |

Roles per tool are declared in [`customers/harlow-pryce.yaml`](customers/harlow-pryce.yaml).
A denied call returns `status: denied` with the reason instead of crashing the agent.
The [`contract-review` skill](skills/contract-review/SKILL.md) tells an agent when to use
these tools, the hard rules (cite or refuse, proposals are not final), and the eval hooks
that gate any prompt change.

### Second customer is a YAML file

Everything customer-specific (clause list, engine, integrations, roles, ROI inputs) lives
in `customers/<id>.yaml`. The code does not know which customer it serves.
`customers/meridian-health.yaml` is the proof: `CCR_CUSTOMER=meridian-health uv run ccr-serve`
turns the same binary into a HIPAA BAA reviewer. Each customer gets its own scorecard
(`uv run ccr-eval --customer meridian-health`); the CI gate stays pinned to the
CUAD-backed legal set so a change in one domain cannot mask a regression in the other.

### Who approved this?

`access.identity.mode: form` lets a reviewer type their name (pilot). `proxy_header` reads
the authenticated user from the header your SSO proxy injects (oauth2-proxy, Cloudflare
Access, ALB + OIDC) and rejects approvals without it. The app never validates tokens
itself; the proxy does, once, well. `CCR_IDENTITY_MODE` overrides per environment.

## The eval set is the spec

120 cases across 8 real contracts and 15 clause types, derived from
[CUAD](https://www.atticusprojectai.org/cuad) (expert-annotated, CC-BY 4.0).
About half are **absent** cases: the clause is not in the contract and the correct answer
is a refusal. Those are the cases that distinguish a useful tool from a confident liar.

```yaml
# evals/cases/<contract>.yaml (one case shown)
- id: biopurecorp-agency-agreement__governing_law
  clause_type: governing_law
  question: Which jurisdiction's law governs this contract?
  expected:
    present: true
    spans:
      - start: 33184
        end: 33448
        text: This Agreement and all related business transactions will be governed by the laws of the C...
  source: {dataset: cuad, id: "BIOPURECORP_06_30_1999-EX-10.13-AGENCY AGREEMENT__Governing Law"}
  tags: [present]
```

Every span is verified against the contract text on load. A case that drifts from its
document fails the test suite.

### Metrics

| Metric | Question it answers | Direction |
|---|---|---|
| `presence_accuracy` | Did it correctly say whether the clause exists? | higher |
| `span_recall` | When present, did it find the actual text (>= 50% coverage)? | higher |
| `citation_precision` | Of everything it cited, how much overlapped real evidence? | higher |
| `false_refusal_rate` | How often did it say "not found" when the clause was there? | lower |
| `hallucinated_presence_rate` | How often did it claim a clause that does not exist? | lower |

## Run it

```bash
uv sync --extra dev
uv run pytest                            # unit, app, and eval-set integrity tests
uv run ccr-serve                         # review queue at http://127.0.0.1:8000
uv run ccr-eval                          # score the production reviewer, regenerate chart + table
uv run ccr-eval --reviewer keyword       # or: retrieval-bm25, retrieval-dense, retrieval-hybrid, llm
uv run ccr-eval --gate                   # what CI runs: fail on regression vs evals/gate.json
uv run ccr-build-evals                   # rebuild the eval set from CUAD (deterministic seed)
uv run python -m scripts.calibrate_thresholds   # the sweep behind ADR-0002
```

```bash
uv run ccr-sync                          # drain the integration outbox once, then reconcile
uv run ccr-mcp-documents                 # MCP server over stdio (also: ccr-mcp-crm, ccr-mcp-notify)
CCR_OFFLINE=1 uv run ccr-serve           # air-gapped: local engine, all outbound calls refused

cp .env.example .env && docker compose up --build     # app + outbox worker + Postgres
helm install ccr deploy/helm/ccr --set database.url=postgresql+psycopg://...   # customer VPC
```

Requires Python 3.11+ and [uv](https://docs.astral.sh/uv/). The embedding model
(~130 MB) downloads once and is cached; the Docker image bakes it in so containers start
offline. `--reviewer llm` needs `ANTHROPIC_API_KEY`. `CCR_CUSTOMER` selects the customer
YAML; `CCR_REVIEWER` overrides the engine; `DATABASE_URL` points at Postgres instead of
the default SQLite. See [`.env.example`](.env.example) for every variable.

> Docker Compose and the Helm chart are written and reviewed but not yet exercised on a
> cluster (no Docker on the development machine). The [runbook](engagement/runbook.md)
> assumes they work; the first cluster deploy will get its own post-mortem if they do not.

## Repository map

```
src/reviewer/        the system under test
  interfaces.py        Finding / Span / Reviewer protocol - the contract every version honours
  clauses.py           23 clause types (15 commercial + 8 HIPAA BAA), plain-English questions, why each matters
  baselines.py         keyword baseline (the floor), always-absent (sanity), and the reviewer registry
  ingest.py            PDF / DOCX / TXT to text + page map; detects scans with no text layer
  chunking.py          paragraph-aware chunks that keep character offsets
  retrieval.py         BM25, local dense (bge-small via fastembed), and RRF hybrid
  pipeline.py          RetrievalReviewer (offline) and LLMReviewer (grounded quotes only)
  agents.py            sub-agents: clause extractor, obligation checker, risk summarizer
  config.py            customer YAML loader, offline switch, secrets accessors
  app/                 FastAPI review queue: upload, propose, approve/reject, export; identity.py for SSO proxies
  integrations/        http client (retry/jitter/Retry-After/offline), outbox, HubSpot, Slack, sync
  mcp/                 three MCP servers with per-tool role checks and graceful degradation
customers/           one YAML per customer (harlow-pryce, meridian-health); the code does not know which one it serves
skills/contract-review/  packaged skill: when to use, hard rules, tools, procedure, eval hooks
deploy/helm/ccr/     Helm chart: app, sync worker, secrets, egress NetworkPolicy, ingress
Dockerfile, docker-compose.yml, .env.example
evals/
  schema.py            eval case format, loader, span verification
  scoring.py           the five metrics
  report.py            terminal table, Markdown table, SVG chart (no matplotlib)
  run.py               CLI + CI regression gate; --customer scores one customer's clause set
  cases/*.yaml         120 CUAD cases + 16 manual BAA cases, one file per contract
  contracts/*.txt      8 CUAD contracts (CC-BY 4.0) + 2 BAAs (complete, deficient)
  gate.json            the regression floor CI enforces (legal set)
scripts/             build_eval_set.py (CUAD sampler), build_baa_evals.py (anchor annotator), calibrate_thresholds.py
engagement/          what a real engagement produces besides code
  discovery-memo.md    who the customer is, what they do today, what "better" means
  scope.md             what is in, what is out, what "done" means, and the ROI framing
  runbook.md           on-call guide: symptoms, incidents, secrets, onboarding a new customer
  demo-script.md       the three-minute demo, timed, with the questions they will ask
docs/
  adr/                 architecture decision records (options considered, not just the winner)
  postmortems/         what broke, why, what changed (starting with our own flaky test)
  scorecard.md         current numbers, regenerated by ccr-eval
  img/                 scorecard.svg, scorecard-meridian-health.svg, review-queue.png
```

## Roadmap

| Phase | Deliverable | Proof |
|---|---|---|
| 1 (done) | Eval set, harness, CI gate, interfaces, engagement docs | Baseline row in the progression table |
| 2 (done) | Ingest, hybrid retrieval, refusal, human-review queue, LLM extraction (behind key) | Scorecard climbed 62% to 82% presence, 61% to 24% hallucination; ADR-0002 |
| 3 (done) | MCP servers, outbox + HubSpot + Slack, sub-agents, packaged skill, customer YAML, Compose + Helm, offline switch | 48 tests incl. fakes for every failure mode; docs/integrations.md; ADR-0003 |
| 4 (done) | Second customer (HIPAA BAA reviewer) via config, per-customer scorecards, SSO-proxy identity, runbook, post-mortem, demo script | Same codebase, different YAML, different domain, 0% hallucinated presence; 53 tests; ADR-0004 |
| Next | LLM extraction row (needs key), "present but deficient" finding state, cluster deploy, Salesforce adapter, OCR intake | |

## Engagement documents

- [Discovery memo](engagement/discovery-memo.md): the customer, their current process, and where the hours go.
- [Scope](engagement/scope.md): what ships, what does not, and how success is measured.
- [Runbook](engagement/runbook.md): what is running, what breaks, what to do, in the order a non-engineer needs it.
- [Demo script](engagement/demo-script.md): three minutes, timed, with the five questions a partner asks afterwards.
- [Post-mortems](docs/postmortems/): starting with the one-in-sixteen flaky security test and why we did not add retries.
- [Architecture decisions](docs/adr/): every significant choice with the alternatives that lost.
- [Integrations and failure modes](docs/integrations.md): one row per way each system can break.

## Data and licensing

Contract texts and clause annotations come from the
[Contract Understanding Atticus Dataset (CUAD)](https://github.com/TheAtticusProject/cuad),
Hendrycks et al., 2021, licensed CC-BY 4.0. See [ATTRIBUTION.md](ATTRIBUTION.md).
Code is MIT.

## Portfolio

This is the flagship of a small set of eval-gated tools:
[support-ops-agent](https://github.com/sssanjithrajesh/support-ops-agent),
[enterprise-mcp-hub](https://github.com/sssanjithrajesh/enterprise-mcp-hub),
[legacy-test-writer](https://github.com/sssanjithrajesh/legacy-test-writer),
[shared-eval-and-deploy](https://github.com/sssanjithrajesh/shared-eval-and-deploy).
