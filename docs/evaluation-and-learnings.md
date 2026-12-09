# Evaluation and Learnings

## Evaluation philosophy

An AI product is not successful because it runs, produces fluent output, or
passes software tests.

This product separates four questions:

1. Does the software behave reliably?
2. Do deterministic guardrails enforce the product contract?
3. Does the AI make useful, evidence-grounded judgements?
4. Do those judgements improve real human decisions and preparation work?

Each requires different evidence.

| Evaluation layer | Primary question | Typical evidence |
|---|---|---|
| **Software reliability** | Does the system execute correctly and safely? | Automated tests, schemas, retries, idempotency |
| **Deterministic validation** | Are hard rules and factual boundaries enforced? | Invariant tests, evidence checks, failure cases |
| **AI/product evaluation** | Are semantic judgements useful and grounded? | Golden cases, requirement coverage, evidence mapping, human comparison |
| **Human production feedback** | Does the product deserve attention and reduce work? | APPLY / MAYBE / SKIP decisions, edit quality, review time, outcomes |

No single metric substitutes for the others.

## 1. Software reliability

The automated suite covers normalisation, source retrieval, deduplication,
input quality, staged schemas, evidence traceability, factuality, conservative
recovery, ranking, maximum-three behaviour, application preparation, delivery,
duplicate protection, scheduling, and failure handling.

The current implementation contains **874 statically identifiable test
functions**. The latest documented full regression is **741 passed, 0
failed**; that run predates later changes that added more tests.

The distinction matters:

- 874 is the current static test-function count, **not** a count of passing
  tests: no retained run covers all 874;
- 741 passed is the latest retained full-regression result;
- neither number measures AI accuracy or recommendation quality.

## 2. Deterministic validation

Deterministic validation protects boundaries that should not depend on model
judgement.

### Input quality

Before evaluation, the system checks whether the source is a usable job-detail
source, whether the content is sufficiently complete, whether explicit hard
constraints are violated, and whether the vacancy duplicates an existing
record.

### Structural integrity

Model output must conform to strict schemas. Invalid fields, missing
components, unsupported labels, malformed identifiers, and broken
traceability can block downstream use.

### Evidence integrity

Candidate claims must reference approved evidence. The product verifies that
references exist and that unknown evidence does not appear as positive
support.

### Gap preservation

A material gap cannot disappear because a later stage would prefer a stronger
verdict. Partial coverage must preserve the unsupported component.

### Downstream eligibility

Only a successfully validated final evaluation can be ranked, shortlisted,
used for application preparation, or included in the digest. A raw APPLY or
REVIEW string from an invalid response has no authority.

### Delivery integrity

Successful delivery is terminal for a run, duplicate sends are blocked,
overlapping runs are skipped, only transient delivery errors are retried, and
generated artefacts survive a delivery failure.

## 3. AI/product evaluation

## Golden datasets

Different evaluation sets test different product capabilities.

### Evaluator cases

Human-labelled evaluator cases examine whether material requirements were
identified, evidence was mapped correctly, direct and transferable experience
remained distinct, important gaps were preserved, and the final verdict
followed the evidence.

These cases support structured review. They are not collapsed into one
unqualified "AI accuracy" score.

### Deterministic discovery cases

A separate golden set evaluates normalisation, duplicate behaviour,
deterministic prefilter decisions, reason codes, and false-negative
protection. These labels are not evaluator verdicts.

### Query-first discovery benchmark

A small discovery benchmark contains five positive cases and one boundary
control. Documented live discovery recall evolved from 0/5 to 1/5 and then
2/5. Remaining misses included opportunities the external search index did
not return.

This measures discovery recall on a small benchmark. It does not measure
recommendation quality or market-wide coverage.

## Controlled human review

One controlled three-opportunity shortlist received:

- 2 APPLY decisions;
- 1 MAYBE decision;
- 0 SKIP decisions.

This produced APPLY Precision@3 of **2/3** and APPLY-or-MAYBE Precision@3
of **3/3**, with **n=3**.

It was a useful signal that the discovery path could surface relevant
opportunities. It was not evidence of stable production precision, and the
product was not retuned from those three labels.

## 4. Human production feedback

Production feedback is the reference signal for whether a recommendation
deserves attention:

- **APPLY** — worth pursuing;
- **MAYBE** — potentially valuable but requires human resolution;
- **SKIP** — not worth pursuing.

The product ran in weekday use from early September 2026 until it was
deliberately paused on 13 November 2026. During that period, at least one real
application based on system output was submitted by the human user.

In five weekday digests in September 2026, I labelled 13 recommendations:
6 APPLY, 5 MAYBE, 1 APPLY-or-MAYBE and 1 SKIP. This is self-evaluation by the
product's only user, not independent validation. The sample is too small to
establish precision, and the product was not retuned on it.

Ranking and evaluation changes wait until more outcomes and document-edit
evidence have been reviewed.

These observations establish real use. They do not establish interview or
hiring impact.

## Important failure cases

## 1. Fluent output was not enough

**Observation:** A model-assisted factual rewrite broadened a claim beyond
what the approved evidence supported.

**Diagnosis:** The problem was not missing prompt detail. The model had too
much authority in a factual path.

**Change:** Factual application generation moved to deterministic,
evidence-bound slots. Optional model-written factual prose was disabled.

**Learning:** Deterministic generation can outperform model creativity where
factual precision matters.

## 2. Poor recommendations were caused by poor inputs

**Observation:** An early production digest produced three recommendations
the human user did not want to pursue.

**Diagnosis:** Investigation found deterministic input and filtering problems,
including incomplete vacancy content, unsuitable source pages, geography
handling, and role-level noise.

**Change:** The product hardened content-quality checks, job-detail source
validation, geography classification, role filtering, and source coverage.
The evaluator and ranking policy were not immediately retuned.

**Learning:** Diagnose the failing layer before changing the model.

## 3. Discovery breadth and recommendation quality were separate

**Observation:** Polling known sources provided predictable data but missed
opportunities elsewhere.

**Diagnosis:** This was a discovery-recall limitation, not an evaluator
problem.

**Change:** A secondary query-first channel was developed behind a bounded
interface, evaluated in shadow mode, hardened against low-quality result
pages, and then enabled in production. Search proposes sources; it does not
determine fit or ranking. A later iteration replaced broad web search with
structured job-alert intake; that iteration was built but not yet validated
before the pause.

**Learning:** Product architecture should separate discovery recall from
recommendation precision.

## 4. Cached output became inconsistent with changed preferences

**Observation:** A relevant preference changed, but an older attractiveness
evaluation was reused.

**Diagnosis:** The cache was technically valid for the vacancy and evaluator
version but invalid for the current product context.

**Change:** Cache identity was expanded to include semantically relevant
preference inputs while ignoring whitespace-only changes.

**Learning:** Cache invalidation can be a product-consistency issue, not
merely an engineering issue.

## 5. The first unattended run exposed environmental requirements

**Observation:** The core pipeline completed, but delivery encountered a
transient network failure in the scheduled operating environment.

**Diagnosis:** Offline functional success had not represented production
conditions.

**Change:** The product added bounded retries, weekday catch-up behaviour,
daily idempotency, duplicate protection, and preservation of generated
artefacts after delivery failure.

**Learning:** Production conditions reveal requirements that offline
evaluation misses.

## 5b. A retry policy re-executed the whole pipeline

**Observation:** After an email-delivery failure, the scheduler's retry logic
re-ran the full evaluation pipeline instead of only the delivery step,
multiplying paid model calls within days.

**Diagnosis:** Two different safeguards had been conflated. Duplicate-delivery
protection stops the same digest being *sent* twice; it does not limit how
often the pipeline is *executed*. The incident was unintended repeated pipeline
execution, not duplicate delivery.

**Change:** The product was paused on 13 November 2026, access to external
services was revoked, and a reactivation checklist was documented. Fixing this
failure mode is the first condition for reactivation.

**Learning:** A retry policy is a product and cost decision; failure paths need
the same limits as the happy path.

## 6. Small positive samples created pressure to optimise too early

**Observation:** Small controlled shortlists produced encouraging human
judgements.

**Response:** Results were recorded with their sample sizes, but ranking and
evaluation policy were not tuned to individual cases.

**Learning:** Small samples should trigger investigation, not premature
optimisation.

## Why human-in-the-loop matters

Human review is not a generic disclaimer for uncertain AI. It determines
whether an opportunity deserves attention, resolves personal trade-offs that
should not be reduced to one score, checks whether positioning is credible,
reviews document quality, controls submission, and creates the reference
signal for future evaluation.

The architecture prevents the product from crossing this boundary
autonomously.

## What remains unproven

The current evidence does not establish:

- stable production Precision@3;
- high recall across the full opportunity market;
- consistent time savings across applications;
- interview-rate or hiring-outcome improvement;
- generalisation to other candidates;
- the quality of every generated document;
- causal impact from the first submitted application;
- that automated tests predict human recommendation quality.

These remain explicit limitations.

## Next measurement phase

### Recommendation quality

Record APPLY / MAYBE / SKIP for each recommendation, including a high-level
reason category and whether the decision changed after deeper review. Report
APPLY and APPLY-or-MAYBE Precision@3 separately.

### High-quality opportunity recall

Maintain an independently sourced set of strong opportunities. Measure how
many were discovered, retained by deterministic filtering, evaluated
successfully, and shortlisted.

### Document quality

For seriously considered or submitted applications, record whether each draft
needed no edit, a light edit, a substantial edit, or rejection. Track
unsupported-claim and missing-evidence defects separately. The unsupported
factual claim target remains zero.

### Human effort

Measure time to review the digest, reach a decision, and make documents
submission-ready compared with the previous manual workflow.

### Outcomes

Only after sufficient volume, examine submission, employer response, and
interview progression by system verdict and confidence. These lagging outcomes
should not be optimised before recommendation quality and factual safety are
stable.

## Measurement discipline

Future changes should follow this loop:

```text
Production observation
→ classify the failing product layer
→ formulate a general hypothesis
→ test against representative cases
→ shadow the change
→ review human outcomes
→ release with a rollback boundary
```

Feedback should not silently update weights, prompts, or constraints. The goal
is not continuous model activity. It is continuous improvement in decision
quality.
