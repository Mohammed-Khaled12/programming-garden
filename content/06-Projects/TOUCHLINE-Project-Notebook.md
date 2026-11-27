---
title: "TOUCHLINE — AI-Powered FC Career World"
aliases:
  - TOUCHLINE
  - FC Career Companion
  - Career World Engine
tags:
  - project
  - software-engineering
  - football
  - fc26
  - ai
  - desktop-app
status: idea / on-hold
created: 2026-11-19
---

# TOUCHLINE — AI-Powered FC Career World

> [!abstract] Project in one sentence
> TOUCHLINE is a **desktop-first, AI-powered simulation layer** that runs alongside EA SPORTS FC 26 Manager Career, automatically reads available career data, and turns the world around the club into a persistent, reactive experience: media, boardroom, sporting director, dressing room, rivalries, stories, and season history.

> [!important] Core product promise
> **Zero manual data entry.** TOUCHLINE should detect the game and active Manager Career, collect available data automatically, recognize meaningful changes, and update its world without asking the user to type results, import files, or press a synchronization button.
>
> The user can still choose to talk to characters or make decisions inside TOUCHLINE. “Zero input” refers to collecting and maintaining career data—not removing all user interaction from the experience.

---

## 1. Why this project exists

While playing FC 26 Manager Career, the on-pitch football experience is enjoyable, but the world around it can feel shallow or insufficiently reactive. A manager's job should be more than selecting a formation, buying players, and playing the next match.

The goal is not simply to add more menus, stats, or community-style gameplay mods. The goal is to build a separate software product that makes the career feel like a living football institution.

### The product mental model

- **FC 26 remains the game engine:** it runs matches and owns the actual in-game career.
- **TOUCHLINE becomes the world engine:** it observes the career and simulates the surrounding football world.
- **The AI characters are departments inside that world:** they share the same career facts, remember previous events, have different responsibilities, and can disagree with the manager.

The desired feeling:

> After finishing a match in FC 26, the user should be excited to open—or notice—TOUCHLINE because the match has consequences beyond the scoreline.

## 2. Product principles

1. **Automatic data collection first.** No manually entering scores, transfers, injuries, player names, or match information. No “Import Career” button as the normal workflow.
2. **Manager Career first.** Player Career is explicitly out of the initial scope.
3. **Persistent world.** The system remembers what happened across matches, windows, seasons, and manager decisions.
4. **One shared reality.** The media room, board, sporting director, and other departments must use the same underlying career state.
5. **Facts before AI prose.** The backend owns facts and rules; the LLM explains, discusses, and narrates them. The LLM must not invent match results or pretend unavailable data is confirmed.
6. **Read-only integration as the initial safety boundary.** TOUCHLINE observes FC 26. It should not modify gameplay, saves, players, or transfers in the first version.
7. **Desktop-first, overlay-capable.** A full desktop app is the main experience; an optional lightweight overlay can surface timely information while the game is running.
8. **Modular, replaceable integration.** The FC 26 connector must be replaceable so a game update—or a future FC release—does not force a rewrite of the whole product.
9. **Local-first MVP.** Keep the first version useful on one PC, without requiring a cloud backend or a running database server.
10. **Do not build eight disconnected AI chatbots.** Build one persistent Career World Engine and let each department access it through its own role and rules.

## 3. Product identity and scope

### Working name

**TOUCHLINE** — working title, not final branding.

Possible positioning:

- *Your Club. Your Story.*
- *A living football world around your career.*
- *An AI-powered Career Mode companion.*

### Target platform

- First target: **Windows desktop**, because the initial target is FC 26 on PC.
- Primary interface: desktop application.
- Secondary interface: optional in-game companion overlay.
- A web dashboard is not the intended primary product experience. A local web UI may still be used internally if it is hosted inside a desktop shell.

### In scope for the initial product

- EA SPORTS FC 26 — Manager Career.
- Automatically detect the game process and the active career where the integration allows it.
- Automatically collect available club, squad, fixture, match, transfer, injury, and career events.
- Maintain career history and a persistent world state.
- AI Media Room.
- AI Sporting Director.
- Football news / story engine.
- Desktop dashboard and background agent.

### Out of scope for the initial product

- Player Career.
- Replacing FC 26 or simulating the actual on-pitch match engine.
- Writing changes into the FC 26 save or manipulating gameplay.
- A generic chatbot that has no persistent, verified career context.
- Requiring manual data entry as the normal way to keep the career synchronized.
- Multiplayer / shared online careers.

---

# 4. Feature vision

The following is the complete feature pool discussed so far. It is **not** a commitment to ship all of it in V1.

## 4.1 AI Media Room — persistent press and media system

A press room with journalist personas, distinct styles, and memory.

Potential journalist types:

| Persona | Typical angle |
|---|---|
| Tactical journalist | Formation, defensive structure, pressing, match decisions |
| Transfer insider | Signings, departures, spending, rumours |
| Club reporter | Dressing room, club culture, internal developments |
| Tabloid journalist | Provocative or controversial questions |
| Fan media | Supporter sentiment, expectations, concerns |

Example scenario:

- The club has lost three consecutive matches.
- The starting striker has not scored in five matches.
- A new striker was signed for a large fee.
- The captain has been left out of the starting XI for several matches.

A journalist can ask whether the manager is worried about losing the dressing room or whether the expensive signing justifies the captain's reduced role.

**Important differentiator — memory:** if the manager previously said that a player was central to the long-term project and later sells that player, a journalist may bring up the earlier statement.

Potential mechanics:

- Journalist identity and beat.
- Press conference before/after matches, when supported by the career timeline.
- Follow-up questions based on previous answers.
- Quotes and promises stored as manager statements.
- Media narrative that changes with results and decisions.
- Optional user responses that affect TOUCHLINE's simulated media reputation and future questions.

## 4.2 Football World / News Engine

A football newsroom that produces a weekly newspaper or a stream of breaking stories from the user's career universe.

Potential content:

- Breaking news.
- Matchday headlines.
- Transfer rumours.
- Club statements.
- Injury updates.
- Rival club developments.
- Manager pressure and board reaction.
- Youth-player breakthroughs.
- Contract and playing-time stories.

**Rule:** news should be grounded in collected game facts or explicitly identified as a TOUCHLINE simulation. Do not present generated speculation as a real event from FC 26.

## 4.3 AI Sporting Director

A role-aware football operations assistant, not a generic “recommend a striker” chatbot.

It should understand available information about:

- Club budget and financial state.
- Current squad composition.
- Positions with limited depth.
- Age profile.
- Contracts and wages, if available.
- Playing style and tactical preferences inferred from career data or configured by the user.
- Club objectives and transfer philosophy.

Example interaction:

**Manager:** “We need a new striker.”

**Sporting Director:** “We already have two senior strikers on significant wages. I recommend looking at a younger forward with development potential. Another high-earner may disrupt the wage structure.”

Potential features:

- Transfer shortlist and fit explanations.
- Squad-depth analysis.
- Age-profile analysis.
- Contract / wage review, if exposed by the data source.
- Long-term squad planning.
- Recruitment policy.
- Ability to disagree with an expensive or strategically inconsistent decision.

The AI should distinguish between actual in-game player data and its own recommendation. It should not claim it has searched or verified transfer targets unless that data is actually available.

## 4.4 Dressing Room Simulator

A simulated social layer around the squad.

Possible player attributes in TOUCHLINE's own simulation:

- Squad role.
- Playing-time expectations.
- Recent form.
- Contract situation.
- Relationship with the manager.
- Personality archetype.
- Morale / satisfaction.

Possible storylines:

- A senior player is unhappy about limited appearances.
- A young player wants a loan move.
- A captain questions the team's direction.
- A new signing needs time to adapt.
- Two players disagree over penalty-taking responsibilities.

**Data integrity:** some of these attributes may not be readable from FC 26. Where so, they must be clearly treated as TOUCHLINE-simulated values—not presented as official in-game morale or hidden game data.

## 4.5 Boardroom / Ownership Simulator

The manager is managing an institution, not only a starting XI.

Potential systems:

- Sporting objectives.
- Financial objectives.
- Youth-development objectives.
- Club philosophy.
- Board confidence.
- Manager reputation.
- Owner personality.

Possible owner styles:

- Ambitious and willing to spend.
- Financially conservative.
- Focused on youth development.
- Impatient and focused on immediate trophies.

Board meetings could review performance, transfer decisions, financial discipline, and long-term plans.

These can be simulated by TOUCHLINE even when they do not map directly to FC 26's actual board system. Clearly separate the game's real objectives from TOUCHLINE's extended simulation.

## 4.6 Tactical Intelligence

A post-match analysis assistant based only on statistics that the connector can genuinely collect.

Potential analyses:

- Match result and available team/player stats.
- Recent defensive or attacking trends.
- Player involvement and form trends.
- Substitution impact where the relevant data exists.
- Repeated weaknesses across matches.
- Tactical recommendations based on observed patterns.

Example:

“Your team has repeatedly conceded chances from wide areas. Consider testing a more conservative full-back role or extra midfield protection.”

**Known limitation to investigate:** advanced metrics such as xG, shot maps, detailed positional data, or full event telemetry may not be exposed by the available FC 26 data source. Never promise them until verified.

## 4.7 Career Documentary / Season Review

A season-ending report that feels like a football documentary or club annual review.

Possible contents:

- Season results and standings.
- Key matches and turning points.
- Best and worst signings.
- Player development.
- Emerging youth players.
- Manager quotes and promises.
- Major storylines and controversies.
- Financial / squad changes where data exists.
- Season awards and records.

Could be exported as a polished PDF or HTML report. Over multiple seasons, it becomes a history of the club's evolution.

## 4.8 Rivalry Intelligence

A long-term history of important opponents and rival managers.

Potential features:

- Head-to-head record.
- Recent results against a rival.
- Rival club's manager changes and signings, if observable.
- Derby-week narrative.
- Revenge / redemption storylines.
- Rival manager profile.

The “club has a bogey team” idea is an example of a narrative derived from repeated results, not a fact to invent.

## 4.9 Additional future features

- **Manager Personality:** infer a manager style from decisions (attacking, conservative, youth-focused, etc.).
- **Manager Reputation:** reputation among media, supporters, players, and ownership.
- **Transfer Drama:** agent conversations, competing clubs, negotiation tension, and contract demands as a TOUCHLINE simulation.
- **AI Documentary:** generated season or career episodes based on recorded events.
- **Club Philosophy:** Youth Academy First, Financial Sustainability, Win Now, and similar policies.
- **What-If Mode:** branch a hypothetical version of the TOUCHLINE story without changing the original FC 26 save.
- **Hall of Fame:** club legends, records, historic managers, and best seasons across the career.

---

# 5. The key technical requirement: Zero-Input Data Collection

This is the most important technical risk and should be solved before building the AI features.

## Desired user experience

1. User launches FC 26.
2. TOUCHLINE Agent detects the game process automatically.
3. User loads a Manager Career.
4. TOUCHLINE detects the active career/profile if technically possible.
5. The connector collects an initial snapshot automatically.
6. During the career, events and state changes are detected automatically.
7. After matches, transfers, injuries, calendar advances, and other supported changes, TOUCHLINE updates its own database.
8. The user never needs to type career data, import a file, or press a sync button.

The app can still offer manual conversational choices, settings, and optional corrections for edge cases. Those are not the primary data pipeline.

## Candidate integration paths

### A. Live Editor + Lua connector — leading candidate for near-real-time data

Earlier research identified FC 26 Live Editor and its Lua scripting/API surface as a promising way to observe career state and events. A prior discussion also identified a career event hook named `CareerModeEvent` and examples of event callbacks. Treat these as **research leads, not yet validated implementation contracts**.

Potential approach:

- A small Lua collector runs through the external tool's supported script mechanism.
- It observes career events and extracts available data.
- It emits normalized data to a local bridge (for example JSON snapshots/events).
- TOUCHLINE's backend consumes that data.

Potential advantages:

- Closer to live updates than waiting for a save file to change.
- May expose structured career information that would be difficult to infer from screenshots.
- Can potentially run automatically through an autorun mechanism, if verified.

Risks / questions:

- Compatibility with the exact FC 26 game build and future patches.
- Live Editor availability and maintenance.
- Which fields and events are actually exposed.
- Whether the data can be read safely without modifying game state.
- Whether the collector can reliably identify the active career and multiple saves.
- Whether event callbacks are complete, stable, and documented.

**Design requirement:** even if this is the first connector, isolate it behind a `GameConnector` interface. Do not let the rest of the application depend directly on Live Editor-specific data structures.

### B. Save-file watcher / career save parser — alternative or fallback

Another candidate is to watch the FC 26 career save file for changes and parse snapshots when the game saves.

Potential flow:

1. Detect a changed save file.
2. Read a copy safely (never modify the original).
3. Parse available career information.
4. Compare it with the previous snapshot.
5. Infer changes and create normalized events.

Advantages:

- Potentially less dependent on a live scripting interface.
- Could serve as a fallback or offline import/recovery mechanism.

Limitations:

- Likely not real-time; updates depend on save timing.
- Save format may be undocumented or change between versions.
- Parsing may be difficult or incomplete.
- A save watcher alone may miss events that happen between saves.

### C. Screen reading / OCR — not the preferred primary approach

Reading the screen could theoretically help when structured data is unavailable, but it is fragile, can misread names/numbers, and may require focus or screen-state assumptions. Do not make OCR the core architecture unless research proves no better route exists.

### Recommended strategy

- **Primary spike:** test the Live Editor / Lua path for automatic, read-only structured collection.
- **Secondary research path:** inspect save-file parsing and automatic save watching as a fallback/reconciliation method.
- **Avoid:** making the user manually enter match results or use an Import button as the normal workflow.

> [!warning] No integration guarantees yet
> No official EA public career-data API was established in our discussion. Live Editor and save parsing are community / reverse-engineering approaches and may break with updates. Their exact capabilities, licensing, safety, and compatibility must be checked again when development begins.

---

# 6. Proposed high-level architecture

```mermaid
flowchart TD
    GAME[EA SPORTS FC 26 - Manager Career]
    LUA[Read-only Lua Collector]
    SAVE[Optional Save Watcher / Parser]
    BRIDGE[Local Data Bridge]
    INGEST[Backend Ingestion Layer]
    NORMALIZE[Normalization + Validation]
    EVENTS[Event Ledger]
    STATE[Career State Manager]
    RULES[Rules / Consequence Engine]
    AI[AI Orchestrator]
    DB[(Local Database)]
    UI[Tauri Desktop App + React UI]
    OVERLAY[Optional Desktop Overlay]

    GAME --> LUA
    GAME -. optional fallback .-> SAVE
    LUA --> BRIDGE
    SAVE -.-> BRIDGE
    BRIDGE --> INGEST
    INGEST --> NORMALIZE
    NORMALIZE --> EVENTS
    NORMALIZE --> STATE
    EVENTS --> RULES
    STATE --> RULES
    EVENTS --> DB
    STATE --> DB
    RULES --> AI
    AI --> DB
    DB <--> UI
    AI --> UI
    UI --> OVERLAY
```

## Main components

### 1. Game Connector

The FC 26-specific integration. It should only collect data and report what it can see.

Responsibilities:

- Detect relevant career events.
- Read supported data fields.
- Emit snapshots and event messages.
- Attach source metadata and timestamps.
- Avoid gameplay/save modification in the initial release.

### 2. Local Data Bridge

A small communication boundary between the game-side collector and the main backend.

Possible transports to evaluate:

- Local HTTP endpoint.
- WebSocket on localhost.
- Named pipes / other local IPC.
- JSON files as an initial proof of concept.

Do not decide prematurely. Choose the simplest reliable transport that the Lua environment can support.

Security considerations:

- Bind to localhost only where network transport is used.
- Validate incoming payloads.
- Do not expose an unauthenticated remote endpoint.
- Avoid trusting arbitrary files or scripts from the game directory.

### 3. Ingestion and Normalization Layer

Responsibilities:

- Validate incoming payloads.
- Convert connector-specific data into a stable internal schema.
- Deduplicate repeated events.
- Handle out-of-order or delayed events.
- Record the source and confidence of each field.
- Reconcile event streams with periodic career snapshots.

### 4. Event Ledger

Append-only history of what TOUCHLINE observed or simulated.

Example event types (only when the connector exposes enough evidence):

- `CAREER_DETECTED`
- `CAREER_LOADED`
- `CALENDAR_ADVANCED`
- `MATCH_FINISHED`
- `TRANSFER_COMPLETED`
- `PLAYER_INJURED`
- `PLAYER_RETURNED`
- `SQUAD_CHANGED`
- `SEASON_CHANGED`
- `MANAGER_CHANGED`

Potential later simulated events:

- `MEDIA_STORY_CREATED`
- `BOARD_MEETING_TRIGGERED`
- `PLAYER_MORALE_CHANGED`
- `RIVALRY_STORY_TRIGGERED`

Keep observed game events separate from TOUCHLINE-generated simulation events.

### 5. Career State Manager

Maintains the latest understood state of the career:

- Club and competition.
- Season and current career date.
- Squad and available player details.
- Fixtures and results.
- Transfers and injuries, when exposed.
- Financial information, where available.
- Manager and club context.

### 6. Rules / Consequence Engine

Deterministic rules decide what an event means and which departments should react.

Examples:

- Three consecutive losses may trigger a media-pressure storyline.
- A captain repeatedly missing matches may trigger a journalist question.
- A major transfer may trigger a sporting-director review.
- A season rollover may trigger a season review.

Rules should be testable and explainable. The LLM should not decide whether a match was won or whether a transfer occurred.

### 7. AI Orchestrator

Routes requests to the appropriate AI department and builds context from the shared state and event history.

Responsibilities:

- Select the right department/persona.
- Retrieve relevant career memories.
- Supply verified facts and clearly labelled inferred/simulated information.
- Enforce role-specific behavior.
- Save useful outputs and decisions.
- Control AI calls and costs; do not call a model for every raw event.

### 8. Desktop UI and Background Agent

- Main desktop application for the full experience.
- Background agent for automatic monitoring and synchronization.
- System-tray presence and status.
- Notifications for meaningful events.
- Optional overlay while the game is running.

---

# 7. Data integrity and AI memory design

This is a core differentiator. Every department must share the same world state, but the application must know the difference between fact and fiction.

## Information confidence labels

| Label | Meaning | Example |
|---|---|---|
| `CONFIRMED` | Directly read from the game/connector | A recorded match ended 2–1 |
| `INFERRED` | Derived from observed data | A player has had limited appearances recently |
| `SIMULATED` | Created by TOUCHLINE's own rules/world | Board confidence falls after repeated poor results |
| `UNKNOWN` | Not available or not reliable | An unexposed advanced match metric |

These labels should travel with the data and be available to the AI prompt/context builder.

## AI memory layers

- **Current state:** current squad, season, standings, recent form, current storylines.
- **Event history:** what happened and when.
- **Manager memory:** previous statements, promises, tactical preferences, decisions, and explanations.
- **Entity memory:** player, journalist, owner, rival manager, and club-related history.
- **Story memory:** unresolved narratives and their current status.

## Anti-hallucination rules

- Never invent a score, transfer, injury, player attribute, or statistic as a confirmed FC 26 fact.
- If the connector cannot provide a field, say that it is unavailable or use a clearly marked TOUCHLINE simulation.
- Keep generated press questions grounded in real or explicitly simulated events.
- Store the evidence for important claims (source, event ID, observed time, confidence label).
- Do not let one department contradict another because each one had a separate, isolated chat history.

---

# 8. Desktop experience: app, background agent, and overlay

## Main Desktop App

The full workspace:

- Career Hub / dashboard.
- Media Room.
- Sporting Director.
- Newsroom.
- Dressing Room.
- Boardroom.
- Tactical Intelligence.
- Career Timeline / Documentary.
- Settings and connection status.

## Background Agent

Runs without requiring the main dashboard to stay open.

Expected behavior:

- Detect FC 26 process.
- Detect career load / current profile when possible.
- Maintain the data connection.
- Process events and state updates.
- Store updates locally.
- Queue non-urgent AI work.
- Recover after game/app restarts.

## Optional In-game Companion Overlay

A small optional desktop window, not necessarily a DLL injected into the game.

Possible content:

- Breaking news.
- Important event notifications.
- Message from Sporting Director.
- Upcoming board / media event.
- Compact career status.

Potential behavior:

- Transparent / dark glass-like window.
- Always-on-top toggle.
- Click-through mode only if appropriate and safely implemented.
- User-controlled show/hide and hotkey.

Compatibility note: test with FC 26 in Borderless Windowed mode. Do not assume a regular desktop window will appear above every exclusive-fullscreen configuration. Start with a normal desktop app and add overlay support as a separate feature.

---

# 9. Technology choices — open decision, not finalized

The earlier suggestion was Tauri + React + TypeScript for the desktop shell/UI, with a backend such as Spring Boot. The backend language is **still undecided**.

## 9.1 Desktop shell and frontend

### Tauri 2 + React + TypeScript — current leading UI candidate

Why it fits:

- Desktop application rather than a normal browser-only product.
- React provides a flexible UI for dashboards and department views.
- TypeScript gives safer frontend models and API contracts.
- Tauri can host the frontend in a desktop window and supports native window behavior.
- The same shell can potentially provide a main window, tray/background behavior, and an optional overlay.

Questions to verify:

- Windows packaging and updater strategy.
- How background processes are managed.
- Overlay behavior with FC 26 display modes.
- Whether the backend is a separate local process or integrated through Tauri commands.

Electron is an alternative, but Tauri is the preferred candidate to investigate first because of its lighter desktop-runtime model. This is a design preference, not a benchmark conclusion for this exact app.

## 9.2 Backend candidates

### Option A — Java + Spring Boot

**Why choose it:**

- Mature ecosystem for structured business applications.
- Strong Dependency Injection and modular organization.
- Mature persistence, transactions, validation, scheduling, and web APIs.
- Good fit for a domain-heavy Career World Engine.
- Valuable real-world practice for Java/Spring Backend Engineering.

**Trade-offs:**

- JVM runtime and memory overhead.
- Startup and packaging may be heavier than a small Go service.
- Potentially more framework/runtime than a single-user local companion strictly needs.

**Best when:** architecture depth, maintainability, and learning Spring are major priorities; resource consumption is acceptable.

### Option B — Go (for example, Chi or Gin)

**Why choose it:**

- Small, efficient local services.
- Fast startup and relatively low resource use.
- Straightforward single-binary deployment options.
- Strong standard library for networking and background services.
- Good fit for a persistent local agent and event ingestion.

**Trade-offs:**

- Less batteries-included application framework functionality than Spring Boot.
- Some application abstractions and conventions may need to be designed explicitly.

**Best when:** product simplicity, low overhead, deployment, and a continuously running local service are top priorities.

### Option C — C# + ASP.NET Core

**Why choose it:**

- Strong performance and mature web/backend stack.
- Natural fit with Windows desktop and Windows service patterns.
- Built-in dependency injection and hosted/background services.
- Good data access ecosystem, including Entity Framework Core.
- Self-contained deployment options can be evaluated.

**Trade-offs:**

- A new ecosystem to learn if the current foundation is mostly Java.
- Should be selected for product/engineering fit, not only because the target OS is Windows.

**Best when:** Windows integration, background services, and a mature backend ecosystem are important.

### Option D — Python + FastAPI

**Why choose it:**

- Fast prototyping.
- Strong AI / data ecosystem.
- Pydantic validation and convenient API development.
- Useful if data analysis or model experimentation becomes a major part of the product.

**Trade-offs:**

- Packaging and long-running local-agent management need deliberate design.
- Not automatically the best choice for a low-overhead Windows background service.

**Best when:** rapid experimentation and Python-based data/AI tooling dominate.

### Option E — Rust + Axum

**Why choose it:**

- Strong performance and control over memory/resource behavior.
- Good fit for low-level system integration.
- Tauri itself uses Rust internally.

**Trade-offs:**

- Higher learning and implementation complexity.
- Not clearly necessary for the main business/domain logic.

**Best when:** low-level integration or strict resource/control requirements justify the additional complexity.

## 9.3 Backend comparison at a glance

| Criterion | Spring Boot | Go | ASP.NET Core | FastAPI | Rust / Axum |
|---|---|---|---|---|---|
| Domain/business architecture | Excellent | Good | Excellent | Good | Good, more manual |
| Local-agent resource profile | Heavier | Strong | Good | Moderate | Strong |
| Startup / simple packaging | Moderate | Strong | Good, deployment-dependent | Moderate | Strong |
| Background services | Excellent | Excellent | Excellent | Good | Good |
| AI ecosystem convenience | Good | Good via APIs | Good | Excellent | Good via APIs |
| Development complexity | Moderate | Low–moderate | Moderate | Low–moderate | High |
| Existing learning value | High if studying Spring | New language | New ecosystem | Existing Python may help | New and more complex |

This table is qualitative, not a benchmark. Real performance should be measured with a small prototype on the target PC.

## 9.4 Database

### SQLite — preferred for the first local version

- No separate database server.
- Simple local persistence and backup.
- Fits a single-user desktop-first MVP.
- Can store career state, event history, storylines, and AI memory.

### PostgreSQL — possible later, not needed by default

Consider only if the project evolves toward multi-user/cloud features, concurrent remote clients, or more demanding data operations. Do not introduce a server database just for architectural decoration.

## 9.5 AI integration

Use an LLM provider abstraction rather than hard-coding the whole app to one model/vendor.

Potential responsibilities:

- Question generation and dialogue.
- Press conference follow-ups.
- News article / headline generation.
- Sporting Director explanations.
- Narrative summaries.
- Retrieval over relevant career memories.

Important design points:

- Backend prepares structured context; do not send the entire career history with every request.
- Use structured outputs for important decisions/events.
- Validate model output before persisting it.
- Track usage and cost.
- Handle network/API failure without breaking career data collection.
- The app should continue collecting and storing data even when the AI provider is unavailable.

Local LLM support can be investigated later; it is not a V1 requirement.

## 9.6 Avoid premature multi-language architecture

The Lua collector is likely unavoidable if Live Editor is the chosen integration, and Tauri uses Rust internally. That does **not** mean the main backend also needs to be Rust or that the project should use five languages.

Prefer:

- Lua only at the game integration boundary.
- One primary backend language.
- TypeScript for the UI.
- Tauri/Rust only as required by the desktop shell.

Do not split the backend into microservices for the MVP. Start with a **modular monolith**.

---

# 10. Initial MVP recommendation

Do not attempt all departments immediately. First prove the automatic data path, then build one complete experience on top of it.

## MVP stage 0 — Technical spike: prove the connector

Goal: confirm that FC 26 Manager Career data can be collected automatically and reliably enough to support the product.

Checklist:

- [ ] Re-check the current FC 26 Live Editor version and supported game build.
- [ ] Inspect its Lua API and scripting/autorun mechanism.
- [ ] Confirm whether the suspected career event hooks still exist and what they actually expose.
- [ ] Determine how to detect game launch and career load.
- [ ] Extract a basic career snapshot without modifying game state.
- [ ] Extract club identity and squad information, if available.
- [ ] Capture at least one finished match and its result automatically.
- [ ] Investigate transfers and injuries as separate data fields/events.
- [ ] Confirm whether the same script can distinguish multiple career saves.
- [ ] Measure CPU/RAM impact while FC 26 is running.
- [ ] Test after restarting the game and resuming the career.
- [ ] Record which fields are confirmed, inferred, or unavailable.

**Success criterion:** launch the game, load the Manager Career, play/finish a match, and see the new match data arrive in a local structured store without pressing an import/sync button or entering anything manually.

## MVP stage 1 — Reliable local data pipeline

- [ ] Game process detection.
- [ ] Career/session detection.
- [ ] Connector-to-bridge data transport.
- [ ] Stable normalized internal schema.
- [ ] SQLite persistence.
- [ ] Event deduplication and idempotency.
- [ ] Snapshot reconciliation after missed events/restarts.
- [ ] Multiple career profiles.
- [ ] Basic logs and diagnostics.

## MVP stage 2 — Career World Engine

- [ ] Career state manager.
- [ ] Append-only event ledger.
- [ ] Rules / consequence engine.
- [ ] Storyline state and lifecycle.
- [ ] Manager statement / promise memory.
- [ ] Data provenance and confidence labels.

## MVP stage 3 — First compelling AI experience

Recommended first vertical slice:

1. Automatically collect club, squad, fixtures, and match results.
2. Detect a completed match and update the career history.
3. Generate a grounded post-match news story.
4. Trigger a contextual press conference with a journalist persona.
5. Save the manager's answer and let a later press conference refer to it.

This proves automatic ingestion, persistent memory, rule-based triggers, AI dialogue, and the user experience in one flow.

Then add Sporting Director as the next department.

## MVP stage 4 — Desktop UX

- [ ] Main dashboard.
- [ ] Background Agent.
- [ ] System tray and connection status.
- [ ] Notifications for meaningful events.
- [ ] Career timeline.
- [ ] AI Media Room.
- [ ] Sporting Director.
- [ ] Optional overlay prototype.

---

# 11. Data model — first-pass concepts

This is conceptual, not a finalized database schema.

| Entity | Purpose |
|---|---|
| `CareerProfile` | One Manager Career / save identity |
| `Club` | Current club context |
| `Season` | Season and competition context |
| `Player` | Player identity and collected attributes |
| `Fixture` | Scheduled match |
| `MatchResult` | Completed match and available statistics |
| `Transfer` | Completed transfer or observed transfer event |
| `Injury` | Injury information when exposed |
| `ObservedEvent` | Immutable fact observed from FC 26 |
| `SimulatedEvent` | Event created by TOUCHLINE rules |
| `CareerSnapshot` | Point-in-time normalized state |
| `Storyline` | Persistent narrative with status and references |
| `Character` | Journalist, owner, Sporting Director, rival manager, etc. |
| `Conversation` | Dialogue sessions with a character/department |
| `ManagerStatement` | Promise, quote, position, or decision made by the manager |
| `Memory` | Retrieved facts and summarized context for AI |
| `ReputationState` | TOUCHLINE-simulated reputation values |

Important: preserve the original source and source event IDs where possible. This makes it possible to explain why a generated story appeared.

---

# 12. Risks and open questions

## Technical risks

- Live Editor compatibility may change after FC 26 updates.
- The available Lua API may not expose every desired field.
- Event hooks may be incomplete or fire at unexpected times.
- Some information may only be visible in a save snapshot.
- Save-file formats may be undocumented or unstable.
- Overlay behavior may differ between Borderless and exclusive Fullscreen.
- AI API latency, cost, or network failure must not block data collection.
- The connector must not corrupt saves or alter gameplay.

## Product risks

- Too many generated stories can feel repetitive or fake.
- AI characters may contradict each other without a shared state.
- Generated board/dressing-room mechanics could become arbitrary if not tied to rules.
- A dashboard alone is not a sufficient differentiator; the persistent simulation is.
- Collecting more statistics does not automatically make the career feel more alive.

## Questions to answer when restarting the project

### Integration

- [ ] What is the current maintained Live Editor project/version?
- [ ] Does it support the installed FC 26 build?
- [ ] Which career callbacks and data structures are actually exposed?
- [ ] Can Lua scripts automatically run when the game/career loads?
- [ ] What is the safest reliable method to emit data to a local process?
- [ ] Which events are real callbacks, and which must be inferred from snapshots?
- [ ] Is a save parser viable as fallback?

### Backend

- [ ] Spring Boot, Go, or ASP.NET Core?
- [ ] Is the background agent the backend itself, or a separate lightweight process?
- [ ] Local HTTP, WebSocket, named pipe, or file-based bridge?
- [ ] How will the backend recover if the game crashes or an event is missed?

### Desktop experience

- [ ] Tauri 2 confirmed, or another desktop shell?
- [ ] Is the overlay necessary for V1, or a later enhancement?
- [ ] What should run in the system tray?
- [ ] Should AI features be available while the game is closed?

### AI and simulation

- [ ] Which LLM provider/model?
- [ ] Cloud API first, or local model support?
- [ ] Which simulated values should exist (board confidence, manager reputation, morale)?
- [ ] How should user answers influence TOUCHLINE state?
- [ ] What is the memory retrieval strategy?

### Product scope

- [ ] Is the first AI department Media Room or Sporting Director?
- [ ] Which data fields are essential for the first useful experience?
- [ ] What is the minimum acceptable automatic-sync reliability?

---

# 13. Current decisions vs. unresolved choices

## Agreed direction

- [x] The project is centered on FC 26 Manager Career.
- [x] The concept is bigger than a dashboard or basic chatbot.
- [x] TOUCHLINE is a working name for an AI-powered career-world layer.
- [x] No manual career-data entry should be required.
- [x] No manual import/sync button should be part of the normal workflow.
- [x] Automatic data collection is the first major technical milestone.
- [x] Main product should be desktop-first, not a conventional web app.
- [x] An optional overlay is desirable.
- [x] Initial integration should be read-only.
- [x] The Career World Engine should be shared by all AI departments.
- [x] Facts, inferences, and simulated events must be distinguished.
- [x] Prefer a modular monolith over premature microservices.

## Not decided yet

- [ ] Final backend language/framework.
- [ ] Final desktop shell and overlay implementation details.
- [ ] Exact FC 26 data connector and the fields it can collect.
- [ ] Whether Save Watcher is included in V1 or kept as a fallback.
- [ ] LLM provider/model and cloud vs. local inference.
- [ ] Final V1 department list.
- [ ] Whether PDF documentary export is in the first release.

---

# 14. Recommended restart plan — when there is time again

Do not start by designing every screen or implementing every AI character.

Start in this order:

1. **Research the connector:** inspect the latest FC 26 Live Editor / Lua API and confirm compatibility.
2. **Build a tiny read-only proof of concept:** game/career detection and one automatically collected match result.
3. **Prove reliability:** restart the game, load the save again, and verify that the collector resumes without manual synchronization.
4. **Define the normalized event schema:** separate game-observed facts from TOUCHLINE simulations.
5. **Choose the backend language using a small prototype:** measure startup, RAM, packaging, and development complexity for Go vs. Spring Boot vs. ASP.NET Core.
6. **Build the local event pipeline and database.**
7. **Build one vertical slice:** match ends → data updates → news story appears → journalist asks a contextual question → the answer is remembered next time.
8. Only then expand into Sporting Director, Boardroom, Dressing Room, Rivalry, Tactical Intelligence, and Documentary.

> [!tip] The one thing to remember
> **The hardest and most important part is not the AI. It is reliable, automatic, structured access to the Manager Career.** If that works, the rest of TOUCHLINE becomes an achievable product-engineering problem. If it does not, all the AI features will be built on manual inputs or unreliable assumptions.

---

# 15. Research leads from the earlier discussion

These are starting points to re-check when development resumes; do not assume they remain current or compatible.

- [FC 26 Career Analyst / Career Mode Companion on GitHub](https://github.com/vladislavangelovski/fc26-career-mode-companion) — a related project discussed as an example of automatic career-data export and analytics. Inspect its current status, implementation, data fields, and dependencies before reusing any ideas.
- [Tauri documentation](https://tauri.app/) — desktop shell and native window capabilities.
- [Spring Boot documentation](https://spring.io/projects/spring-boot) — Java backend candidate.
- [Go documentation](https://go.dev/doc/) — Go backend candidate.
- [ASP.NET Core documentation](https://learn.microsoft.com/aspnet/core/) — C# backend candidate.
- [FastAPI documentation](https://fastapi.tiangolo.com/) — Python backend candidate.
- [Axum documentation](https://docs.rs/axum/latest/axum/) — Rust backend candidate.

For FC 26 Live Editor and career save parsing, search for the current maintained repositories and documentation at the time of development. Validate compatibility with the exact installed game build. Do not treat a third-party connector as a stable official API.

---

## Final reminder

This project is intentionally on hold until there is enough time to do it properly. Keep this note as the product/technical source of truth, and when returning to it, begin with **Milestone 0: prove automatic read-only career data collection**.
