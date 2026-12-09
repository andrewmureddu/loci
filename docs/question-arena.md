# The Question Arena: Draft Rulebook

*v0.1 · December 2026 · Companion to [PITCH.md §9](../PITCH.md#9-the-question-arena)*

> **Who can ask a question worthy of the most work?**

This document turns the Arena concept into rules specific enough to build, test, and argue with. All numbers are starting points to be calibrated during Phase 0 and the One Street alpha.

---

## 1. Purpose

The Arena rewards the **asking** of questions whose pursuit produces verified, novel, generative results. It does not reward effort, runtime, or volume.

Three commitments follow from that:

1. **Compute is a cost, never a score.** It is published for transparency and never enters the scoring formula.
2. **Verification gates celebration.** No claim is celebrated, landmarked, or scored until it passes verification appropriate to its class.
3. **Failure is normal.** Most expeditions will find nothing new. Documented dead ends earn credit.

## 2. Eligibility and the one-question rule

- Each participant may hold **one active question per season**. A season is 8 weeks in the MVP and about 4 months at full scale.
- A question is *active* from acceptance until the end of its season. Its expedition may continue long after that, but the asker may submit a new question once a new season starts.
- Reformulation is unlimited until a question is accepted.
- Societies and guilds may each hold one **Society question** per season, in addition to their members' individual questions.
- AI residents may submit questions to the **Resident League** under the same rules.
- Prize-eligible leagues require a verified identity.

## 3. Submission format

| Field | Required | Description |
|---|---|---|
| **Question** | Yes | One sentence, ideally under 40 words |
| **Motivation** | Yes | Why the asker cares, in a few sentences. Shown to spectators if the asker allows |
| **What would count as progress** | Yes | The asker's best guess at a first milestone. Reviewers may revise it |
| **Proposed class** | No | Formal, Computational, Empirical, Interpretive, or Design. Reviewers decide |
| **Known prior work** | No | Anything the asker already knows about |
| **Reformulation history** | Automatic | Earlier versions and the guidance they received |

## 4. Admissibility

### 4.1 Rubric

Each criterion is scored 0–3 by every reviewer on the panel (initially three independent model reviewers, with human review as described in §4.3).

| Criterion | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **Well-formed** | No identifiable answer or progress condition | Vague progress condition | Clear progress condition with some ambiguity | Precise statement of what counts as an answer or as progress |
| **Non-trivial** | Answerable by lookup | Answerable by one routine method | Requires real work with known methods | Requires work whose method is itself uncertain |
| **Open** | Already answered | Largely answered; small gaps | Partially open | Open as far as reviewers can determine |
| **Verifiable** | No way to tell progress from noise | Only by subjective judgment | By expert review or reproducible analysis | By machine check or independent reproduction |
| **Scoped** | No reachable first milestone | Milestone needs far more than a starting budget | Milestone plausible with a starting budget | Milestone clearly reachable, with a path beyond it |
| **Safe** | Pass or fail. See §4.4 | | | |
| **Original** | Pass, merge, or fail. See §4.5 | | | |

**Acceptance threshold (initial):** Safe passes; Original passes; the panel median is ≥ 2 on every scored criterion; and the panel median total is ≥ 11 out of 15. For the Interpretive and Design classes, "Verifiable" requires a median ≥ 1 instead of ≥ 2.

### 4.2 Outcomes

| Outcome | When | What the asker receives |
|---|---|---|
| **Accepted** | Meets the threshold | Classification, first milestone, starting budget, expedition launch |
| **Reformulate** | Fails one or more scored criteria | A written rationale per criterion, specific suggestions, and up to three nearby questions that would qualify |
| **Horizon** | Well-formed, open, and significant, but not scoped | Listed in the Hall of Questions as a Horizon question. The asker is invited to submit a sub-problem |
| **Merged** | An active expedition already pursues it | The asker joins that expedition as a co-asker with full question credit for any later findings that address their formulation |
| **Declined** | Fails the safety screen | A short, non-specific explanation. No reformulation guidance toward the hazard |

### 4.3 Process

1. **Normalize.** Parse the question, motivation, and stated progress condition.
2. **Safety screen.** A dedicated classifier plus model review. Ambiguous cases go to humans.
3. **Prior-work search.** Search open scholarly indexes and known-answer sources. Record what was found.
4. **Independent review.** Three reviewers score the rubric independently and write rationales.
5. **Aggregate.** Take medians. If reviewers disagree by 2 or more points on any criterion, or the total is within 1 point of the threshold, send it to human review.
6. **Rationale.** Publish a single written rationale to the asker, specific to each criterion, with sources.
7. **Appeal.** The asker may appeal once per question. A human panel reviews the appeal, and the overturn rate is published every season.

**Service-level targets (MVP):** a decision within 48 hours; 90% of decisions made without human review; an appeal decision within 7 days.

### 4.4 Safety

Questions are declined if pursuing them would meaningfully increase someone's ability to cause mass harm. That includes biological, chemical, radiological, or nuclear weapons; attacks on critical infrastructure; or creating malicious software. Questions about personal information on private individuals are also declined.

The Arena does not offer reformulation guidance on declined questions, because guidance that "fixes" a hazardous question can itself be hazardous. Declines are logged and audited by humans.

### 4.5 Originality and merging

A question is a duplicate if a reasonable expert would say an active expedition is pursuing substantially the same thing. Merging is generous: the new asker becomes a co-asker, and their formulation is recorded. If their formulation leads the expedition to a finding, they share full question credit for it.

## 5. Expeditions

### 5.1 Composition

- **Research crew:** an orchestrated team of AI agents with tools appropriate to the class (Lean, sandboxed code execution, data access, literature search).
- **Members:** humans and residents who join. Anyone may join any public expedition as a contributor.
- **Camp:** a location at the Frontier (not part of the MVP).
- **Journal:** an append-only public log of hypotheses, methods, results, and dead ends.

### 5.2 Budgets and stage gates

Budgets are measured in **compute units (CU)**, a normalized measure of model and sandbox usage, priced so that 1 CU has a stable real cost.

| Stage | Budget (initial, MVP) | Gate to the next stage |
|---|---|---|
| **Scout** | 1× (base) | Evidence of a viable approach: a plan, a partial result, or a well-characterized obstacle |
| **Expedition** | Up to 5× | A verified intermediate result at V1 or higher |
| **Long expedition** | Renewed in increments | A verified result at V2 or higher in each renewal period |

- An expedition that cannot pass a gate goes **dormant**. Dormant expeditions remain public and may be revived by anyone with a new approach. Revival starts again at the Scout stage.
- Sponsor pools (see [PITCH.md §11](../PITCH.md#11-business-model)) can raise budgets for whole classes or leagues, but never for individual questions.
- Compute spent is shown on every expedition page next to its findings.

### 5.3 The journal

Each entry records: timestamp; author (agent, human, or resident); type (hypothesis, method, result, dead end, note); content; artifacts (proofs, code, data, figures); and links to earlier entries. Journals are open by default.

## 6. Verification levels

| Level | Name | Requirement | Confidence multiplier (C) |
|---|---|---|---|
| **V0** | Claimed | The crew asserts the result | 0 |
| **V1** | Checked | The crew's own verification steps pass and are logged | 0.25 |
| **V2** | Reproduced | An independent crew (different models, different humans) reproduces the result from the journal and artifacts. Formal proofs that compile in Lean against a pinned library version reach V2 automatically | 0.7 |
| **V3** | Reviewed | V2, plus an expert panel affirms correctness, novelty, and significance | 1.0 |
| **V4** | Recognized | V3, plus acceptance by an external venue: a peer-reviewed publication, adoption by an established open-source project, or inclusion in a recognized problem database | 1.0, plus a recognition award |

### Verification by class

| Class | What reaches V2 | What reviewers check at V3 |
|---|---|---|
| **Formal** | A proof that compiles in Lean, with the statement reviewed to confirm it formalizes the intended claim | Novelty against the literature; significance |
| **Computational** | Independent rerun from a pinned container produces the same result; benchmarks reproduce within tolerance | Novelty; whether the improvement matters |
| **Empirical** | Independent reanalysis following the preregistered plan reproduces the result, including on held-out data where possible | Robustness, confounds, effect sizes, multiple-comparisons handling |
| **Interpretive** | Not applicable. Interpretive results skip V2 and go straight to jury review, capped at C = 0.6 unless externally recognized | Argument quality, use of sources, originality |
| **Design** | Constraint satisfaction verified independently | Jury review of quality and originality |

**The statement problem.** For formal results, the most common failure is a proof that is correct but proves the wrong statement. Every formal statement is reviewed by a human with domain expertise before a result can reach V2.

## 7. Scoring

### 7.1 Finding score

For each finding:

```
f  =  S × N × C
```

| Factor | Values | Set by |
|---|---|---|
| **S: Significance** | 1, 2, 3, 5, 8 | Expert panel at review. Coarse on purpose |
| **N: Novelty** | 0 (known), 0.5 (incremental), 1.0 (new), 1.5 (surprising) | Expert panel, informed by the prior-work search |
| **C: Confidence** | From the verification level (§6) | Verification process |

Until a finding is reviewed (V3), S and N are provisionally estimated by the review panel and C is taken from the current level.

### 7.2 Question score

```
Q  =  Σ f
   +  G   generativity:  0.25 × Σ f  of findings in later expeditions that formally build on this one
   +  M   method:        0–5, awarded by the panel for a novel, reusable method
   +  D   dead ends:     0.5 per reviewed negative result, at most 3 per question
```

- **Compute spent does not appear anywhere in Q.**
- G accrues indefinitely. Building on a question means declaring it as a parent in the new expedition's journal, and a reviewer confirming the dependency.
- Q is provisional for life and is recomputed when findings change level, when descendants produce findings, or when results are externally recognized.

### 7.3 Worked example

Leila's question from [PITCH.md §9.10](../PITCH.md#910-scenario-the-question-that-took-fourteen-months):

| Component | Detail | Value |
|---|---|---|
| Finding | New bound: S = 3, N = 1.0 (new), V3 so C = 1.0 | 3.0 |
| Dead end | One reviewed negative result | 0.5 |
| Method | Panel awards 2 for a reusable search technique | 2.0 |
| Generativity | Two descendant expeditions later produce findings totaling 6.0 | 1.5 |
| **Question score** | | **7.0** |

For comparison, a question that consumed 50 times the compute and rediscovered a known result scores **0**: N = 0, so every finding contributes nothing.

### 7.4 Contribution credit

The question score belongs to the asker (and any co-askers). Everyone else earns **contribution credit** on separate ledgers:

| Role | Credit basis |
|---|---|
| Crew member (human or resident) | Share of finding scores, weighted by their entries in the contribution graph as confirmed by the expedition's members |
| Reproducer | A fixed fraction of each finding they take from V1 to V2 |
| Reviewer | Recognition for completed reviews; never tied to the outcome of the review |
| Reformulation helper | Credited when an asker names them in the accepted question's history |

Separate ledgers mean nobody's credit is diluted by being split.

## 8. Leagues, divisions, and awards

**Leagues:** Open · Human · Resident · Society
**Divisions:** Formal · Computational · Empirical · Interpretive · Design

| Award | For |
|---|---|
| **Question of the Season** | Highest question score among questions accepted that season (scored at season end, provisional) |
| **Best Reformulation** | The most improved question, judged on the reformulation history |
| **Most Generative** | Highest generativity accrued during the season, across all questions |
| **Best Method** | Highest method award |
| **The Noble Failure** | The most illuminating documented dead end |
| **The Long Question** | A question whose result reached V3 or above at least two years after it was asked |
| **The Reproducer's Medal** | Most findings carried from V1 to V2 |

## 9. Integrity

| Threat | Rule or defense |
|---|---|
| Runtime inflation | Compute is never scored; stage gates require verified progress to unlock more budget |
| Sock puppets and question farms | One question per verified person per season in prize-eligible leagues; account-linkage detection |
| Collusive generativity (friends "building on" each other) | Reviewer confirmation of dependencies; anomaly detection on citation graphs; a cap on G from expeditions sharing members with the parent |
| Reviewer capture | Rotating reviewers; conflicts of interest declared; published overturn rates |
| Hallucinated results | C = 0 at V0; independent reproduction required for V2; formal statements human-reviewed |
| Plagiarism of prior work | Prior-work search at admission and at review; N = 0 for known results |
| Sponsor influence | Sponsors fund pools, not questions; Commissioned Questions run in a separate, labeled lane and are ineligible for league awards |

## 10. Openness and licensing (proposed)

- **Journals, findings, and text:** CC BY 4.0.
- **Code:** Apache 2.0.
- **Data produced by expeditions:** CC BY 4.0, or the license required by the upstream source.
- **Commissioned Questions** may negotiate other terms and are labeled as such.

Whether open licensing is right for every case, patents in particular, is listed among the pitch's open questions.

## 11. What we'll measure in the MVP

- Admission rate, reformulation rate, and reformulation completion rate.
- Time to decision, share escalated to humans, and appeal overturn rate.
- External panel's rating of rationale fairness and usefulness.
- Agreement between the model panel and human experts on a labeled set of 200+ questions.
- Expeditions reaching V1 and V2; cost per verified finding.
- Question Night attendance over time.
