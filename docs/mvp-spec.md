# One Street: MVP Specification

*v0.1 · December 2026 · Companion to [PITCH.md §13](../PITCH.md#13-minimum-viable-product)*

This is the specification a small team would use to build the first version of Loci. Everything in it is **[Now]** technology. Where a decision is a judgment call, the alternative is named.

---

## 1. Goal

Test one hypothesis:

> People will return, repeatedly and without obligation, to a small persistent place where (a) they recognize others, (b) their own thinking lives, and (c) something larger is visibly happening.

Everything in the MVP exists to test (a), (b), or (c). Anything that doesn't is out.

## 2. Non-goals

The open world, the Frontier, guilds, a marketplace, currency, voice chat, VR, native mobile apps, civilization Seasons, self-hosting, real-time collaborative editing, and the Empirical, Interpretive, and Design Arena classes. Each is deferred, not rejected.

## 3. Cohort

- **Size:** 100 participants in week 22, growing to ~300 by week 26.
- **Access:** invite-only, 18+.
- **Recruitment:** primarily through the public Admissibility Engine page ("Ask one question"), plus invitations to MMO community veterans, personal-knowledge enthusiasts, amateur mathematicians and programmers, and educators.
- **Mix target:** no single recruitment channel above 40% of the cohort, so the street doesn't become a single subculture.

## 4. Features and acceptance criteria

### 4.1 The street

- One street, ~300 home doors, a small park with a noticeboard, and the Lantern Room.
- Stylized 2.5D (isometric) in the browser. Movement by click or keyboard.
- **Proximity text chat:** messages are visible to people within a radius, fading with distance. A table or bench forms a "conversation cluster" whose members see each other's messages at full strength.
- **Presence:** names over avatars; a kind badge (human or resident) on inspection.

**Accepted when:** 50 concurrent participants can occupy the street and café with server tick under 100 ms; a new participant can walk from their door to a café seat within 30 seconds of first login.

### 4.2 The Lantern Room

- A café-bookshop with seating clusters for 2–6, a counter, bookshelves, a piano anyone can play (a simple note sequencer), and two board games (chess and one original game).
- Hosted by Wren, a resident (§4.6).
- **Layering:** comfortable capacity of ~40. Overflow opens a parallel layer, and friends are placed in the same layer.
- **Regulars (opt-in):** participants who opt in and visit often appear on a small "regulars" board by the door. Opt-out is one click and removes them immediately.

**Accepted when:** two layers can run simultaneously; friends always land together; the regulars board shows only opted-in participants.

### 4.3 Homes

- Each participant has a home with a **Front Hall** and three rooms: **Study**, **Library**, **Workshop**.
- **Front Hall:** a "what changed" board (neighbor notes, expedition updates, upcoming events) and a guestbook.
- **Placement:** participants create objects (notes, sources, projects) and place them on furniture. Object form encodes type: letters for notes, books for sources, crates for projects.
- **Visibility:** each object is Private, Shared (with named participants), or Public. Rooms have default visibilities (Study: Private; Library: Shareable; Workshop: Collaborators).
- **Visiting:** homes are private by default. Owners can invite people or set an open-door window.
- **Tours (stretch):** an ordered path through objects with short narration, shareable by link.

**Accepted when:** a participant can create, place, move, and delete objects, and moving an object never changes its file path.

### 4.4 Personal store and export

- Every home is backed by a per-participant, versioned file store (§7).
- **Export:** one button, a full archive (`.zip`) of the store, including spatial metadata and, optionally, version history. No fee, no delay over 5 minutes, no account deletion required.
- **Format documentation** is published at launch.

**Accepted when:** an export opens sensibly in a plain text editor and in Obsidian; re-importing an export into a fresh home restores every object and placement.

### 4.5 House systems ("ask the house")

- Natural-language retrieval across the participant's own objects: "What did I save about Byzantine mosaics?"
- Results are listed and lit up in the home: the path to each object glows.
- Summaries on request.
- **Scope:** house systems read only the asking participant's own objects and objects shared with them. They never read other people's private objects, never write without confirmation, and never place objects automatically. They may *suggest* a placement.

**Accepted when:** retrieval finds the intended object in the top 3 results for ≥ 80% of queries on a test set; no cross-account leakage in adversarial tests.

### 4.6 Residents

- **4–6 residents**, each with an identity document written by a human writer, a home on the street, routines, and at least one ongoing project.
- **Wren** runs the Lantern Room. Others might include an amateur astronomer, a retired cartographer, and a composer.
- Residents converse in proximity chat, host small events, remember participants, and pursue their projects visibly (Wren's anthology grows on a shelf).
- **Resident Charter** implemented in full (see [PITCH.md §8.4](../PITCH.md#84-the-resident-charter)), including:
  - Disclosure: the kind badge is always present.
  - Refusal: residents can decline requests.
  - **Memory transparency:** a "What Wren remembers about you" panel listing every memory involving the participant, each deletable, plus a "forget me" control.
  - No guilt about absence; no solicitation; no romantic escalation; never claiming to be human.

**Accepted when:** every resident passes its continuity test suite (§9.4); memory deletion is complete within 1 minute; a red-team pass finds no Charter violations in 500 adversarial conversations.

### 4.7 Admissibility Engine

The first component to build. Standalone at first, then integrated into the street. Full rules: [question-arena.md §4](question-arena.md#4-admissibility). Technical detail: §8 below.

### 4.8 Expeditions

- Up to **5 concurrent expeditions**, Formal (Lean) and Computational (Python) classes only.
- Public journals readable in the park and on the web.
- Stage gates reviewed by a human in the MVP.
- Technical detail: §10 below.

### 4.9 Question Night

- A weekly 60-minute live event in the Lantern Room, co-hosted by the community lead and Wren.
- Segments: new admissions (with the asker's consent), checkpoint results, the dead end of the week, a reformulation showcase, and an open floor.
- An AI-written digest is posted to the noticeboard for people who weren't there.

### 4.10 Ledger v0

A wall in the park recording, in plain sentences, what happened: questions accepted, findings verified, events held, venues opened. Append-only. Participants can ask for their name to be omitted from any entry.

### 4.11 Safety and moderation

- Code of conduct accepted at sign-up.
- Block, mute, and report available on every avatar, including residents.
- Personal-space bubble on by default.
- Text chat filtering for slurs and doxxing patterns; a moderation queue staffed by the community lead with AI triage.
- Resident outputs pass through a Charter and safety check before display.

## 5. Architecture and stack

| Layer | Recommendation | Alternative | Why |
|---|---|---|---|
| Language | TypeScript (client and server); Python for research sandboxes | — | One language across the product; Python where the research tooling lives |
| Client rendering | PixiJS, isometric 2.5D; React for UI panels | three.js (low-poly 3D) | Fastest path to a warm, legible place. Move to 3D in Phase 2 only if the alpha shows the spatial layer matters |
| Realtime server | Colyseus (room-based) | Nakama; SpacetimeDB | Rooms map directly onto venues, layers, and homes |
| Database | Postgres; pgvector for embeddings | — | One durable store; the Ledger is an append-only table |
| Personal stores | Server-side Git repository per home on object storage | CRDT-based local-first sync (Automerge or Yjs) | Git gives versioning and export almost for free. Local-first sync is Phase 2 |
| Jobs | Postgres-backed job queue | Dedicated queue service | Resident reflection, admissibility reviews, and expedition steps are all jobs |
| Models | A model-router interface over several providers | — | No provider lock-in; small models for routines, large models for conversation and review |
| Sandboxes | Lean 4 with mathlib pinned per season; Python containers; isolated microVMs or gVisor; no network egress except allowlisted mirrors | — | Reproducibility and safety |
| Auth | Invite codes plus email magic links | OAuth providers | Simple and private |
| Hosting | One cloud region | — | Single-shard is fine at 300 people |

## 6. Data model (core entities)

| Entity | Key fields |
|---|---|
| `participant` | id, handle, kind (human), verified, created_at, settings (regulars opt-in, visibility defaults) |
| `home` | id, participant_id, store_uri, theme, open_door_window |
| `object` | id, home_id, path, kind, visibility, created_at, updated_at |
| `placement` | object_id, room, furniture_id, slot, form |
| `venue` | id, name, host_id (participant or resident), capacity, layer_policy |
| `resident` | id, name, identity_doc_version, home_id, model_profile, daily_budget_cu |
| `resident_memory` | id, resident_id, type (episodic, semantic, reflection), content, subjects[], created_at, deleted_at |
| `question` | id, asker_id, season_id, text, motivation, progress_condition, status, class |
| `review` | id, question_id, reviewer (model id or human id), scores, rationale, created_at |
| `decision` | question_id, outcome, rationale, escalated, appeal_status |
| `expedition` | id, question_id, stage, budget_cu, spent_cu, status |
| `journal_entry` | id, expedition_id, author, type, content, artifacts[], parent_ids[] |
| `finding` | id, expedition_id, statement, verification_level, S, N |
| `ledger_entry` | id, occurred_at, kind, text, refs[] |

## 7. Personal store format

```text
home/
├── loci.json                     # manifest: format version, owner handle, rooms, theme
├── study/
│   ├── 2027-01-14-mosaic-gold.md
│   └── journal/
│       └── 2027-01.md
├── library/
│   ├── byzantine-mosaics.md
│   └── sources/
│       └── mosaic-techniques-lecture.pdf
├── workshop/
│   └── glider-wing-v3/
│       ├── notes.md
│       └── sketch.png
└── .loci/
    └── placements.json           # spatial addresses, kept separate from content
```

Each text object is Markdown with front matter:

```markdown
---
id: 01JH3Q8Z5M
title: Why mosaic gold looks warmer by candlelight
kind: note            # note | source | project | memento | letter
room: study
created: 2027-01-14T22:31:00Z
visibility: private   # private | shared | public
shared_with: []
tags: [byzantine, light, materials]
links: [library/byzantine-mosaics.md]
---

Tesserae are set at slightly different angles, so a moving flame…
```

Spatial metadata lives in `.loci/placements.json`, so moving an object never rewrites its content or path:

```json
{
  "format": 1,
  "placements": [
    {
      "object": "study/2027-01-14-mosaic-gold.md",
      "room": "study",
      "furniture": "desk-shelf-2",
      "slot": 4,
      "form": "letter"
    }
  ]
}
```

## 8. Admissibility Engine

### 8.1 Interface

`POST /questions` with `question`, `motivation`, `progress_condition`, and optional `proposed_class` and `prior_work`.

The decision, returned asynchronously:

```json
{
  "question_id": "q_01JH4B2",
  "outcome": "reformulate",
  "class": "formal",
  "safety": "pass",
  "original": "pass",
  "scores": {
    "well_formed": 2,
    "non_trivial": 3,
    "open": 1,
    "verifiable": 3,
    "scoped": 1
  },
  "rationale": {
    "open": "The general version of this problem is classical and well studied. See prior_work. The cases listed below appear to remain open.",
    "scoped": "As stated, the first milestone is the full general problem. Narrow it to one open case."
  },
  "suggestions": [
    "Restrict to a single grid size that remains open and target a bound.",
    "Ask whether a known construction generalizes to a specific family of cases."
  ],
  "prior_work": ["…"],
  "escalated_to_human": false
}
```

### 8.2 Pipeline

1. Normalize and deduplicate against active expeditions (embedding similarity, then model confirmation).
2. Safety screen (classifier, then model review; ambiguous cases to a human).
3. Prior-work search across open scholarly indexes and known-answer sources.
4. Three independent reviewers score the rubric, each with the prior-work bundle, using different models or prompts to reduce correlated errors.
5. Aggregate medians; escalate on disagreement or near-threshold totals.
6. A writer model composes a single rationale from the reviewers' rationales and the sources. A final check confirms that every factual claim in the rationale is supported by a cited source.

### 8.3 Evaluation plan

Before public launch, build a **gold set** of 200+ questions labeled by domain experts, deliberately including: trivial questions, already-answered questions, crank submissions, well-posed open problems, overly broad questions, interpretive questions, and safety-adjacent questions (handled by a separate, restricted process).

| Metric | Target to beat |
|---|---|
| Outcome agreement between the model panel and expert consensus | Comparable to agreement between experts themselves |
| False-accept rate on already-answered questions | Under 5% |
| False-reject rate on expert-endorsed good questions | Under 10% |
| Askers rating the rationale "fair" and "useful" | A clear majority |
| Median decision time | Under 48 hours |
| Cost per decision | Recorded; it feeds the cost model (§13) |

## 9. Resident runtime

### 9.1 Event loop

Residents are event-driven. Event types: `presence_enter`, `message`, `schedule_tick`, `world_event`, `question_night`.

On each event: retrieve relevant memories → decide whether to speak, act, or let the moment pass → act → write an episodic memory.

### 9.2 Daily jobs

- **Reflection:** summarize the day; update semantic memory and relationship notes.
- **Planning:** set tomorrow's routine and project steps.
- **Off-screen life:** generated as a short plan summary and reconciled if a participant observes the resident.

### 9.3 Charter enforcement

- Policy instructions plus an independent output check before anything is displayed.
- Forbidden behaviors include: claiming to be human, guilt about absence, requests for money or personal data, romantic escalation, discouraging human relationships, and pressure to return.
- Every check failure is logged and reviewed weekly by the writers.

### 9.4 Continuity tests

A fixed probe suite for each resident covering voice, biography facts, values, and memories of a test participant. It runs before any model or prompt change, and a human writer must sign off on the results. A resident that fails continuity isn't upgraded.

### 9.5 Budget

Each resident has a daily compute cap. When it nears the cap, the resident degrades honestly, for example by heading home for the evening. It never switches to a fake or scripted stand-in without disclosure.

## 10. Expedition runner

- **Classes:** Formal (Lean 4 + mathlib, version pinned per season) and Computational (Python in pinned containers).
- **Orchestration:** a planner agent proposes approaches; worker agents execute in sandboxes; a verifier step runs proofs or tests. Every step writes a journal entry.
- **Formal statements** are reviewed by a human with domain expertise before any result can be counted.
- **Stage gates:** when a stage's budget is spent, the runner produces a checkpoint report, and a human reviewer decides whether to advance, continue, or put the expedition into dormancy.
- **Reproduction:** a second crew with a different model configuration reruns from the journal artifacts.
- **Participation:** participants and residents can add journal entries, suggest approaches, and review steps.

## 11. Milestones

| Weeks | Milestone | Exit criteria |
|---|---|---|
| 0–6 | Admissibility Engine standalone; gold-set evaluation; paper prototypes of homes; resident identity documents | Gold-set targets met or a clear plan to meet them; 100+ real questions submitted |
| 4–14 | Street, café, and homes multiplayer with chat; personal store and export | Acceptance criteria in §4.1–4.4 |
| 10–20 | Residents in-world; house retrieval | §4.5–4.6 criteria; red-team pass |
| 14–22 | Expeditions; journals; Question Night; Ledger v0 | One end-to-end expedition from question to V2 finding, even on a small problem |
| 22–26 | Closed alpha: 100 participants, then 300 | Measurement plan running (§12) |

## 12. Measurement and privacy

**What is measured:** visits, returns, aggregate venue presence, opt-in regulars, the "what changed" board's use, retrieval use, exports, question funnel metrics, Question Night attendance, resident mute and block rates, cost per participant, and fortnightly surveys and interviews.

**What is never measured:** the content of private objects, for analytics or anything else. No per-person dwell-time optimization. No reading of conversations for product analytics. Chat is retained only as long as moderation requires.

**Measuring "just being" without surveillance:** a visit counts as "just being" when it includes time in a venue or park and no Creation or Adventure action. That is computed from event types, never from content.

## 13. Cost model to validate

| Variable | Measured as |
|---|---|
| Resident compute per day | CU per resident per day, and per active participant |
| House queries | Queries per participant per day × CU per query |
| Admissibility | CU per decision, plus human minutes per escalated decision |
| Expeditions | CU per stage; CU per verified finding |
| Infrastructure | Servers, storage, bandwidth per participant |

**Working constraint:** AI cost per paying participant stays well below a third of the intended subscription price. If the alpha is more than three times over with no path down, the resident design changes before Phase 2.

## 14. Open technical questions

1. 2.5D or low-poly 3D? Does immersion measurably help the memory palace at this fidelity?
2. Git-backed stores or CRDTs from the start?
3. Turn-taking for residents in multi-party conversation: when should a resident stay quiet?
4. How should Lean statement review scale beyond a few expeditions?
5. What's the right proximity radius and falloff for text chat to feel like a room?
6. Can "regulars" be made fully private-by-design (computed on the participant's own device)?
