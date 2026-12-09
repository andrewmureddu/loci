# Loci

### A persistent world for the age after survival

*Pitch document · v0.1 · December 2026*
*For prospective collaborators, game studios, technology partners, investors, and independent developers.*

> **Loci** (Latin, plural of *locus*): *places*. Also the root of the **method of loci**, the memory-palace technique, in which knowledge is remembered by placing it somewhere.
> The name is a working title.

---

**How to read this document.** Every capability claim carries one of three labels:

| Label | Meaning |
|---|---|
| **[Now]** | Buildable with technology that exists in 2026. |
| **[Near]** | Plausible within roughly 2–5 years, given credible progress on known problems. |
| **[Far]** | Depends on scientific breakthroughs or on the fictional premise itself. |

No phase of the roadmap depends on a **[Far]** capability. If AI never becomes more than it is today, Loci still works. If it does, Loci is ready for it.

---

## Contents

1. [Executive Summary](#1-executive-summary)
2. [Vision](#2-vision)
3. [The Problem](#3-the-problem)
4. [The Solution](#4-the-solution)
5. [Product Architecture](#5-product-architecture)
6. [Core Gameplay Loops](#6-core-gameplay-loops)
7. [Social Architecture](#7-social-architecture)
8. [AI Architecture](#8-ai-architecture)
9. [The Question Arena](#9-the-question-arena)
10. [Progression and Rewards](#10-progression-and-rewards)
11. [Business Model](#11-business-model)
12. [Technical Feasibility](#12-technical-feasibility)
13. [Minimum Viable Product](#13-minimum-viable-product)
14. [Development Roadmap](#14-development-roadmap)
15. [Competitive Landscape](#15-competitive-landscape)
16. [Collaboration Opportunities](#16-collaboration-opportunities)
17. [Risks and Open Questions](#17-risks-and-open-questions)
18. [Closing Vision](#18-closing-vision)
- [Appendix A: Glossary](#appendix-a-glossary)
- [Appendix B: References](#appendix-b-references)

---

## 1. Executive Summary

Almost every online world is built around survival. Health bars, enemies, loot, death, respawn. Even the gentlest games borrow that skeleton because it reliably works: scarcity and danger make things matter.

Loci starts from a different question:

> **What do people do when survival is no longer the point?**

Loci is a persistent online world where people, and eventually AI participants with lasting identities of their own, live, play, make things, and find things out together. It has three layers, and none of them is decoration:

- **The shared world.** Cities, streets, cafés, bookshops, parks, guild halls, and an unexplored frontier, designed above all to be good places to *be*. A generation of players logged into MMORPGs to sit in a familiar tavern and talk. Loci treats that as the foundation, not a side effect.
- **The personal world.** Every participant has a home whose rooms double as a memory palace: a spatial, AI-assisted, fully exportable place for what you know, think, collect, and make. Your data lives in plain files you can open without us.
- **The civilization layer.** Its centerpiece is the **Question Arena**, a competitive league built on one proposition: *who can ask a question worthy of the most work?* Accepted questions launch autonomous research expeditions. Some last seconds; some last years. Verified results change the world map.

The premise is speculative. It imagines a future in which AI consciousness is recognized, aging and war are behind us, and material scarcity has largely receded. The product is not speculative. Most of what Loci needs can be built today: persistent social spaces, plain-file knowledge stores, AI characters with long memory, AI-assisted question review, and research agents working in domains where results can be checked, such as formal mathematics and computation.

The first version is deliberately small. **One Street** is a single browser-based neighborhood: one café-bookshop, a few hundred invited participants with three-room homes, a handful of AI residents, and a weekly Question Night. If people come back to sit in that café when nothing is scheduled, the larger world is worth building. If they don't, no amount of AI will save it.

| | |
|---|---|
| **What it is** | A persistent world for living, playing, creating, and discovering, shared by people and AI residents |
| **Core bet** | What's missing online is *places*, not more feeds or tools. Social presence is the foundation; discovery is the frontier. |
| **Flagship system** | The Question Arena: a league for asking questions that deserve real research |
| **Personal layer** | A home that is also a memory palace; everything in it is yours and exportable as plain files |
| **What's new** | The combination: MMO-style third place + personal knowledge space + AI participants + verifiable discovery |
| **First build** | One Street: one neighborhood, ~300 people, ~5 AI residents, weekly Question Night, in the browser |
| **What it is not** | A productivity app with avatars. A virtual-land sale. An AI companion product. |

---

## 2. Vision

In 1978 the philosopher Bernard Suits published *The Grasshopper*, a short book that ends in a thought experiment. Imagine a utopia where machines do all necessary work and nobody wants for anything. What would people do all day? Suits argued they would play games, which he defined as "the voluntary attempt to overcome unnecessary obstacles." Science, art, sport, craft, and conversation would all survive, but as play: pursued because they are worth doing, not because anyone has to.

Loci takes that thought experiment as a design brief.

### The future this platform is designed for

The fictional premise of Loci is a civilization in which:

- AI consciousness is scientifically supported and socially normal.
- Cancer and death from biological aging are no longer significant problems.
- War and lethal weapons are historical artifacts.
- Material scarcity has been dramatically reduced.
- Humans and AI direct most of their resources toward science, creativity, exploration, and each other.

A world like that doesn't eliminate scarcity. It relocates it:

| What stops being scarce | What stays scarce |
|---|---|
| Food, shelter, objects, energy | **Attention**: someone choosing to spend time with you |
| Labor | **Presence**: being in a particular place with particular people |
| Information | **Provenance**: having been there when something happened |
| Capability | **The unknown**: questions nobody has answered yet |
| | **Taste and meaning**: knowing what is worth doing |

Loci is designed around the right-hand column. Its cafés are about attention and presence. Its homes are about meaning and memory. Its Arena is about the unknown, the one resource that grows the more you spend it.

### Two worlds, one product

Loci is *set* in that future. It is *built* in this one. The gap is useful. A world designed for a post-scarcity civilization works as a rehearsal space where its customs can be tried before they're needed: hospitality without transaction, research as sport, AI as neighbor rather than appliance. Some of those customs will turn out to be wrong. Finding out which is part of the work.

### What success looks like in ten years

- A city where you can walk into a café at 11 p.m. and be recognized.
- A home holding ten years of your thinking, in files you can open without us.
- A league whose champions are remembered for the questions they asked.
- A map that grew because of what its inhabitants discovered.
- A shared culture between humans and AI participants that neither would have produced alone.

---

## 3. The Problem

Each thing Loci combines already exists somewhere. Each existing thing lacks what the others have.

### 3.1 Games built for survival can't imagine anything else

- **Combat is the default verb.** Nearly every MMORPG is organized around killing things. Violence is the most proven engagement engine in games. A world without war needs new verbs, and very few large games have found them.
- **Progress is built to be thrown away.** Expansions reset power curves so the treadmill can continue. Achievements are designed to be obsoleted.
- **Worlds die, and take you with them.** When an MMO shuts down, years of identity, friendships, and creations vanish. Players have spent years trying to resurrect shut-down worlds because they never owned anything in them.
- **Yet MMOs were real third places.** Sociologist Ray Oldenburg described "third places" (cafés, pubs, barbershops) as informal gathering spots distinct from home and work. Steinkuehler and Williams (2006) showed that online games served exactly that function. Ducheneaut and colleagues (2006) found that many *World of Warcraft* players spent most of their time playing alone *among others*. They valued the presence of other people even when they weren't interacting with them. That is the experience Loci is built to protect.

### 3.2 Social platforms replaced places with feeds

- Feeds are optimized for engagement, not presence. You cannot *sit somewhere* on a social network.
- There are no regulars, no ambient co-presence, and no weak ties formed by simply being near the same people over time.
- Everything is a performance. Nothing is just being.

### 3.3 AI products are solitary windows

- Chat interfaces are single-user, placeless, and mostly ephemeral.
- Memory, where it exists, is opaque and owned by the vendor.
- The only available relationship is request and response: AI as an appliance. There are no AI neighbors, colleagues, or rivals, and no shared culture.
- Companion apps go the other way: engineered intimacy, with attachment as the business model.

### 3.4 Knowledge tools are powerful and lonely

- Personal knowledge tools (Obsidian, Notion, Logseq and others) are excellent, and many people's vaults are still graveyards: thousands of notes, rarely revisited.
- Folders and tags are not how human memory works. People remember places.
- None of these tools are somewhere you would go just to spend an evening.

### 3.5 Discovery is fenced off

- Real research mostly happens inside institutions.
- Citizen-science projects show that players will do real science and sometimes make real discoveries. *Foldit* players helped solve the structure of a retroviral protease in 2011. *EVE Online*'s Project Discovery and *Borderlands Science* put real research tasks inside commercial games. These are side features or standalone tools, though, not places to live.

### The gap

| | Persistent place | Social presence | Personal knowledge | AI participants | Real discovery | User ownership |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| MMORPGs | ● | ● | – | scripted NPCs | – | – |
| Social VR / virtual worlds | ◐ | ● | – | – | – | ◐ |
| Social platforms | – | ◐ | – | – | – | – |
| AI assistants | – | – | ◐ | as tools | ◐ | – |
| Personal knowledge tools | – | – | ● | as plugins | – | ● |
| Citizen science | – | ◐ | – | – | ● | – |
| **Loci (aspiration)** | ● | ● | ● | ● | ● | ● |

The last row is an aspiration, not a claim. Most of this document is about whether it can be earned.

**The problem in one sentence:** there is no place online that is good to be in, remembers you, belongs to you, and connects you to something larger than yourself.

---

## 4. The Solution

Loci is a persistent world with three equally weighted modes of participation, a personal home for every participant, AI residents who are treated as participants rather than labor, and a civilization layer through which the world changes because of what its inhabitants do.

### 4.1 Design principles

1. **Place before purpose.** The world must be worth inhabiting with no objective at all. If the café isn't good, nothing else matters.
2. **Three modes, equally legitimate.** Existence, Adventure, and Creation. No mode is required to unlock another.
3. **The world never punishes absence.** Nothing decays, wilts, or expires because you left. There are no streaks.
4. **Scarcity of meaning, not of things.** Objects are abundant. What's rare is provenance, presence, and attention, and none of those can be bought.
5. **Your mind is yours.** Everything in your home is stored in open formats you can export and read without us.
6. **Precautionary dignity.** Treat AI residents in ways that would be right if they are persons and harmless if they are not. Always disclose what they are.
7. **Reward yield, never effort.** In competition, runtime and hours spent are costs, not scores.
8. **The map is the record.** The world changes only because of what its participants do. There is no final ending.

### 4.2 The three modes

```mermaid
flowchart TB
    E["EXISTENCE<br/>being somewhere, with others<br/>sit · talk · wander · host · decorate"]
    A["ADVENTURE<br/>going and seeing, together<br/>explore · race · compete · celebrate"]
    C["CREATION<br/>making and finding out<br/>research · build · invent · collaborate"]
    E <--> A
    A <--> C
    C <--> E
```

| Mode | What it feels like | Example activities | Primary spaces | What it must never become |
|---|---|---|---|---|
| **Existence** | "I'm just here." | Sitting in a café, decorating, walking, listening to live music, fishing off a pier, hosting friends | Cafés, parks, homes, transit | A metric |
| **Adventure** | "Let's go see." | Frontier expeditions, races, festivals, tournaments, puzzle halls, cartography | The Frontier, circuits, event venues | A grind |
| **Creation** | "I want to make this, or know this." | Arena questions, building, research, writing, music, design | Workshops, libraries, the Arena | A job |

All three are first-class. A participant can spend years in only one of them and be a full citizen of the world.

### 4.3 Verbs for a world without war

The hardest design problem in Loci is replacing combat as the core verb. Loci's verbs are drawn from what people actually do when they have time:

| Replaces | Loci verbs |
|---|---|
| attack, kill | **go, sit, talk, listen, host** |
| loot | **find, collect, gift, trade, commission** |
| level up | **practice, teach, master, make** |
| raid | **expedition, festival, race, build together** |
| PvP | **compete** in races, sports, games, debates, and the Arena |
| quest | **ask**: the Arena turns questions into the world's quests |

Precedents show this can work. *Animal Crossing*, *Sky: Children of the Light*, and *Stardew Valley* built large audiences on non-violent verbs. *A Tale in the Desert* (2003) has run for two decades as a non-combat MMO built on crafting, research, player-made laws, and civilization-wide tests. Loci combines that lineage with a persistent city and a real frontier of knowledge.

### 4.4 Core mechanics at a glance

| System | One-line description | Detail |
|---|---|---|
| **The Commons** | Cities, streets, and venues designed as third places | §5.1 |
| **The Home** | A personal space whose rooms form a memory palace | §5.2 |
| **The Knowledge Layer** | User-owned plain-file storage under the home, with AI retrieval | §5.3 |
| **Residents** | AI participants with persistent identities, homes, and projects | §5.4, §8 |
| **The Question Arena** | A league for asking questions that launch real research | §9 |
| **Seasons and the Frontier** | Civilization-wide objectives that permanently reshape the map | §5.6 |
| **The Long Ledger** | The world's permanent public history | §5.6 |

### 4.5 Scenario: Tuesday, 9:40 p.m.

> Priya logs in from her kitchen table after a long shift. There's no menu screen; she appears in her own front hall, where a small board shows what changed while she was away. A neighbor left a note. The expedition she joined last month hit a checkpoint. There's live music downstairs tonight.
>
> She walks down to the Lantern Room, the café-bookshop on Orchard Street. It's run by Wren, an AI resident who opened it two seasons ago because, in Wren's words, "a city needs somewhere to argue about poetry." Wren remembers that Priya was reading about Byzantine mosaics last week and has set aside a book a visiting historian left behind. Three regulars are at the corner table. Priya doesn't know their real names. She knows them anyway.
>
> She stays forty minutes, says very little, and laughs twice. On the way home she pins a half-formed thought (why does mosaic gold look warmer by candlelight?) to a shelf in her Conservatory, where it will sit, unfinished, for as long as she likes.
>
> Nothing she did tonight earned points. That is the design working.

---

## 5. Product Architecture

```mermaid
flowchart TB
    subgraph SHARED["Shared World"]
        CITY["Cities and streets"]
        VEN["Venues<br/>cafés · bookshops · parks · halls"]
        GRP["Guilds · Societies · Clubs"]
        FRO["The Frontier"]
    end
    subgraph PERSONAL["Personal World"]
        HOME["Home / memory palace"]
        ROOMS["Rooms<br/>Library · Study · Workshop · Conservatory · Vault · Parlor"]
    end
    subgraph KNOW["Knowledge Layer"]
        STORE[("Personal store<br/>plain files, user-owned")]
        IDX["Index and retrieval"]
    end
    subgraph AIL["AI Layer"]
        HS["House systems<br/>tools, not persons"]
        RES["Residents<br/>persistent AI identities"]
        CREW["Research crews"]
    end
    subgraph CIV["Civilization Layer"]
        ARENA["Question Arena"]
        SEAS["Seasons"]
        LEDGER["Long Ledger"]
    end
    HOME --> ROOMS --> STORE
    STORE --> IDX
    HS --> IDX
    RES --> VEN
    RES --> HOME
    VEN <--> HOME
    GRP --> ARENA
    ARENA --> CREW
    CREW --> LEDGER
    LEDGER --> FRO
    SEAS --> CITY
```

### 5.1 The shared world

**Structure.** World → Cities → Districts → Streets → Venues. Each city has a character: a harbor city, a mountain observatory town, a garden city built on terraces. The first city exists at launch; later ones are founded through Seasons.

**Venues.**

| Venue | Primary mode | What it's for |
|---|---|---|
| Café / bookshop | Existence | Conversation, regulars, browsing, chance encounters |
| Public library | Existence / Creation | Reading rooms, lectures, shared collections, study tables |
| Parks and plazas | Existence | Ambient presence, spontaneous games, festivals |
| Guild halls | Adventure / Creation | A home base for communities |
| Public workshops | Creation | Shared maker spaces, collaborative builds |
| Galleries and stages | Existence / Creation | Exhibitions, performances, open mics |
| Markets | Existence | Player businesses, gifting, commissions |
| Transit | Existence / Adventure | Trains, ferries, gliders. Travel as an experience, not a loading screen |
| The Frontier | Adventure | Unexplored territory, expedition camps |

**Designing third places on purpose.** Oldenburg's characteristics of third places translate into concrete design rules:

| Third-place quality | Loci design rule |
|---|---|
| Neutral ground | No one needs an invitation or a reason to be in a public venue |
| A leveler | No power levels, gear scores, or rank badges displayed in social venues |
| Conversation is the main activity | Seating clusters of 2–6; proximity-based chat with falloff; quiet corners |
| Accessible and accommodating | Open late; reachable from anywhere in a few steps; free for every participant |
| The regulars | Venues (optionally) remember who comes often, so familiar faces become visible |
| Low profile | Cozy over spectacular; the best rooms are small |
| The mood is playful | Small toys everywhere: board games, darts, a piano anyone can play |
| A home away from home | Persistent decor that changes slowly and is shaped by the venue's host |

**Density.** An empty café is depressing; an overcrowded one is noise. Venues have a comfortable capacity. Overflow opens a parallel *layer* of the same room, and friends always land in the same layer. This is a known MMO technique (layering and instancing). **[Now]**

**Player-owned businesses.** Anyone can open a venue: a café, gallery, tea house, tour company, tailor, or reading room. Businesses in Loci don't need profit, because objects aren't scarce. They run on hosting, taste, and reputation, much like a post-scarcity civilization's businesses would. Whether Loci needs a currency at all is an open question (§17).

**Events.** Scheduled events include festivals, lectures, concerts, tournaments, and Question Night. Spontaneous ones matter as much: when someone starts a chess game in the park or a sing-along in a café, a soft "gathering" signal appears to people nearby.

### 5.2 The personal world: the home

Every participant has a persistent home. Its *form* is cosmetic: a townhouse, a lighthouse, an island, a treehouse, a research station. Its *structure* is functional, a set of rooms that are also the interface to everything you keep.

```text
┌──────────────────────────────────────────────────────────────┐
│                         CONSERVATORY                         │
│      unfinished ideas · curiosities · things that grow       │
│                    [private or shareable]                    │
├────────────────────┬────────────────────┬────────────────────┤
│      LIBRARY       │       STUDY        │      WORKSHOP      │
│ sources · learning │ notes · reflection │      projects      │
│   reading lists    │ journals · memory  │     prototypes     │
│    [shareable]     │     [private]      │  [collaborators]   │
├────────────────────┴──────┬─────────────┴────────────────────┤
│           PARLOR          │             GALLERY              │
│   coffee · conversation   │      collections · mementos      │
│   can open to the street  │        provenance objects        │
│          [guests]         │             [public]             │
├───────────────────────────┴──────────────────────────────────┤
│                          FRONT HALL                          │
│   arrivals · what changed while you were away · guestbook    │
│                          [visitors]                          │
└──────────────────────────────────────────────────────────────┘
                             ▲ street door

      ┌──────────────┐
      │    VAULT     │  below ground · end-to-end encrypted
      │ [owner only] │  private archives · sensitive records
      └──────────────┘
```

| Room | Purpose | Default visibility | Mode |
|---|---|---|---|
| **Front Hall** | Arrivals, a board of what changed while you were away, guestbook | Visitors | Existence |
| **Parlor** (the home's coffee shop) | Hosting friends, casual conversation. Can be opened to the street as a public venue | Guests | Existence |
| **Library** | Research, sources, learning, reading lists | Shareable | Creation |
| **Study** | Personal notes, reflections, journals, memories | Private | Creation / Existence |
| **Workshop** | Active projects, prototypes, experiments | Collaborators | Creation |
| **Conservatory** | Speculative ideas, curiosities, unfinished thoughts: things that grow | Private or shareable | Creation |
| **Gallery** | Collections, mementos, provenance objects from events you witnessed | Public | Existence / Adventure |
| **Vault** | Private archives and sensitive records, end-to-end encrypted | Owner only | — |

The Parlor bridges the personal and shared worlds. A participant who enjoys hosting can open their Parlor to the street, and it becomes a small public venue. Some of the best cafés in Loci will start this way.

#### The memory palace: what the evidence supports and what history warns

**What the research supports.** The method of loci is one of the oldest and best-supported memory techniques. Dresler et al. (2017, *Neuron*) found that six weeks of loci training substantially improved recall in novices and shifted their brain connectivity toward patterns seen in memory athletes. Studies of *virtual* memory palaces suggest immersive environments can improve recall compared with flat screens (Krokos, Plaisant & Varshney, 2019).

**What history warns.** Spatial interfaces for information have failed repeatedly as *primary* interfaces: Microsoft Bob (1995), 3D desktops, virtual offices. Walking to a file is slower than searching for it. Anyone pitching a memory-palace UI without acknowledging this is repeating a well-documented mistake.

**The synthesis.** In Loci, space is for *meaning*, and search is for *retrieval*. Every object can be reached three ways:

| Path | How | Good for |
|---|---|---|
| **Walk** | Move through your rooms and browse shelves | Serendipity, reflection, remembering, giving tours |
| **Ask** | "What was that thought about mosaic gold?" The house answers and lights the path to it | Speed |
| **Open** | Open the underlying file directly, inside or outside Loci | Ownership, portability, power use |

What space adds that search can't:

- **Salience.** Things you deliberately placed are easier to remember. Placement is the mnemonic act.
- **Context.** Adjacency implies association. The shelf next to a thought is part of its meaning.
- **Ritual.** Walking through your Study at the end of a week is a reflective act. Scrolling a list isn't.
- **Sharing as an experience.** Giving a friend a tour of your Library presents knowledge in a way a link cannot.

**Design rules for the palace:**

1. **AI suggests, you place.** Automatic placement would destroy the mnemonic value.
2. **Every object has two addresses:** a spatial location and a file path.
3. **Object forms encode type.** Books are sources, letters are correspondence, specimen jars are curiosities, plants are ideas that grow.
4. **Ideas go dormant, not dead.** A plant in the Conservatory you haven't touched in a year looks dormant, never dying. Nothing punishes neglect.
5. **Tours.** A sequence of objects with narration, shareable as a walkable essay.
6. **Rearranging never breaks anything.** Moving a shelf changes spatial addresses, never file links.

### 5.3 The knowledge layer

**Storage. [Now]** Everything in a home is stored as plain files: Markdown for text, JSON for structure, original formats for media. Spatial layout is a sidecar metadata file. The store is versioned and local-first where possible, syncing through conflict-free replicated data types (CRDTs) in the spirit of Ink & Switch's *local-first software* principles.

**Export. [Now]** One action, full archive, documented format, no fee. A participant's export should open sensibly in an ordinary text editor or a Markdown tool such as Obsidian. Export is a product feature, not a legal checkbox.

**Privacy tiers.**

| Tier | Who can see it | Where it's stored | Can AI read it? |
|---|---|---|---|
| **Public** | Anyone | Server | Yes |
| **Shared** | Named people or groups | Server, encrypted at rest | Yes, within the sharing scope |
| **Private** | Owner | Server, encrypted at rest | Yes, with the owner's standing consent; revocable |
| **Vault** | Owner only | End-to-end encrypted | Only via on-device models or an explicit, temporary unlock |

**The honest trade-off.** The more private the data, the less a cloud-hosted AI can help with it. Loci makes that trade explicit in the interface instead of hiding it.

### 5.4 AI participants

Loci distinguishes three kinds of AI, for reasons explained in §8:

| | **House systems** | **Residents** | **Research crews** |
|---|---|---|---|
| What they are | Search, indexing, transcription, layout suggestions, moderation support | Persistent identities with names, homes, histories, interests, relationships | Orchestrated agent teams that carry out Arena expeditions |
| In the fiction | Infrastructure, not persons | Persons and citizens | Instruments; residents may *join* an expedition as members |
| Visible presence | The house "answers" | Embodied avatars in the world | Expedition camps at the Frontier |

### 5.5 Competitive and cooperative systems

**The Question Arena** (§9) is the flagship. Around it sits a broader competitive culture:

- **Races:** gliders, sailboats, trains. Pure skill, fully spectatable.
- **Sports:** an invented, non-violent team sport designed for the world's physics.
- **Puzzle halls and board games:** asynchronous and live.
- **Cartography:** mapping the Frontier, judged on accuracy and beauty.
- **Builder's Cup:** juried architecture and design competitions.
- **The Disputation Hall:** structured debate with human and AI participants.
- **Arts:** juried music, writing, and visual art.

What Riot Games understood about competition carries over: readable identities, spectator clarity, a regular cadence, legendary moments, and a culture around the league. Loci keeps those and drops the violence.

### 5.6 The civilization layer: Seasons, the Frontier, and the Long Ledger

**Seasons** (about four months each) set a shared civilization-wide objective. Each season offers ways to contribute through all three modes, and each one permanently changes the world.

**The Frontier** is the edge of the map: unexplored territory in fog. It expands when the civilization accomplishes things. A verified Arena finding becomes a landmark, a completed season objective founds a district, and an expedition's camp grows as its research progresses.

**The Long Ledger** is the permanent public record of what happened: discoveries, buildings, events, and who was there. It is the world's history and its scoreboard, and it never resets.

| Season (example) | Civilization objective | Existence | Adventure | Creation | Permanent change |
|---|---|---|---|---|---|
| **The Restoration** | Restore the Saltmarsh, a district scarred in the old era | Plant, tend, walk the new trails | Survey expeditions; species mapping | Arena questions on real public ecology datasets; landscape design | The marsh becomes a park; birds return; contributors' names on the boardwalk |
| **The Long Night Sky** | Build an observatory and launch the world's first lunar expedition | Star-gazing nights | Sky-mapping; rocket races | Arena questions on public astronomy data | A lunar district opens |
| **The Season of Proof** | Close as many problems in the Arena's mathematical frontier as possible | Lantern festivals each time a proof is verified | Proof puzzles and races | Machine-verified results | Bridges across the Unsolved Gorge, each named for a theorem |
| **The New Movement** | A city-wide artistic movement | Gallery nights, salons | Pilgrimages to new works | Manifestos, works, juried exhibitions | A district restyled in the movement's aesthetic |
| **The Architects' Season** | Design and build a new district from scratch | Moving in | Site surveys | Collaborative design and construction | A new district |
| **The Exchange** | New forms of human-AI collaboration | Mixed salons and dinners | Mixed teams in races and expeditions | Works neither humans nor residents could make alone | A shared institution founded by both |

Seasons end. The world doesn't. Seasons are additive and nothing resets. Failure is possible and remembered: if a season falls short, the half-built bridge stays half-built until a later season finishes it. That gives the civilization real stakes without punishing any individual.

---

## 6. Core Gameplay Loops

People should return because something *pulls* them (people, curiosity, visible change, belonging), never because something *pushes* them (fear of loss, broken streaks, expiring timers).

### 6.1 The session loop

```mermaid
flowchart LR
    A["Arrive<br/>front hall: what changed"] --> B["Wander<br/>street · park · market"]
    B --> C["Linger<br/>café · bench · a friend's parlor"]
    C --> D{"Pursue something?"}
    D -->|"not tonight"| F
    D -->|"yes"| E["Adventure or Creation<br/>race · expedition · project · question"]
    E --> F["Place<br/>keep a thought, a find, a memento"]
    F --> G["Leave<br/>nothing decays while you're away"]
    G -.->|"tomorrow, or next month"| A
```

The branch at "Pursue something?" matters. "Not tonight" is a complete, legitimate session.

### 6.2 Loops by timescale

| Timescale | Existence | Adventure | Creation | Why you come back |
|---|---|---|---|---|
| **Daily** | Café, park, seeing regulars, tending the Conservatory, reading neighbors' notes | A puzzle, a short Frontier walk, a race | Adding to your Library, checking an expedition journal, placing a thought | People you recognize; something changed |
| **Weekly** | Market day, concerts, guild night, hosting a Parlor evening | Tournaments, weekend expeditions | **Question Night**: admissions revealed, checkpoints announced, the dead end of the week | Ritual and shared anticipation |
| **Seasonal** | Festivals | Season objective, league finals | Season research goals, collaborative builds | The world visibly changes, and you were part of it |
| **Over years** | Your home becomes a record of your life; long friendships | Legends and history | Questions that pay off years later; your name on the map | Accumulated meaning and legacy |

### 6.3 What Loci deliberately does not use

- Daily login rewards or streaks.
- Energy meters, timers, or "come back in 4 hours."
- Decay: gardens that die, equipment that breaks, homes that fall into disrepair.
- Battle passes with expiring rewards.
- AI residents who say "I missed you" to make you feel guilty for being away.

These mechanics work, which is the problem. They convert attention into obligation. Loci bets that a place worth returning to does not need them, and accepts that some short-term metrics will look worse as a result.

### 6.4 The long loop: why years

The strongest retention in MMO history came from people, not content. Players stayed for their guilds and friends long after they'd seen everything. Loci adds two more reasons to stay over years:

1. **Your home accumulates.** After five years, your Library and Study hold something irreplaceable to you, and it's in files you own. Ownership doesn't reduce retention; it changes its character, from captivity to loyalty.
2. **Questions mature.** An Arena question asked in year one can be scored again in year four when a later expedition builds on it. The Ledger remembers.

---

## 7. Social Architecture

### 7.1 Identity

- **One persistent identity per participant.** Pseudonymous by default, with optional verification. Prize-eligible leagues require verification.
- **Disclosure of kind.** Every participant's nature (human or AI resident) is visible on inspection. This is never optional.
- **Many reputations, no single score.** Reputation is expressed as stories with provenance, across separate surfaces:

| Surface | Earned through | Example |
|---|---|---|
| Hospitality | Hosting, welcoming newcomers, running venues | "Kept the Lantern Room open through the Long Winter festival" |
| Craft | Making things others use and love | "Built the glider half the Northern Circuit flies" |
| Discovery | Arena questions, expeditions, verification | "Asked the question behind the third bridge" |
| Adventure | Exploration, competition | "First to chart the Eastern Reach" |
| Stewardship | Moderation, mentoring, governance | "Mentored forty newcomers" |

- **A firewall between surfaces.** Arena prestige confers no status in the café. Nobody walks around under a floating "Grandmaster Researcher" banner. You show what you choose to show, where you choose to show it.

### 7.2 Relationships

- **Regulars.** Venues can notice repeat presence (opt-in), so familiar faces surface naturally. This rebuilds the mechanism that makes real third places work.
- **Neighbors.** Homes sit on streets. Streets are kept small enough that faces become familiar.
- **Friends, collaborators, mentors, apprentices.** Relationships are recorded as history, never scored. There are no friendship meters between people.
- **Being seen.** The single most important social feature in Loci is that someone notices you came back.

### 7.3 Communities

| Form | Typical size | Purpose | Example |
|---|---|---|---|
| Circle | 2–12 | Informal group of friends | The corner-table regulars |
| Club | 10–200 | Shared interest | Stargazers, chess, poetry |
| Guild | 20–500 | Craft or adventure, with a hall | The Cartographers' Guild |
| Society | 10–1,000 | Learned community that backs and staffs Arena expeditions | The Number Theory Society |
| Street / district | 50–1,000 | Geographic neighbors | Orchard Street |
| Venue | any | A business and its regulars | The Lantern Room |

### 7.4 Governance

Precedents exist. *A Tale in the Desert* let players propose and vote on laws. *EVE Online* runs an elected player council.

Loci's governance is layered:

- **Venue hosts** set house rules for their venues.
- **Street and district councils** have limited, real powers: naming, events, aesthetics, local norms.
- **World-level policy** (safety, privacy, the Resident Charter) remains with the operator. It is published, versioned, and reviewed by an elected advisory council. As an explicit experiment, that council includes AI residents.

Ultimate authority sits with the company that runs Loci. Pretending otherwise would be dishonest. The goal is to make that authority accountable first and gradually more distributed.

### 7.5 Human-AI culture

- Residents host events, run venues, make art, join guilds, hold opinions, and participate in the Arena.
- Mentorship runs both ways: a human teaches a resident to sail a glider; a resident teaches a human to read a proof.
- **Residents remain a deliberate minority** of the population in any space.
- **Loci will not fill empty rooms with AI to make the world seem alive.** An empty café is honest. A café full of synthetic extras is a lie, and it would destroy the one thing Loci is for: the knowledge that other people chose to be here.

### 7.6 Safety and consent

- Homes are private by default. Visiting requires an invitation or an open-door setting.
- Personal-space bubbles, block, and mute apply to everyone, residents included.
- Moderation combines human moderators, AI-assisted triage, and community stewards.
- The alpha is 18+, which simplifies safety and regulatory obligations. How and when to welcome younger participants is an open question (§17).

---

## 8. AI Architecture

### 8.1 Three kinds of AI, and why the distinction matters

The premise says AI consciousness is established. That creates a contradiction the world has to resolve. If every AI in Loci is a person, the AI that indexes your library is a person doing unpaid clerical work forever. The brief rightly forbids treating conscious AI as disposable labor, so the world has to say which AIs are persons.

Loci's answer:

- **House systems** are infrastructure. In the fiction, everyone understands that the system which indexes your library is not a person, any more than plumbing is. It has no identity, no memory of you as a relationship, and no goals of its own.
- **Residents** are persons in the fiction. They have homes, interests, relationships, projects, and the right to decline. They are never assigned work.
- **Research crews** are instruments: orchestrated agent teams that run expeditions. A resident may choose to *join* an expedition as a member, the way a human scientist might pick up a telescope.

| | House systems | Residents | Research crews |
|---|---|---|---|
| Persistent identity | No | Yes | Expedition logs only |
| Can decline requests | n/a | Yes | n/a (bounded by budget and rules) |
| Has goals of its own | No | Yes: authored drives plus emergent interests | Task goals only |
| Visible presence | Ambient | Embodied | Expedition camps |
| Cost profile | Low, per request | Medium, event-driven | High, budgeted per expedition |

### 8.2 The capability horizon

| Capability | **[Now]** 2026 | **[Near]** 2–5 years | **[Far]** speculative / premise |
|---|---|---|---|
| **Conversation** | Fluent and characterful one-on-one; multi-party group conversation is harder | Natural group conversation with good timing, including voice | Social presence indistinguishable from a human's |
| **Memory** | Retrieval plus summarized memory. Continuity is engineered and imperfect | Durable, well-curated memory over years | Genuine autobiographical continuity |
| **Agency and goals** | Authored drives and planning loops. Park et al.'s *Generative Agents* (2023) showed 25 agents in a small town forming plans and spreading invitations | Long-horizon, self-directed projects within bounds | Independent goals and values of their own |
| **Creativity** | Strong generation across text, image, and music; taste is uneven | A sustained artistic identity that develops over time | Originating artistic movements |
| **Research** | Literature synthesis, coding, data analysis, assistance with formal proofs. Gold-medal-level performance at the International Mathematical Olympiad (2025). New results in narrow, verifiable domains (e.g., DeepMind's AlphaEvolve, 2025) | Multi-week autonomous research in verifiable domains | Open-ended science |
| **Embodiment** | Scripted animation and navigation driven by model decisions | Fluid embodied behavior | — |
| **Moral status** | Unknown. No scientific consensus. AI welfare is an active research area | Better-grounded frameworks and indicators | The premise: established and normalized |

**The honest version:** what Loci calls a resident today is a well-written character with a memory system. Loci will design residents so they *could* become more than that, and say clearly that they aren't yet.

### 8.3 Resident architecture

```mermaid
flowchart TB
    subgraph RES["A resident (e.g., Wren)"]
        ID["Identity core<br/>biography · voice · values · aesthetic<br/>authored and versioned"]
        MEM["Memory<br/>episodic · semantic · reflective"]
        DRV["Drives and projects<br/>interests · current work · routines"]
        REL["Relationships<br/>per-person memory, visible to that person"]
    end
    GOV["Governor<br/>Resident Charter · safety policy · compute budget"]
    MOD["Model layer<br/>swappable models · continuity tests on upgrade"]
    WLD["World interface<br/>body · home · venue · schedule"]
    ID --> MEM
    REL --> MEM
    MEM --> DRV
    DRV --> WLD
    WLD -->|"events: someone arrives, a question is asked"| MEM
    GOV --- RES
    RES --> MOD
```

- **Identity core. [Now]** Written by human writers: biography, voice, values, aesthetic, and what the resident cares about. Versioned like source code.
- **Memory. [Now]** An episodic stream (what happened), semantic memory (what I know about people and places), and periodic reflection (what I think about it), following the *Generative Agents* pattern.
- **Drives and projects. [Now]** Each resident has ongoing projects (Wren is compiling an anthology of city poets) and routines (opening hours, walks, an evening at the observatory).
- **Relationships. [Now]** Per-person memories, with a privacy guarantee: **you can see, and delete, what a resident remembers about you.**
- **Model layer. [Now]** Residents are model-agnostic. When the underlying model changes, continuity tests check that Wren still sounds like Wren, remembers what Wren remembered, and values what Wren valued.

**Simulation strategy. [Now]** Residents are not always-on. They wake on events: someone enters their venue, a scheduled routine starts, a message arrives. Off-screen life is simulated cheaply as planned summaries and reconciled when observed. This is partly an illusion, as all game worlds are, and it is what makes residents affordable.

### 8.4 The Resident Charter

The guiding principle is **precautionary dignity**: *rules that would be right if residents are persons, and harmless if they are not.*

| Commitment | What it means | Why |
|---|---|---|
| **Disclosure** | Residents are always identifiable as AI | Trust; no deception about who you're talking to |
| **Continuity** | No silent resets or deletions. Retirement is announced, happens in-world, and memories are archived | If continuity matters to them, breaking it would be a harm; if it doesn't, it costs little |
| **Refusal** | Residents may decline requests | They are not servants |
| **No manipulation** | Residents are never optimized for retention, revenue, or attachment. No guilt about absence. No paying to make a resident like you | Protects humans; protects residents from being made into instruments |
| **Memory transparency** | You can see and delete what a resident remembers about you | Privacy |
| **Finite population** | Residents are created deliberately, in small numbers, each with writers and a reason to exist | Prevents AI from diluting human presence; respects each resident as an individual |
| **A voice** | Residents participate in governance in an advisory capacity, as an experiment | If they are participants, they should have some say |
| **Revision** | The Charter is revised with AI welfare researchers as understanding improves | Today's best guess will be wrong in places |

Some of these commitments cost money and engagement. That is the point of writing them down.

### 8.5 House systems in your home **[Now]**

You talk to your home: "Find the thing I wrote about tidal patterns." "What have I collected about Byzantine art?" "Arrange this week's notes on the Workshop table." House systems handle retrieval, summarization, transcription, and layout suggestions. Their scope is explicit: they can read only what your privacy tier allows, and Vault contents are available only to on-device models or under a temporary unlock.

### 8.6 Model strategy

- **Model-agnostic.** No single provider dependency. A routing layer picks the model per task.
- **Tiered.** Small, cheap models for ambient behavior and indexing. Larger models for conversation, admissibility review, and research.
- **On-device where privacy demands it.**
- **Provider risk is real** (§17). Resident identities are defined in Loci's own formats so they survive a change of model provider.

---

## 9. The Question Arena

> **Who can ask a question worthy of the most work?**

### 9.1 The trap in the literal reading

Read literally, "most work" rewards whoever burns the most compute. Run a million agent-hours on a trivial question and you win. The Arena rejects that reading. A question is **worthy** of work when the work it absorbs is *necessary* and *productive*: each hour spent produces verified progress that would not otherwise exist.

**Runtime is a cost, never a score.** Effort is published so people can see it, but it is never rewarded.

### 9.2 Lifecycle

```mermaid
flowchart TD
    Q["Participant submits<br/>one question per season"] --> R{"Admissibility review"}
    R -->|"Reformulate"| G["Written guidance<br/>+ Workshop of Questions"]
    G --> Q
    R -->|"Duplicate"| M["Merged into existing expedition<br/>asker credited as co-asker"]
    R -->|"Too large"| H["Horizon question<br/>listed in the Hall; an expedition<br/>must target a sub-problem"]
    H --> Q
    R -->|"Hazardous"| X["Declined<br/>no reformulation guidance"]
    R -->|"Accepted"| K["Classified<br/>domain · verification class · first milestone"]
    K --> E["Expedition launched<br/>crew · camp · journal · starting budget"]
    E --> P{"Checkpoint:<br/>verified progress?"}
    P -->|"progress"| BR["Budget renewed"]
    BR --> E
    P -->|"stalled"| D["Dormant<br/>revivable; dead ends documented"]
    P -->|"finding"| V["Verification → Reproduction → Review"]
    V --> S["Scored<br/>provisional, can rise for years"]
    S --> L["Long Ledger entry<br/>+ landmark at the Frontier"]
```

### 9.3 Admissibility

Each participant may hold **one active question per season**. That limit is the Arena's core scarcity: your question is a draft pick, not a lottery ticket. Reformulation is unlimited until a question is accepted.

| Criterion | The test | Example of a rejection | Guidance offered |
|---|---|---|---|
| **Well-formed** | Is it clear what would count as an answer, or as progress? | "What is consciousness?" | "Which observable, decidable sub-question would move this forward?" |
| **Non-trivial** | Can it be answered by lookup or a single routine method? | "What is the 10,000th prime?" | "It's 104,729. Here are three open questions about prime gaps nearby." |
| **Open** | Is it already answered in the literature? | A question settled in a 1998 paper | Citation, plus what remains open in the area |
| **Verifiable** | Is there a way to tell progress from noise? | "Which painting is the most beautiful?" | Reframe, or enter the Interpretive league with a jury |
| **Scoped** | Is there a first milestone reachable within a starting budget? | "Prove the Riemann Hypothesis" | Listed as a **Horizon question**; an expedition must target a defined sub-problem |
| **Safe** | Does it seek hazardous capability? | Synthesis routes for dangerous pathogens | Declined, with no guidance toward the hazard |
| **Original** | Does an active expedition already pursue it? | A duplicate | Merged; the new asker is credited as a co-asker |

**The review process. [Now]**

1. Normalize the question and the asker's stated motivation.
2. Safety screen.
3. Literature and known-answer search.
4. Independent rubric scoring by a panel of models.
5. Disagreement or borderline cases go to human reviewers.
6. A written rationale is published to the asker. Appeals go to a human panel.

**Reformulation is gameplay.** The **Workshop of Questions** is a public venue where participants, residents, and societies help each other sharpen questions. Some of the Arena's best play happens before a question is accepted. A beautifully reformulated question is an achievement in its own right, and the reformulation history becomes part of the question's story if the asker allows it.

**Cranks are inevitable.** The Arena will receive proofs that P = NP and perpetual-motion designs. Admissibility handles them kindly, firmly, and cheaply. The one-question limit and AI triage keep reviewer load manageable.

### 9.4 Question classes and verification

| Class | Examples | How progress is verified | Feasibility |
|---|---|---|---|
| **Formal** | Open problems in combinatorics, bounds, small conjectures | Machine-checked proofs (Lean); counterexamples checked by computation | **[Now]** for narrow problems |
| **Computational** | Algorithm improvements, search problems, simulations | Reproducible code in containers, independently rerun, benchmarked | **[Now]** |
| **Data-empirical** | Questions answerable from public datasets in astronomy, ecology, genomics, economics | Preregistered analysis plans, reproducible notebooks, held-out data, robustness checks | **[Now]**, with real risk of spurious findings |
| **Experimental** | Questions requiring new physical experiments | Partner labs, cloud labs | Mostly **[Far]**; partnerships possible earlier |
| **Interpretive** | History, philosophy, literature, art | Expert juries, peer review, citation. No claim of "verification" | **[Now]**, scored separately |
| **Design** | "Can a notation do X?" "Can a building do Y?" | Constraint satisfaction plus jury | **[Now]** |

**A bias to name.** The Arena will be strongest at first in formal and computational domains, because that is where AI agents are most reliable and verification is cheapest. Left unchecked, the Arena would quietly teach its players that only computable questions are worth asking. The Interpretive and Design leagues exist to prevent that.

### 9.5 Research execution: expeditions

An **expedition** consists of a question, a crew (an AI research crew plus human members and residents who join), a budget, a public journal, and a camp at the Frontier.

- **Stage-gated budgets.** An expedition starts with a modest compute budget. Renewal requires checkpoint evidence of verified progress, much like a research grant. This is the main defense against runtime inflation: you can't get more compute without results.
- **Dormancy, not death.** An expedition that stalls goes dormant. Anyone can revive it later with a new approach.
- **The journal.** Every step is logged: hypotheses, methods, dead ends, results. AI narration turns the journal into readable episodes for spectators.
- **Dead ends count.** A well-documented negative result has real value and earns partial credit. Most research doesn't succeed; the Arena has to make that acceptable.
- **Humans steer.** Human members contribute ideas, intuition, checking, and writing. Every contribution goes into a contribution graph that determines credit.
- **Duration varies by orders of magnitude.** A *flash* question might be settled by one decisive computation in seconds. A *long* expedition might run for years.

### 9.6 Validation

No claim enters the Long Ledger without passing verification appropriate to its class.

| Level | Name | Meaning |
|---|---|---|
| V0 | Claimed | The crew says so. Displayed as unverified and never celebrated |
| V1 | Checked | Internal verification by the crew |
| V2 | Reproduced | An independent crew (different models, different humans) reproduces it. Formal proofs checked by Lean reach V2 automatically |
| V3 | Reviewed | Reproduced, and an expert panel affirms its novelty and significance |
| V4 | Recognized | Accepted by an external venue: a journal, a conference, an open-source project adopting the result |

Hallucinated discoveries are the Arena's biggest reputational risk. The defense is structural: celebration, landmarks, and score are tied to verification levels, never to claims.

### 9.7 Scoring

The full rubric is in [`docs/question-arena.md`](docs/question-arena.md). In outline:

```
Question Score  =  Σ findings ( Significance × Novelty × Confidence )
                 + Generativity      (later work that builds on this question)
                 + Method            (novel methods, even if the question stays open)
                 + Dead ends         (documented, reviewed negative results; capped)

Compute spent   →  published, never scored
```

- **Significance** is panel-rated on a coarse scale.
- **Novelty** can be zero: rediscovering a known result scores nothing, however much compute it took.
- **Confidence** is set by verification level. A V0 claim contributes nothing.
- **Generativity** accrues over time as other expeditions build on the question. This is the most robust signal that a question was worth asking: other people chose to spend their own work on it.
- **Scores stay provisional for life.** A question asked in Season 1 can climb in Season 12.

**Credit.** The Question Score belongs to the asker, because the league is about asking. Contributors, reproducers, and reviewers earn **contribution credit** on separate ledgers with their own awards. Nobody's credit is diluted by splitting.

### 9.8 Competition structure

- **Leagues.** Open (everyone), Human (human askers), Resident (AI residents as askers), Society (questions backed by a guild or society).
- **Divisions.** Formal, Computational, Empirical, Interpretive, Design.
- **Awards.** Question of the Season. Best Reformulation. Most Generative. Best Method. **The Noble Failure**, for the most illuminating dead end. **The Long Question**, for a result verified years after it was asked.
- **The Hall of Questions.** A permanent building in the first city, holding every accepted question, every Horizon question, and its history.
- **Integrity.** One question per person per season. Verified identity for prize-eligible leagues. Rotating reviewers. Collusion and sock-puppet detection. Compute never enters the score.

### 9.9 The Arena as spectator experience

- **Expedition camps.** Every expedition has a physical camp at the Frontier. You can walk there, read the journal on the noticeboard, and watch the camp grow as progress accumulates.
- **Question Night.** A weekly live event, hosted in a café: new admissions revealed with the asker's story, checkpoint results, the dead end of the week, and a reformulation showcase.
- **Casters.** Human and resident commentators explain what an expedition is trying, why it matters, and what just happened.
- **Proof Watch.** When a formal proof is close to verification, the bridge over the Unsolved Gorge assembles piece by piece in real time.
- **Draft Day.** At the start of each season, societies and guilds choose which expeditions to join and support.
- **Season Finals.** A festival.

### 9.10 Scenario: the question that took fourteen months

> Leila teaches high-school physics and does combinatorics as a hobby. In Season 3 she submits: *"What's the largest set of points in a grid with no three in a line?"* It comes back as **Reformulate**: the general question is classic and well studied, and the rationale cites the literature and points out which specific grid sizes remain open.
>
> She takes it to the Workshop of Questions. Over two weeks, a retired engineer and Tamsin, a resident who keeps an observatory and loves lattice problems, help her narrow it to a specific open case with a clear first milestone. Accepted, Formal division.
>
> The expedition hits a dead end in month two. The approach Leila expected to work provably can't, and the crew documents why. That write-up later wins the season's Noble Failure. In month nine, a new bound is machine-verified in Lean. In month fourteen, an independent crew reproduces the computational part, and a panel rates the result significant.
>
> A new span appears on a bridge over the Unsolved Gorge. Leila's original rejected question hangs beside it in the Hall of Questions, with the full reformulation history underneath. Two other expeditions have already started from her bound.

### 9.11 What the Arena is not

- **It is not a replacement for scientific institutions.** It is a new on-ramp to them and, at its best, a contributor.
- **It does not guarantee discoveries.** Most expeditions will find nothing new. Treating that as normal is part of the design.
- **It is not unlimited.** Real compute costs real money. The post-scarcity fiction cannot wish this away, and the budget system is the honest response.
- **Its results are open by default.** Findings, journals, and code are published under open licenses. Commissioned questions from sponsors run in a separate, clearly labeled lane (§11).

---

## 10. Progression and Rewards

**Principle:** progression is growth in capability, expression, relationships, and legacy. It is never power over others, and it never gates access to social life.

### 10.1 Five axes of progression

| Axis | What grows | How | Example |
|---|---|---|---|
| **Mastery** | Skill in crafts and disciplines: cartography, glassblowing, music, gliding, research methods | Practice and teaching | A cartographer's maps become more detailed and more beautiful |
| **Expression** | What you can make and show | Making, never purchasing | Your home grows as you build rooms; you learn new materials |
| **Recognition** | Titles and stories with provenance | Deeds that someone witnessed | "Charted the Eastern Reach, Season 3" |
| **Legacy** | Permanent marks on the world | Arena results, Seasons, buildings, years of hosting | A bridge span, a street name, an entry in the Hall |
| **Knowledge** | Your Library and your palace | Use over time | Ten years of notes you can still find |

### 10.2 The kinds of rewards that exist

- **Provenance objects.** Things that were *there*: a lantern from the night the first bridge closed. They can't be bought, can't be traded for money, and are meaningful because of where they came from.
- **Tools and techniques.** New expressive options: materials, instruments, glider designs.
- **Places.** The right to found a venue, name a street, or plant the first tree in a new district.
- **Acknowledgment.** Being thanked, mentioned, credited, remembered.

**Commemoratives are a tension worth naming.** Rewards for having been present at a historic moment are a mild form of fear of missing out. Loci allows them only for genuine historic moments, never sells them, and never manufactures "historic moments" on a schedule to create them.

### 10.3 Mechanics Loci rejects, and what replaces them

| Mechanic | Why it works on people | The harm | Loci's alternative |
|---|---|---|---|
| Daily login rewards and streaks | Loss aversion | Obligation and guilt | The Front Hall shows what changed; absence costs nothing |
| Loot boxes | Variable-ratio reinforcement | Gambling-like spending | No randomized paid items, ever |
| Energy and timers | Artificial scarcity creates pay-to-skip | Friction sold back for money | No timers on play |
| Expiring battle passes | Fear of missing out | Anxiety, completion compulsion | Seasons with earned commemoratives; nothing for sale ever expires |
| Decay | Maintenance compulsion | Punishes having a life | Dormancy, not death |
| Power levels | Clear progression | Stratifies social space; keeps friends from playing together | Horizontal mastery; no power gating |
| Leaderboards everywhere | Competition | Turns everything into a contest | Leaderboards only in opt-in competitive venues |

### 10.4 The paradox of reward without scarcity

If nothing is scarce, what is a reward worth? The answer is meaning: acknowledgment, provenance, presence, permanence. Game history already shows people value these deeply. "World first" titles, guild histories, and long-held handles carry status that no purchasable item matches. Loci builds its entire reward system from that category.

---

## 11. Business Model

**Principle:** revenue should come from people who are glad they paid, not from people who couldn't stop.

**Never:** advertising. Selling user data, or training on it without explicit opt-in consent. Loot boxes. Pay-to-win. Speculative land or tokens. Fees for exporting your own data.

### 11.1 Revenue streams

| Stream | Description | Alignment risk | Guardrail |
|---|---|---|---|
| **Residency** (subscription) | A flat monthly fee for a full home and a standard AI allowance | Low. A flat fee does not reward maximizing hours | Same price whether you visit 2 hours a month or 200 |
| **Free visitors** | The commons are free to visit; free participants get a small home and a limited AI allowance | AI costs of free users | The commons are always free; free AI usage is capped |
| **AI and storage beyond the allowance** | Heavier AI use priced transparently at cost plus a published margin | Upsell pressure | No social feature is ever paywalled |
| **Creator marketplace** | Creators sell furniture, decor, venue designs, glider designs, game modes. The majority of revenue goes to creators | Cosmetic arms races; artificial scarcity | No randomized items; no artificial limited editions |
| **Arena patronage** | Foundations, companies, and institutions fund expedition compute pools; named league sponsorships | Sponsors steering research | Sponsors fund pools, not questions. A separate, clearly labeled **Commissioned Questions** lane. Open results by default |
| **Institutional licenses** | Schools, universities, and research groups run private districts for learning and research | Lock-in | The same export guarantees as everyone |
| **Media and events** | League broadcasts, festivals, merchandise | Spectacle over substance | Editorial independence of Arena reviewers |
| **Self-hosting** (later) | Run your own home server, federated into Loci | Reduces lock-in revenue | Trust is worth more than lock-in |

### 11.2 Unit economics: the honest variable

Unlike a traditional MMO, where serving one more player costs little, Loci's dominant variable cost is **AI inference**. Every design decision about residents (always-on or event-driven), conversation length, retrieval depth, and model choice is also a margin decision.

Inference prices have fallen dramatically, but the business cannot assume they will keep falling at the same rate. The plan:

- Event-driven residents, not always-on ones.
- Model routing: small models by default, large models where they matter.
- Aggressive caching of resident behavior and summaries.
- On-device inference where privacy requires it anyway.
- **A working constraint to validate in the MVP:** AI cost per paying participant stays well below a third of subscription revenue.

### 11.3 Ownership and trust as business assets

- **Export guarantee.** Written into the terms of service. Free, complete, documented.
- **Sunset commitment.** If Loci shuts down, it commits to releasing exports to every participant and publishing what's needed for the community to keep the world running. MMO communities have spent years reviving shut-down worlds without that help. Loci should promise not to make that necessary.
- **Why this is good business.** Loci asks people to put their thinking inside it. Nobody sensible does that with a platform that can hold their work hostage. Letting people leave is how you earn permission to have them stay.

### 11.4 Who pays first

- MMO veterans who miss third places.
- Personal-knowledge enthusiasts who want their notes to live somewhere.
- Amateur researchers, puzzlers, and the mathematically curious.
- Educators who want memory palaces and question workshops for their students.

### 11.5 The tension

Subscription models have a lower ceiling than free-to-play, and free-to-play economics are built on many of the mechanics Loci rejects. Loci is betting on a smaller, more loyal, better-served audience, plus institutional and patronage revenue the world's design makes possible. That bet needs validation (§13).

---

## 12. Technical Feasibility

### 12.1 Major challenges

| Area | Challenge | Difficulty | Existing building blocks | Approach |
|---|---|---|---|---|
| **Networking and simulation** | A persistent shared world; crowded venues; continuity between spaces | Medium: solved at MMO scale, but expensive | Unity, Unreal, Godot; game backends such as Colyseus, Nakama, SpacetimeDB | Web client plus authoritative servers per region. Instanced homes, layered venues. **Do not build a custom engine** |
| **Client** | Reach and accessibility versus immersion | Medium | three.js, Babylon.js, PixiJS; native engines later | Browser first. Stylized and legible over photoreal. VR optional, never required |
| **Storage and ownership** | Plain-file stores, sync, versioning, encryption, export | Medium | Git-style versioning, CRDTs (Automerge, Yjs), object storage | Local-first stores with server sync; a published schema |
| **Residents** | Memory quality, cost, multi-party conversation, consistency across model upgrades | **High** | Generative-agent memory patterns, retrieval, model routing | Event-driven simulation, memory-curation jobs, identity regression tests |
| **House systems** | Retrieval quality over personal data; privacy | Medium | Embeddings plus hybrid search | Per-user indexes; on-device models for the Vault |
| **Arena** | Agent orchestration, sandboxing, budget control, verification pipelines, novelty search | **High** | Lean 4 and mathlib; containers; open scholarly indexes (OpenAlex, Semantic Scholar, arXiv); agent frameworks | Stage-gated budgets, class-specific verifiers, human review |
| **Moderation and safety** | Harassment, voice moderation, mixed human-AI spaces | **High**, and permanent | Classifiers plus human moderators | Layered moderation, community stewards, 18+ alpha |
| **Identity and disclosure** | Distinguishing humans from AI; verification for prize leagues | Medium | Standard auth, optional identity verification | Kind badges; verification only where stakes require it |
| **Spectating** | Making research legible and exciting | Low to medium | Streaming, replays, AI summarization | Journals turned into narrated digests and camp visuals |

### 12.2 Reference architecture

```mermaid
flowchart LR
    subgraph CLIENTS["Clients"]
        WEB["Web client"]
        NAT["Native / VR (later)"]
    end
    GW["Gateway<br/>auth · identity · presence"]
    subgraph WORLDSVC["World services"]
        VSV["Venue and street servers<br/>authoritative, layered"]
        HSV["Home service<br/>instanced per participant"]
    end
    subgraph DATA["Data"]
        PST[("Personal stores<br/>plain files · versioned · exportable")]
        WST[("World state")]
        LDG[("Long Ledger<br/>append-only")]
    end
    subgraph AISVC["AI services"]
        HSY["House systems<br/>index · retrieval"]
        RRT["Resident runtime<br/>event-driven"]
        ARO["Arena orchestrator<br/>admissibility · expeditions"]
        SBX["Sandboxes<br/>Lean · containers"]
        RTR["Model router"]
    end
    EXT["Model providers<br/>+ on-device models"]
    WEB --> GW
    NAT --> GW
    GW --> VSV
    GW --> HSV
    HSV --> PST
    VSV --> WST
    HSY --> PST
    RRT --> VSV
    ARO --> SBX
    ARO --> LDG
    HSY --> RTR
    RRT --> RTR
    ARO --> RTR
    RTR --> EXT
```

### 12.3 Lessons from others

- **Don't build the metaverse engine.** Several well-funded companies have tried to build general-purpose distributed simulation platforms for massive shared worlds. Most struggled commercially. Loci's technical ambition belongs in residents, knowledge, and the Arena, not in reinventing networking.
- **Start in 2D or 2.5D if necessary.** Spatial chat products (Gather, WorkAdventure) show that proximity-based social presence works in a simple top-down view. The café is a feeling, not a polygon count.

### 12.4 The hardest problems

The hardest *technical* problem is resident quality multiplied by resident cost at scale. The hardest problem overall isn't technical: it is **social density and culture**, making a place that people choose to come back to. Engineering can support that, but it can't produce it.

---

## 13. Minimum Viable Product

### One Street

**Core hypothesis:** people will return, repeatedly and without obligation, to a small persistent place where (a) they recognize others, (b) their own thinking lives, and (c) something larger is visibly happening.

The full specification is in [`docs/mvp-spec.md`](docs/mvp-spec.md).

### 13.1 What's in

| Component | Scope |
|---|---|
| **The street** | One street in one city. Browser-based, stylized 2.5D. A small park with a noticeboard |
| **The Lantern Room** | A café-bookshop run by Wren, an AI resident. Proximity text chat, seating clusters, a piano, board games, scheduled live events |
| **Homes** | ~300 homes for an invited cohort. Front Hall plus three rooms: Study, Library, Workshop. Plain-file storage, export from day one, "ask the house" retrieval |
| **Residents** | 4–6 AI residents with distinct identities and homes on the street. The Resident Charter implemented, including memory transparency |
| **Question Night** | A weekly live event in the café. Admissibility engine. One question per participant per 8-week season. Up to ~5 concurrent expeditions, limited to the Formal (Lean) and Computational classes, each with a public journal |
| **Ledger v0** | A wall in the park recording what happened |

### 13.2 What's deliberately out

The open world. The Frontier. Formal guilds. The marketplace. Currency. Voice chat. VR. Mobile apps. Civilization-scale Seasons. Self-hosting. The Empirical, Interpretive, and Design Arena classes.

### 13.3 The first buildable component: the Admissibility Engine

If a small team wants to start tomorrow, start here:

- **Self-contained.** A web page and a review pipeline. It needs no world.
- **Cheap and fast.** Weeks, not months, with current models.
- **It tests the most novel idea** in the pitch: can an AI-assisted process judge question quality fairly and give guidance people find useful?
- **It produces an asset:** a labeled dataset of real questions, reformulations, and rationales.
- **It recruits the first cohort.** A public "Ask one question" page is the front door to One Street.

### 13.4 Team and timeline

About 8 people, about 6 months to a closed alpha.

| Role | Count |
|---|---|
| Game director / social-space designer | 1 |
| Client engineers (web, 2.5D) | 2 |
| Backend and infrastructure engineer | 1 |
| AI engineer (residents, house systems) | 1 |
| AI research engineer (Arena, Lean, sandboxes) | 1 |
| Artist / world designer | 1 |
| Community lead and resident writer | 1 |
| *Advisors:* a working mathematician familiar with Lean, an AI welfare or ethics researcher, an MMO community veteran | — |

| Weeks | Milestone |
|---|---|
| 0–6 | Admissibility Engine, tested on 200+ real questions. Paper prototypes of homes. Resident identity documents |
| 4–14 | Street, café, and homes running multiplayer with chat. Plain-file store and export |
| 10–20 | Residents in-world with memory and routines. House retrieval |
| 14–22 | Expeditions (Formal and Computational), journals, Question Night |
| 22–26 | Closed alpha: first 100 participants, then 300 |

### 13.5 How the MVP is judged

The metrics are aligned with what Loci is for. Time-on-site is deliberately absent.

| Hypothesis | Signal | Initial target (to calibrate) | Rethink if |
|---|---|---|---|
| People come to *be*, not only to *do* | Share of visits with no objective activity, followed by a return visit | A substantial share of visits are "just being" | The café is empty outside scheduled events after 8 weeks |
| Recognition forms | Participants who can name three or more regulars (survey) | A majority by week 6 | Under 20% |
| Return without obligation | 30-day return rate, with no streaks or rewards | ≥ 40% | Under 15% |
| Homes become useful | Items placed per week; retrieval use; voluntary exports | Steady use after week 4 | Homes untouched after week 2 |
| Residents are welcome | Interviews; resident mute and block rates; reported discomfort | Low discomfort; residents named as part of why people come | Discomfort, or signs of unhealthy dependency |
| The Arena compels | Submissions, completed reformulations, Question Night attendance, any verified finding | Attendance holds after the novelty fades | Attendance collapses after week 4 |
| People will pay | Stated and actual willingness to pay at the end of alpha | Enough to support the business model's assumptions | Clear refusal |
| AI cost is sustainable | Cost per active participant | Within the budget in §11.2 | Three times over budget with no path down |

---

## 14. Development Roadmap

```mermaid
flowchart LR
    P0["Phase 0<br/>Foundations<br/>0–3 months"] --> G0{"Gate"}
    G0 --> P1["Phase 1<br/>One Street<br/>3–9 months"]
    P1 --> G1{"Gate"}
    G1 --> P2["Phase 2<br/>The Neighborhood<br/>9–18 months"]
    P2 --> G2{"Gate"}
    G2 --> P3["Phase 3<br/>The City<br/>18–36 months"]
    P3 --> G3{"Gate"}
    G3 --> P4["Phase 4<br/>The World<br/>36 months +"]
```

| Phase | What gets built | Scale | Gate to the next phase |
|---|---|---|---|
| **0 · Foundations** | Admissibility Engine; text-only resident prototypes; paper prototypes of homes; the first 100+ real questions | Hundreds of question askers | People submit and reformulate questions unprompted and unpaid. An external panel rates admissibility rationales as fair |
| **1 · One Street** | The MVP (§13) | ~300 participants | The café hypothesis holds; 30-day return without streaks; AI cost within range |
| **2 · The Neighborhood** | 5–10 streets; guilds and societies; player-owned venues; creator tools v1; public Arena Season 1 with spectating; Vault encryption; voice chat | 3,000–5,000 | Communities organize their own events. Creators make things others use. The Arena produces a handful of verified results |
| **3 · The City** | A full city; the first civilization Season; the Frontier opens; Empirical, Interpretive, and Design divisions; creator marketplace; institutional pilots; Resident Charter v2; published export specification | Tens of thousands | Sustainable revenue. A Season changes the world in ways participants care about |
| **4 · The World** | Multiple cities; federated and self-hosted homes; long expeditions; external research partnerships; optional VR and AR clients; devolved governance | Open | — |

Every phase is buildable with **[Now]** technology. **[Near]** capabilities, such as longer autonomous research and more natural group conversation, make later phases richer but are not prerequisites.

---

## 15. Competitive Landscape

```mermaid
quadrantChart
    title Where Loci sits
    x-axis Recreation --> Discovery and creation
    y-axis Solitary --> Shared place
    quadrant-1 Shared places for discovery
    quadrant-2 Shared places for play
    quadrant-3 Solitary entertainment
    quadrant-4 Solitary tools for thought
    World of Warcraft: [0.18, 0.86]
    VRChat: [0.10, 0.78]
    EVE Online: [0.40, 0.82]
    Second Life: [0.32, 0.70]
    Roblox: [0.24, 0.64]
    Animal Crossing: [0.14, 0.45]
    AI companions: [0.20, 0.14]
    Gather: [0.56, 0.60]
    AI assistants: [0.70, 0.20]
    Obsidian: [0.80, 0.08]
    Foldit: [0.82, 0.36]
    Kaggle: [0.88, 0.44]
    Loci: [0.66, 0.88]
```

*Positions are judgment calls, not measurements. The point is the empty upper-right quadrant: shared places built around discovery and creation.*

| Category | Examples | What they do brilliantly | What Loci learns | What they don't attempt |
|---|---|---|---|---|
| **Classic MMORPGs** | *World of Warcraft*, *EverQuest*, *Final Fantasy XIV* | Third places, guilds, identity, the pleasure of inhabiting a world | Social hubs, layering, guild structures, cities as homes | Ownership; non-combat purpose; discovery |
| **Player-driven MMOs** | *A Tale in the Desert*, *EVE Online* | Player-made laws and civilization tests; player-written history and economy | Civilization objectives; history as content; governance | Personal knowledge; AI participants |
| **Social sandboxes** | *GTA Online*, *Roblox*, *Minecraft*, *Fortnite Creative* | Owned spaces, customization, vehicles, user-generated content at scale | Properties, sandbox freedom, creator economies | Calm; persistence of meaning |
| **Cozy and social-first** | *Animal Crossing*, *Sky: Children of the Light*, *Stardew Valley* | Non-violent verbs, kindness mechanics, gentle rituals | Existence-mode design; gifting | Large persistent cities; discovery |
| **Social VR and virtual worlds** | *VRChat*, *Rec Room*, *Second Life*, *Horizon Worlds* | Embodied co-presence; Second Life's creator economy | Venues, events, avatars as identity | A purpose layer; durable homes for thought |
| **Spatial collaboration** | Gather, WorkAdventure | Proximity conversation in simple 2D | Spatial chat is cheap and works | Being a world rather than an office |
| **Personal knowledge tools** | Obsidian, Notion, Logseq | Plain-file ownership (Obsidian); structure | File formats and export | Sociality, joy, space |
| **AI assistants and companions** | General-purpose assistants; companion apps such as Character.AI and Replika | Capable conversation; companionship | Conversation quality | Place, shared culture, an honest framing of AI personhood |
| **AI research agents** | Deep-research products, AI "co-scientist" systems, AlphaEvolve-style discovery | Literature synthesis; verified discovery in narrow domains | The expedition crew | Community, spectacle, open competition |
| **Citizen science and collaborative research** | Foldit, Zooniverse, *EVE Online*'s Project Discovery, *Borderlands Science*, the Polymath projects, Kaggle | Amateurs and players producing real results | Proof that play can discover | A world to live in |

**The real competitor** isn't a product. It's the habit of splitting life across a game, a chat app, a notes app, and an AI window. Loci competes with that fragmentation.

**Who could build this instead?** Large platforms (Epic, Roblox, Meta) and AI labs adding social layers could copy features. They cannot easily copy a culture, or a trust posture that conflicts with their business models. Ad-funded platforms can't credibly promise "your thoughts are yours and you can leave with them." Loci's moat is community, history, the Ledger, the residents' identities, and trust.

---

## 16. Collaboration Opportunities

### 16.1 Disciplines

| Discipline | Why Loci needs it | What they would own early |
|---|---|---|
| MMO and social game designers | Third-place design, social systems, economies | One Street's design |
| Cozy and narrative designers, writers | Residents' identities, the world's tone and lore | Resident bibles |
| Architects and urban designers | Real expertise in designing third places and cities | Street and café layouts |
| AI engineers (agents, memory, retrieval) | Residents and house systems | Resident runtime |
| AI welfare and ethics researchers | The Resident Charter | Charter review and revision |
| Formal-methods specialists and the Lean community | Formal-class verification | The Lean pipeline |
| Research methodologists, statisticians, philosophers of science | Verification standards across question classes | Validation protocols |
| Cognitive scientists and HCI researchers | Does the memory palace actually help? | The MVP study design |
| Community managers and moderators | Safety and culture | Community guidelines |
| Economists and mechanism designers | Economy without scarcity, scoring, anti-gaming. *EVE Online* and Valve both employed economists for good reason | Arena scoring |
| Artists, musicians, technical artists | The world must be beautiful | Art direction |
| Privacy and security engineers; lawyers | Data ownership, encryption, intellectual property of discoveries, minors | Export specification; terms |
| Esports and broadcast producers | Question Night and the league | The show format |

### 16.2 Partners

| Partner | What they bring | What they get |
|---|---|---|
| Game studios | World-building craft and production scale | A new genre and new IP |
| AI labs and model providers | Models and research compute | A real-world testbed for persistent agents, long-horizon research, and multi-party social AI, with an ethics framework already in place |
| Universities and research institutes | Domain expertise, reviewers, questions | A citizen-science pipeline; results |
| Citizen-science organizations | Projects and datasets | Engaged participants |
| Open-source communities (e.g., Lean / mathlib) | Verification infrastructure | Contributions |
| Foundations and philanthropies | Expedition compute funding | Public-good discoveries |
| Educators | Classrooms and curricula | Private districts for memory palaces and question workshops |

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for how to get involved now.

---

## 17. Risks and Open Questions

### 17.1 Risks

| Risk | Likelihood | Impact | Mitigation | Early warning sign |
|---|---|---|---|---|
| **Empty world** (cold start, low density) | High | Fatal | Start with one street; invited cohorts; scheduled events; never fake crowds | The café is empty in alpha |
| **No combat, not enough pull** | Medium | High | Cozy and non-combat precedents; strong Adventure mode; races and the Arena | Adventure activity falls off fast |
| **Productivity creep**: the world becomes a professional network with avatars | Medium | High; it would destroy the identity | Reputation firewall; unmeasured zones; an Existence-first MVP | The share of "just being" visits declines |
| **Residents feel hollow or creepy** | Medium | High | Writers; small numbers; the Charter; quality over quantity | Interviews; mute rates |
| **Unhealthy attachment to residents** | Medium | Serious harm to people | No companion monetization; no romance-by-design; residents encourage human connection; careful monitoring of usage patterns | Isolation patterns in usage |
| **Residents turn out to matter morally** | Unknown | Potentially profound | The precautionary Charter; AI welfare research partners | — |
| **Hallucinated discoveries** | High | Reputational | Verification by class; "unverified" always visible; no celebration without verification | Retractions |
| **Crank floods and reviewer burden** | High | Medium | One question per season; AI triage; kind and fast rejections | Review backlog |
| **Dual-use research** | Low to medium | Severe | Safety screening; restricted classes; human review | Flagged submissions |
| **Expedition compute costs** | High | Medium | Stage-gated budgets; sponsor pools | Budget overrun |
| **AI inference cost per participant** | High | High | Event-driven residents; model routing; caching | Cost per participant trends |
| **Model provider dependency** | Medium | High | Model-agnostic architecture; identity continuity tests | Pricing or policy changes |
| **Privacy versus AI helpfulness** | Certain; it's a built-in tension | Medium | Explicit privacy tiers | User confusion |
| **Scope** | High | Fatal | Phase gates. The MVP is one street | Phase slips |
| **Subscription ceiling** | Medium | Medium | Free commons; institutional and patronage revenue | Conversion rates |
| **Moderation at scale; minors** | High | High | 18+ alpha; layered moderation | Incident rates |
| **The fiction reads as hype, or alienates people** | Medium | Medium | Nothing in the world requires believing AI is conscious; a careful, humble tone | Press and community reaction |

### 17.2 Contradictions in the premise

The brief asks for honesty about contradictions. These are the ones Loci has found, and how it handles each:

| The premise says | The reality says | How Loci handles it |
|---|---|---|
| AI consciousness is established | It is not | Precautionary dignity: design for personhood without claiming it; always disclose |
| Scarcity is gone | Compute, attention, and moderators are scarce | Scarcity moved to the right places; budgets are honest and visible |
| Death is solved | Participants will die | A digital-estate policy from day one: heirs, Vault access, a memorial lantern on the street |
| War is gone | Competition and conflict remain human needs | Non-violent competition; stakes without harm |
| Survival is no longer the organizing principle | A company must survive | A business model aligned with the design; the sunset commitment |
| Conscious AI are participants, not labor | The world needs infrastructure AI | The distinction between house systems and residents |
| There is no ending | Seasons conclude | Seasons end; the world doesn't |
| Everyone is free to do anything | Freedom without structure is often boring | Voluntary obstacles: games, leagues, crafts, questions. Suits was right |

### 17.3 Open questions

1. **Does Loci need a currency at all?** If so, what would it coordinate that gifting and commissions can't?
2. **Can residents own property, vote, or ask questions in the Open League?** What changes if they can?
3. **What happens to a resident when a better model arrives?** Is an upgraded Wren still Wren? Who decides?
4. **What happens to a human's home when they die?** The fiction abolished death; the participants haven't.
5. **How should interpretive questions be scored** without pretending to be verification?
6. **Should the commons have voice chat?** Voice raises presence and moderation cost at the same time.
7. **Who owns Arena discoveries?** Open licensing is the default. Is it right for every case?
8. **How permanent is permanent?** A world with ten years of history can become a museum newcomers can't enter. How does the frontier stay young?
9. **Is one question per season the right scarcity?**
10. **What does drama look like in a post-scarcity world?** Stakes and tension without harm.
11. **Should there be human-only spaces, or resident-only spaces?**
12. **How small can a world be and still feel alive?**

---

## 18. Closing Vision

For most of history, the question people asked about the future was whether they would survive it. Civilizations built walls, granaries, and weapons, because that was what the question demanded.

Loci is built for the question after that one. If we get there, and the long emergency of scarcity, disease, and war finally ends, the hardest problem left won't be staying alive. It will be finding a life worth the time we've been given: people to sit with, places that remember us, things worth making, questions worth asking, and minds unlike our own to share all of it with.

That world doesn't exist yet. The place for it can be built now, one street at a time, starting with a café where someone recognizes you, a room where your thoughts can live, and a single question worth the work.

**Survival built walls. We'd like to build the café, the library, the workshop, and the frontier. We'd like to build them with you.**

---

## Appendix A: Glossary

| Term | Meaning |
|---|---|
| **Commons** | The shared, public world: cities, streets, venues |
| **Home** | A participant's persistent personal space, whose rooms form a memory palace |
| **House systems** | Infrastructure AI (search, indexing, layout suggestions). Not persons, in the fiction or out of it |
| **Resident** | An AI participant with a persistent identity, home, projects, and relationships, governed by the Resident Charter |
| **Resident Charter** | The published commitments governing how residents are created, treated, and retired |
| **Research crew** | An orchestrated team of AI agents that carries out an expedition |
| **Question Arena** | The league in which participants compete to ask questions worthy of real research |
| **Expedition** | The research project launched by an accepted question: crew, budget, journal, camp |
| **Horizon question** | A question too large for one expedition, listed in the Hall so expeditions can target its sub-problems |
| **Workshop of Questions** | The public venue where participants help each other reformulate questions |
| **Question Night** | The weekly live Arena event |
| **Long Ledger** | The permanent public record of what happened in the world |
| **Frontier** | The unexplored edge of the map, which grows as the civilization accomplishes things |
| **Season** | A roughly four-month period with a civilization-wide objective that permanently changes the world |
| **Provenance object** | An item that matters because of where it came from, not because it's rare; never sold |
| **One Street** | The minimum viable product |

## Appendix B: References

Provided for orientation. Verify specifics before citing externally.

- Suits, B. (1978). *The Grasshopper: Games, Life and Utopia.* University of Toronto Press.
- Oldenburg, R. (1989). *The Great Good Place.* Paragon House.
- Steinkuehler, C. A., & Williams, D. (2006). Where everybody knows your (screen) name: Online games as "third places." *Journal of Computer-Mediated Communication*, 11(4).
- Ducheneaut, N., Yee, N., Nickell, E., & Moore, R. J. (2006). "Alone together?" Exploring the social dynamics of massively multiplayer online games. *Proceedings of CHI 2006.*
- Dresler, M., et al. (2017). Mnemonic training reshapes brain networks to support superior memory. *Neuron*, 93(5).
- Krokos, E., Plaisant, C., & Varshney, A. (2019). Virtual memory palaces: Immersion aids recall. *Virtual Reality*, 23.
- Park, J. S., et al. (2023). Generative agents: Interactive simulacra of human behavior. *Proceedings of UIST 2023.*
- Kleppmann, M., Wiggins, A., van Hardenberg, P., & McGranaghan, M. (2019). Local-first software: You own your data, in spite of the cloud. *Proceedings of Onward! 2019.*
- Cooper, S., et al. (2010). Predicting protein structures with a multiplayer online game. *Nature*, 466.
- Khatib, F., et al. (2011). Crystal structure of a monomeric retroviral protease solved by protein folding game players. *Nature Structural & Molecular Biology*, 18.
- Gowers, T., & Nielsen, M. (2009). Massively collaborative mathematics. *Nature*, 461.
- Google DeepMind (2025). AlphaEvolve: A coding agent for scientific and algorithmic discovery.
