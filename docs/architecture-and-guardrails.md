# Architecture and Guardrails

## Design objective

The architecture is designed around one central product requirement:

> Increase the speed and consistency of job-search decisions without reducing
> factual integrity or human control.

The system combines deterministic software, probabilistic language-model
reasoning, and human judgement. Each is assigned work suited to its strengths.

The model interprets language. Deterministic components enforce boundaries.
The human remains accountable for consequential decisions.

## Responsibility model

| Product responsibility | Decision owner | Why |
|---|---|---|
| Discover public vacancies | Deterministic retrieval | Reproducible, bounded, and auditable |
| Validate source and input quality | Deterministic | Poor inputs should not consume model attention |
| Normalise vacancy data | Deterministic | Creates a consistent downstream contract |
| Reject obvious mismatches | Deterministic | Explicit rules are cheaper and more predictable |
| Deduplicate vacancies | Deterministic | Prevents repeated evaluation and duplicate recommendations |
| Interpret vacancy requirements | LLM-assisted | Requires semantic language understanding |
| Decompose compound requirements | LLM-assisted with validation | Benefits from interpretation but needs structural controls |
| Map candidate evidence | LLM-assisted with deterministic checks | Semantic correspondence is probabilistic; evidence identity is not |
| Preserve gaps and uncertainty | Shared | The model identifies them; deterministic rules prevent unsafe closure |
| Rank opportunities | Deterministic | The final shortlist should be reproducible and bounded |
| Prepare factual application content | Deterministic | Factual precision is more important than stylistic creativity |
| Decide whether to apply | Human | Consequential personal decision |
| Edit and submit an application | Human | External action requires explicit approval |

## End-to-end architecture

```mermaid
flowchart TB
    subgraph Discovery["Discovery"]
        A["Primary channel<br/>Known public vacancy sources"]
        B["Secondary channel<br/>Bounded public search"]
        B -. "isolated failure" .-> A
        A --> M["Merge"]
        B --> M
    end

    subgraph DeterministicCore["Deterministic quality funnel"]
        M --> N["Normalisation"]
        N --> P["Prefilter"]
        P --> D["Deduplication"]
        D --> I["Input and source validation"]
    end

    subgraph Evaluation["Staged LLM-assisted evaluation"]
        I --> S1["1. Vacancy inventory"]
        S1 --> C1["Schema and quote checks"]
        C1 --> S2["2. Requirement normalisation"]
        S2 --> C2["Traceability and completeness checks"]
        C2 --> S3["3. Evidence mapping and judgement"]
        S3 --> C3["Evidence, factuality,<br/>gap, and verdict checks"]
    end

    C3 -->|"valid"| R["Deterministic ranking"]
    C3 -->|"invalid"| Q["Fail closed<br/>No downstream use"]

    R --> T["Threshold + maximum 3"]
    T --> G["Evidence-bound application preparation"]
    G --> E["Weekday digest"]
    E --> H["Human APPLY / MAYBE / SKIP"]
    H --> U["Human review and editing"]
    U --> X["Human submission"]

    classDef deterministic fill:#dbeafe,stroke:#2563eb,color:#111827;
    classDef llm fill:#fef3c7,stroke:#d97706,color:#111827;
    classDef human fill:#dcfce7,stroke:#16a34a,color:#111827;
    classDef failure fill:#fee2e2,stroke:#dc2626,color:#111827;

    class A,B,M,N,P,D,I,C1,C2,C3,R,T,G,E deterministic;
    class S1,S2,S3 llm;
    class H,U,X human;
    class Q failure;
```

## Discovery

At the time of writing, the system used two complementary discovery channels.
A later iteration replaced broad web search with structured job-alert intake.
The product has been paused since 13 November 2026.

### Primary channel

The primary channel polls known public vacancy sources. It provides
predictable coverage of known employers and structured vacancy platforms.
Each source is isolated: a failure in one source does not stop retrieval from
the others.

### Secondary channel

The secondary channel uses bounded public search to discover opportunities
outside the known-source registry.

Search is deliberately separated from evaluation:

- search rank is not a fit signal;
- snippets are not treated as vacancy evidence;
- popularity is not a recommendation signal;
- accepted results must resolve to a usable public job-detail source;
- request and URL volumes are bounded;
- unsupported or low-quality pages are rejected or recorded for audit.

If the secondary channel fails or is unavailable, the primary channel
continues. This is graceful degradation: reduced discovery breadth without
loss of the core product.

## Deterministic quality funnel

### Normalisation

Vacancies from different sources are converted into one canonical structure.
Later stages reason about consistent fields rather than source-specific
formats.

### Prefilter

The prefilter removes cases that can be rejected through explicit evidence:

- clearly unsuitable role families;
- explicit junior roles;
- incompatible geography;
- unsupported employment modes;
- unusable or incomplete vacancy content;
- listing pages instead of job-detail pages;
- explicit hard-constraint conflicts.

Uncertainty is not automatically rejected. Ambiguous but plausible
opportunities can continue to deeper evaluation. This protects recall while
preventing obviously unsuitable inputs from consuming model calls.

### Deduplication

Strong vacancy identity, normalised URLs, and content fingerprints are used to
merge duplicates. Similar roles can be flagged as possible duplicates without
being merged automatically.

## Staged LLM evaluation

### Stage 1: vacancy inventory

The first stage identifies what the vacancy explicitly contains:

- responsibilities;
- stated criteria;
- role characteristics;
- practical conditions;
- source-grounded statements.

The objective is coverage, not candidate judgement.

### Stage 2: requirement normalisation

The second stage converts the inventory into structured requirements. Compound
requirements can be decomposed into components, and importance remains
separate from evidence support.

### Stage 3: evidence-grounded evaluation

Only after requirements are established does the system evaluate:

- supported and unsupported components;
- evidence type and strength;
- material gaps;
- opportunity attractiveness;
- candidate fit;
- confidence;
- APPLY, REVIEW, or SKIP;
- credible positioning.

This order reduces the risk of starting with a preferred verdict and
rationalizing backward.

## Evidence grounding

Candidate-specific claims must trace to an approved private evidence source.
The public portfolio does not contain that evidence base. At runtime, stable
references verify that a cited source exists and is authorised.

Evidence is classified as:

- **DIRECT** — substantially matches the requirement;
- **TRANSFERABLE** — relevant adjacent experience;
- **INFERRED** — a labelled interpretation, not a candidate fact;
- **UNKNOWN** — insufficient approved evidence.

Requirement coverage is represented separately as **FULL**, **PARTIAL**, or
**NONE**. A partial match must identify both the supported and unsupported
parts. Unknown evidence cannot become positive support.

## Factuality controls

The product does not rely on the model to self-police factuality.
Deterministic controls enforce that:

- referenced evidence exists;
- malformed or invented references fail;
- unsupported facts cannot enter final output;
- direct and transferable evidence remain distinct;
- unknown evidence remains unknown;
- material gaps cannot silently disappear;
- generated factual text stays inside authorised source claims;
- invalid evaluations cannot reach ranking or document generation.

These checks verify traceability and structural consistency. They are not
presented as general-purpose natural-language fact checking.

## Why application generation is deterministic

An earlier model-assisted rewriting approach broadened a factual claim beyond
its supporting evidence. The product decision was to reduce model freedom
rather than add more prompt instructions.

The production generation path now uses deterministic slot planning,
authorised source text, explicit role and evidence ownership, gap-preservation
checks, deterministic document assembly, and mandatory human review.

The motivation and CV can remain vacancy-specific without allowing the model
to invent or expand career facts.

## Failure behaviour

### Fail closed

The system stops downstream use when it encounters structural corruption,
invalid schemas, unknown evidence references, unsupported factual claims,
broken traceability, or invalid final evaluations.

A raw model verdict from an invalid payload is never treated as a
recommendation.

### Conservative recovery

Some evaluation-quality inconsistencies can be recovered safely. Recovery may
remove unsupported evidence, lower evidence strength or confidence, convert a
claim to unknown, preserve an unresolved requirement, or force human review.

Recovery may not add capability, create evidence, upgrade transferable
evidence to direct, convert unknown into supported, or remove a material gap
to improve the verdict.

### Graceful degradation

| Failure | Product behaviour |
|---|---|
| One primary source fails | Continue with other sources |
| Secondary discovery fails | Continue with primary discovery |
| Secondary search is unavailable | Skip secondary discovery |
| Vacancy content is incomplete | Quarantine before evaluation |
| Model output is structurally invalid | Fail closed |
| Model support is unsafe but recoverable | Remove support and require review |
| Cached evaluation is stale after relevant preference changes | Recompute |
| Transient delivery failure | Retry within bounded limits |
| Permanent delivery failure | Preserve artefacts and record failure |
| Digest is already delivered | Block duplicate delivery |
| A previous daily run is active | Skip the overlapping run |

## Ranking boundary

Ranking is deterministic and occurs only after a valid evaluation. It combines
structured signals such as verdict, opportunity attractiveness, candidate fit,
confidence, role relevance, geography compatibility, and evidence quality.

A minimum threshold is applied before selection. The system then returns no
more than three opportunities and never pads the shortlist.

## Human approval boundary

The product may discover, analyse, recommend, explain, prepare drafts, and
deliver a digest.

The product may not submit an application, contact an employer or recruiter,
send application documents externally, represent the candidate, or turn
feedback into production policy without evaluation.

The human selects APPLY / MAYBE / SKIP, reviews and edits any documents, and
performs the submission.

At least one real application based on product output has been submitted by
the human user. This is a production observation, not evidence of causal
outcome success.

## Privacy boundary

The production product contains private inputs and runtime artefacts that are
intentionally absent from this public case. The portfolio does not include:

- the personal evidence base or candidate profile;
- private preferences;
- generated application documents;
- private employer judgements;
- model prompts;
- email configuration;
- logs, caches, or runtime identifiers;
- local machine configuration;
- secrets or credentials;
- private source code or development history.

Examples in this case remain generic or synthetic.

## Known limitations

The current architecture does not prove complete discovery recall, stable
recommendation precision, correctness across every role type, consistent
time savings, interview or hiring impact, transferability to multiple users,
or autonomous learning from feedback.

These are measurement and product-expansion questions, not implemented
capabilities.
