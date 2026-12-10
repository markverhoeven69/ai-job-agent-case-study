# AI Job Agent

<img src="assets/cover.png" width="100%" alt="Case 02 cover: AI Job Agent, human-in-the-loop decision support. Many vacancies pass through an evaluation funnel to a short list, with the final call left to a human decision. Independent product, built and used.">

### Human-in-the-loop decision support, built and operated end to end

**Portfolio case:** 02 of 5
**Case type:** Independent product development
**My role:** Product owner, designer and builder (sole developer and sole user)
**Status:** In weekday use from early September 2026; **paused since 13 November 2026**. Source code stays private.

---

## 1. Executive summary

| | |
|---|---|
| **Challenge** | For a senior candidate, job search is a **decision-quality problem**, not a search problem. Alerts optimise for volume; the scarce resource is attention. |
| **My contribution** | I defined the thesis, designed the evaluation contract and guardrails, built the system with AI-assisted development, operated it and labelled its output. |
| **Key decisions** | At most **three** recommendations per weekday; AI interprets and maps evidence, while **deterministic rules** own eligibility, ranking and factual claims; the system never decides and cannot apply. |
| **Rationale** | Precision matters more than coverage, and a probabilistic model must not be able to overstate experience or take external action. |
| **Demonstrated value** | A working product in real use: at least one real application was based on its output, and a controlled review rated 2 of 3 shortlisted roles worth applying for. |
| **Evidence status** | Built and observed by its only user. Small samples; no independent validation. Paused after a cost incident, with a documented recovery plan. |

## 2. Context and my role

An independent product for my own job search, run with the discipline I would
apply to a production AI product. Because it served one user, it shows product
practice, not market adoption.

## 3. Business problem and desired outcomes

Job alerts create work rather than better decisions. The hard questions are
whether an opportunity is genuinely worth pursuing, whether the fit is
credible and evidenced, which gaps remain, and how to position experience
without overstating it.

**Desired outcomes:** fewer, better-evidenced recommendations; faster confident
decisions; application drafts that need little editing and never overstate
experience.

## 4. Users and stakeholders

| Group | Role |
|---|---|
| **Candidate (me)** | Only user: reviews, decides APPLY / MAYBE / SKIP, edits and submits |
| **Employers and recruiters** | Indirect: receive only human-reviewed, human-submitted applications; never contacted by the system |

## 5. Strategic options and trade-offs

| Decision | Chosen | Instead of | Why |
|---|---|---|---|
| What to optimise | Opportunity quality × candidate fit × evidence strength | Keyword match or volume | An attractive role can be a weak fit, and the reverse |
| Output size | **0–3 per weekday; three is a maximum, not a quota** | A full list | Protects attention; silence is a valid output |
| Where AI is used | Interpreting requirements and mapping them to evidence | AI owning eligibility, ranking or claims | Deterministic rules are safer where precision matters |
| Application drafts | Deterministic assembly from approved evidence | Free model rewriting | A model rewrite once made a claim broader than its evidence |

## 6. Product architecture

```mermaid
flowchart LR
    A["Discovery<br/>public sources + bounded search"] --> N["Normalise · prefilter<br/>· deduplicate"]
    N --> L["Staged evaluation<br/>inventory · requirements · evidence"]
    L --> V{"Validate evidence,<br/>gaps and verdict"}
    V -->|"invalid"| F["Fail closed"]
    V -->|"valid"| R["Deterministic ranking<br/>max 3 · no padding"]
    R --> G["Application drafts<br/>from approved evidence"]
    G --> H["Human decides,<br/>edits and submits"]

    classDef det fill:#10283B,stroke:#10283B,color:#FFFFFF;
    classDef llm fill:#83CFD2,stroke:#10283B,color:#10283B;
    classDef human fill:#FFFFFF,stroke:#10283B,color:#10283B,stroke-width:2px;
    classDef fail fill:#FFFFFF,stroke:#10283B,color:#10283B,stroke-dasharray:4 3;
    class A,N,V,R,G det;
    class L llm;
    class H human;
    class F fail;
```

Navy: deterministic · turquoise: language-model-assisted · white: human · dashed: fail closed.
**Search discovers opportunities; it does not decide which ones are good.** See
[architecture and guardrails](docs/architecture-and-guardrails.md).

## 7. Data & AI considerations

- **Staged evaluation:** each stage's output is validated before the next.
- **Facts, inferences, gaps and unknowns stay distinct.** Missing evidence is
  unknown, never assumed capability.
- **Four evaluation levels:** software reliability, deterministic validation,
  AI evaluation (golden sets, discovery recall) and human production feedback.
  Automated tests protect behaviour; they are not evidence of AI accuracy.

## 8. Governance and risks

- Candidate facts must trace to approved evidence; transferable experience
  cannot silently become direct experience.
- Invalid model output cannot reach ranking or drafting.
- The system cannot apply, contact employers or turn feedback into policy
  without evaluation.
- **Privacy:** the evidence base, prompts, generated documents, logs and code
  are private and absent from this case.

## 9. Roadmap and success metrics

**Operational learning.** After an email-delivery failure, the scheduler's
retry logic re-ran the full evaluation pipeline instead of only the delivery
step, multiplying paid model calls within days. This was **unintended repeated
pipeline execution**, not duplicate delivery: duplicate-delivery protection
stops the same digest being sent twice, but nothing limited how often the
pipeline itself could be re-executed. I paused the product, revoked access to
external services and documented a reactivation checklist.
*A retry policy is a product and cost decision: failure paths need the same
limits as the happy path.*

**Next, if reactivated:** fix that failure mode first, then measure human
Precision@3, recall of independently identified strong roles, the
unsupported-claim rate, time to a confident decision and editing effort. See
[evaluation and learnings](docs/evaluation-and-learnings.md).

## 10. Evidence and validation status

| Level | What it covers |
|---|---|
| **Built** | Public vacancy discovery; input-quality gates; staged, evidence-grounded evaluation; deterministic validation and ranking; 0–3 weekday recommendations; application drafts; duplicate-safe delivery; human approval before any external action |
| **Built, not yet validated** | A later discovery iteration using structured job-alert intake |
| **Automated regression** | Software behaviour only (schemas, fail-closed validation, gap preservation, duplicate-delivery protection). Latest retained full run: 741 passed, 0 failed; it predates later tests, so not every current test function has a recorded passing run. Not evidence of AI accuracy |
| **Observed in single-user operation** | Weekday runs from early September 2026 until the pause. Discovery benchmark recall from 0/5 to 2/5. At least one real application was based on system output |
| **Self-evaluation** | One controlled shortlist: 2 APPLY, 1 MAYBE (n=3). In five digests in September 2026, I labelled 13 recommendations: 6 APPLY, 5 MAYBE, 1 APPLY-or-MAYBE, 1 SKIP. Labelled by the only user; not independent validation, and too few to establish precision |
| **Not validated** | AI product performance: stable precision, market-wide recall, time saved, interview or hiring impact, use by anyone else |

## 11. Key learnings and next steps

- Better prompts do not replace good product architecture.
- Diagnose the failing layer before retuning the model.
- Deterministic generation can beat model creativity when facts matter.
- Production reveals requirements offline evaluation misses, including cost
  behaviour in failure modes.
- Human-in-the-loop is an architecture choice, not a disclaimer.

---

**Privacy:** private inputs, runtime artefacts and source code are
intentionally excluded. Examples are generic or synthetic.

Part of the [portfolio of Mark Verhoeven](https://github.com/markverhoeven69).

[← Previous: 01 Data Platform Strategy & Adoption](https://github.com/markverhoeven69/data-platform-strategy) · [Portfolio overview](https://github.com/markverhoeven69/markverhoeven69) · [Next: 03 AI-first B2B SaaS Product Strategy →](https://github.com/markverhoeven69/ai-first-product-strategy-case)
