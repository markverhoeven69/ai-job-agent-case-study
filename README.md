# AI Job Agent

## An AI Product Management case study

> I built and deployed a human-in-the-loop AI product for my own job search,
> applying the same product discipline I would use for a production AI product.

This is not a job-search bot. It is an AI-native decision-support product
designed around **trust, evidence quality, explicit uncertainty, and human
control**.

## Executive summary

Finding strong senior Product and AI opportunities is not primarily a search
problem. It is a decision-quality problem.

The product discovers public vacancies, filters obvious mismatches, evaluates
promising opportunities against an approved evidence base, ranks the strongest
options, and prepares tailored application drafts. It delivers no more than
three weekday recommendations for human review.

The product automates research and preparation. It does not make the final
decision and cannot submit an application.

## The problem

Traditional job alerts optimize for activity: more vacancies, more keyword
matches, and more notifications. For a senior candidate, that often creates
more work rather than better decisions.

The difficult questions are:

- Is this opportunity genuinely worth pursuing?
- What does the role actually require?
- Is the candidate a credible fit?
- Which claims are supported by evidence?
- Which gaps or uncertainties remain?
- How can relevant experience be positioned without overstating it?

The scarce resource is not access to vacancies. It is **human attention**.

## Product thesis

The product optimizes for:

> **Opportunity quality × candidate fit × evidence strength**

These dimensions are evaluated separately before a recommendation is made. An
attractive opportunity can still be a weak fit. A strong fit can still be an
unattractive opportunity. Missing evidence is treated as unknown, not as
assumed capability.

## Why a maximum of three?

The weekday digest can contain zero, one, two, or three opportunities. Three is
a maximum, not a quota.

This constraint protects review time, prevents weak recommendations from being
added to fill space, forces prioritization, and keeps the feedback loop
manageable. **Silence is a valid output when nothing meets the quality bar.**

## Product principles

1. Human attention is the scarce resource.
2. Evidence comes before judgment.
3. Opportunity quality and candidate fit are different questions.
4. Facts, inferences, gaps, and unknowns remain distinct.
5. Deterministic guardrails surround probabilistic model behavior.
6. Invalid evaluations fail closed.
7. Human approval is an architectural boundary, not a disclaimer.
8. Production feedback should diagnose the failing layer before changing the
   model.

## How it works

```mermaid
flowchart LR
    A["Primary discovery<br/>Known public vacancy sources"]
    B["Secondary discovery<br/>Bounded public search"]

    B -. "failure does not stop primary discovery" .-> A
    A --> M["Merge"]
    B --> M

    M --> N["Normalize"]
    N --> P["Prefilter"]
    P --> D["Deduplicate"]

    D --> L1["Stage 1<br/>Vacancy inventory"]
    L1 --> V1["Validate"]
    V1 --> L2["Stage 2<br/>Requirement normalization"]
    L2 --> V2["Validate"]
    V2 --> L3["Stage 3<br/>Evidence-grounded evaluation"]
    L3 --> V3["Validate evidence,<br/>gaps, and verdict"]

    V3 -->|"valid"| R["Deterministic ranking"]
    V3 -->|"invalid"| F["Fail closed"]

    R --> C["Maximum 3<br/>No padding"]
    C --> G["Application preparation"]
    G --> E["Weekday digest"]
    E --> H["Human decision<br/>APPLY / MAYBE / SKIP"]
    H --> S["Human review, editing,<br/>and submission"]

    classDef deterministic fill:#dbeafe,stroke:#2563eb,color:#111827;
    classDef llm fill:#fef3c7,stroke:#d97706,color:#111827;
    classDef human fill:#dcfce7,stroke:#16a34a,color:#111827;
    classDef failure fill:#fee2e2,stroke:#dc2626,color:#111827;

    class A,B,M,N,P,D,V1,V2,V3,R,C,G,E deterministic;
    class L1,L2,L3 llm;
    class H,S human;
    class F failure;
```

- **Blue — deterministic:** discovery controls, normalization, filtering,
  validation, ranking, document assembly, and delivery.
- **Yellow — LLM-assisted:** vacancy interpretation, requirement decomposition,
  and evidence mapping.
- **Green — human-controlled:** final judgment, editing, and submission.

**Search discovers opportunities. It does not decide which opportunities are
good.**

## Where AI is used — and where it is not

AI handles semantic work that benefits from language understanding:

- interpreting what a vacancy actually requires;
- separating compound requirements into meaningful components;
- mapping requirements to approved evidence;
- identifying supported, partially supported, unsupported, and unknown areas;
- producing an explainable assessment.

AI does not own source eligibility, input-quality checks, evidence validity,
factuality rules, ranking limits, the maximum-three constraint, or application
submission.

The factual content of application drafts is assembled from authorized
evidence through deterministic generation. This followed an observed failure
where model rewriting made a claim broader than its supporting evidence.

## Evaluation approach

Quality is evaluated at four different levels:

| Level | What it measures |
|---|---|
| **Software reliability** | Schemas, orchestration, caching, failure handling, ranking, and delivery |
| **Deterministic validation** | Evidence traceability, factuality, gap preservation, input quality, and duplicate protection |
| **AI/product evaluation** | Requirement coverage, evidence mapping, verdict quality, and discovery recall |
| **Human production feedback** | Whether recommendations deserve attention and whether documents reduce preparation work |

Automated tests protect system behavior. They are not treated as evidence of
AI accuracy.

A controlled human review of one three-opportunity shortlist produced two
APPLY decisions and one MAYBE decision. This was an encouraging `n=3` signal,
not statistically proven performance.

## Guardrails

- Candidate facts must trace to approved evidence.
- Unknown evidence cannot become positive evidence.
- Transferable experience cannot silently become direct experience.
- Material gaps remain visible.
- Invalid model output cannot reach ranking or document generation.
- Recovery may remove support or lower confidence, but cannot add capability.
- Search snippets and search rank do not become decision evidence.
- Application drafts always require human review.
- The system has no autonomous application capability.

Read more in [Architecture and guardrails](docs/architecture-and-guardrails.md).

## From prototype to production

The product evolved through deliberately constrained milestones:

1. Define the product thesis, decision contract, and quality measures.
2. Validate one evidence-grounded vacancy evaluation.
3. Split evaluation into staged, testable steps.
4. Remove model creativity from the factual document path.
5. Add deterministic discovery, filtering, and deduplication.
6. Add ranking with a hard maximum of three.
7. Add weekday delivery and operational safeguards.
8. Use production feedback to harden input quality and failure handling.
9. Evaluate broader discovery in shadow mode before enabling it in production.
10. Add preference-aware cache invalidation after observing a stale decision.

The progression was not "add more AI." It was **increase useful automation
without weakening trust**.

## Status and evidence

**Paused since 13 November 2026.** The product ran unattended on weekdays from
early September 2026 (the first documented unattended run was on 4 September
2026) and delivered recommendations for human review. I paused it deliberately
after an operational failure (see *Operational learning* below). The pause is
not necessarily permanent: the product can be reactivated once that failure
mode is fixed.

| Level | What it covers |
|---|---|
| **Built** | Dual-channel public vacancy discovery; deterministic input-quality gates; staged, evidence-grounded evaluation; deterministic validation and ranking; zero-to-three weekday recommendations; tailored application preparation; duplicate-safe delivery; explicit human approval before any external action |
| **Built, not yet validated** | A later discovery iteration that replaced broad web search with structured job-alert intake |
| **Verified by automated tests** | Software behaviour: schemas, fail-closed validation, gap preservation, duplicate protection. These tests protect behaviour; they are not evidence of AI accuracy |
| **Observed in use** | One controlled shortlist: 2 APPLY, 1 MAYBE (n=3). Discovery benchmark recall improved from 0/5 to 2/5. In five weekday digests in September 2026, I labelled 13 recommendations: 6 APPLY, 5 MAYBE, 1 APPLY-or-MAYBE, 1 SKIP. At least one real application was based on system output |
| **Not validated** | Stable recommendation precision, market-wide recall, time saved, interview or hiring impact, use by anyone other than me |
| **Next** | Fix the failure mode before reactivating, then resume the measurement plan below |

The 13 labels are **self-evaluation by the product's only user**. They are not
independent validation and they are too few to establish precision. They show
that most recommendations were judged worth considering, nothing more.

### Operational learning

After an email-delivery failure, the scheduler's retry logic re-ran the full
evaluation pipeline instead of retrying only the delivery step. Within a few
days this multiplied paid model calls. I stopped the scheduler, revoked access
to external services and documented a reactivation checklist.

**Lesson:** a retry policy is a product and cost decision, not only an
engineering detail. A failed delivery should retry the delivery, not redo the
decision work, and spending limits must hold in failure modes too.

## Key product learnings

- Better prompts do not replace good product architecture.
- Diagnose the failing layer before retuning the model.
- Deterministic generation can outperform model creativity when factual
  precision matters.
- Cache invalidation can be a product-consistency issue, not only an
  engineering issue.
- Production conditions reveal requirements that offline evaluation misses.
- Small samples should trigger investigation, not premature optimization.
- Failure paths need the same cost and safety limits as the happy path.
- Human-in-the-loop is a product architecture choice, not a disclaimer.

## What I am measuring next

- human Precision@3;
- recall of independently identified high-quality opportunities;
- unsupported factual claim rate;
- time from recommendation to confident human decision;
- document-edit effort before submission;
- application and interview outcomes once the sample is large enough to
  interpret responsibly.

See [Evaluation and learnings](docs/evaluation-and-learnings.md) for the
detailed measurement approach and current limitations.
