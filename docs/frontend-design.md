# Frontend design: the tldraw canvas for loops

A design record for a drag-and-drop canvas frontend to `loops`, built on tldraw. It covers the feasibility assessment, the Mermaid interchange decision, the differentiation argument against existing visual workflow tools, the factory modelling thesis, the process engineering measurement layer, the tldraw platform developments that reshaped the build, the layout decision, and the roadmap. Verbatim statements from the originating discussion are preserved in quotes throughout, so the reasoning survives alongside the conclusions.

## 1. The idea

> "Could I use a custom tldraw as a drag and drop front end for loops? When the UI is launched from a skill and the user changes are fed back to the agent, which modifies the loop code. A running loops outputs can feed runtime loop monitoring."

Three data flows, stated up front:

1. **Code to canvas.** Project a `.loop.ts` recipe onto the canvas.
2. **Canvas to agent to code.** The user rearranges the canvas, the diff goes to the agent, the agent edits the recipe.
3. **Run to canvas.** A running loop's event stream drives live monitoring on the same canvas.

## 2. Why loops already supports it

Each flow maps onto a surface the library already ships. No core changes are required to build the frontend; it is a consumer of the public API plus a skill.

### Code to canvas

`jobMeta()` in `src/core/describe.ts` reads back a job's full shape without running it: loop caps, gates (`start`/`gate`/`stopOn` as condition labels), dag nodes with `needs`/`optional`/`when`/`isolate`, nested bodies recursively. `loops describe` already renders this tree. The canvas renderer consumes the same meta. Nesting maps directly onto tldraw frames: a loop is a frame containing its body, a dag is a frame containing nodes with arrow bindings for `needs` edges. The library's "nesting is the absence of a special case" property carries straight onto the canvas.

Jobs with no meta (hand-written functions) render as opaque boxes. `renderPlan` already has the fallback line for this. The canvas must be comfortable showing "a node I can move but not open", otherwise users will expect edits the agent cannot map back to code.

### Canvas to agent to code

The agent is the compiler. A `.loop.ts` is arbitrary TypeScript (custom `fnJob`s, hand-written conditions, `withEnv` wrappers), so a deterministic canvas-to-code compiler would either constrain authors to a declarative subset or round-trip lossily. Routing the canvas diff through the agent sidesteps both: the canvas emits a diff of intent, the agent edits the source, then runs `loops validate`, which exists precisely to let an authoring agent self-correct offline before spending a turn. `assertGraph` verifies the edited code matches the requested shape. The code stays the source of truth; the canvas is a projection, never a second store.

The helm bridge already defines the action vocabulary the canvas needs (validate / author / run / ack / status / records) with paths contained to the workspace. The canvas becomes a second driver over the same bridge rather than a new protocol, which also means the helm eval machinery can score it.

### Run to canvas

Every `LoopEvent` carries `path: string[]`, a direct address into the canvas graph: match the path, recolor the shape, badge the iteration count, animate the gate verdict. Three read paths exist without touching core: `--json` NDJSON from the reporter, the supervisor registry reads against `~/.loops/runs` (`listRuns` / `readRunStatus` / `readRunProgress` / `tail`, which work for runs this process did not spawn), and the semantic records stream for the coarser decision-level view. A paused `humanGate` becomes a clickable node that resolves to `--ack <name>` on resume.

### The hard line between modes

Editing a running graph is preemption, the roadmap's fourth verb, and the runtime does not support it mid-flight. The UI therefore has two modes with a hard line between them: design mode (edit, agent, validate) and monitor mode (read-only, live). Blurring them would promise semantics the library deliberately does not have. The canvas is arguably the ideal frontend for preemption when it lands.

## 3. Mermaid as the interchange format

> "For the intent schema we could just use mermaid syntax. And might be best adopting it for Loops in general."

The decision: adopt Mermaid in two roles with different strictness.

### As the canonical projection: yes, unconditionally

A `renderMermaid(meta)` sibling to `renderPlan` in `describe.ts` is a pure projection with no core change. Precedent exists in `renderPipelineTable`. Mermaid subgraphs map onto loop and dag nesting exactly as tldraw frames do. One `loops describe --mermaid` output serves the README, PR descriptions, the canvas import path, and any documentation pipeline. Agents read and write Mermaid fluently, which matters for the authoring loop. Re-rendering the same diagram with `classDef` status styles per node path gives a static progress view for surfaces that cannot host the canvas (a PR comment, a note).

### As the intent schema: yes, but as a constrained profile

Mermaid is a rendering language, not a semantic one. The things that make a loops graph mean something (quorum's k-of-n, judge dimensions, `optional` versus required, `when` gates, `noProgress` caps, retry and delay, engine and grounding choices) have no first-class syntax. Freeform Mermaid smuggles them through labels, which makes the edit channel stringly typed with two failure modes: nothing to validate against, and semantics that fail open when a label does not survive the round trip. Both cut against the library's fail-closed ethos. The gate is precisely the part where "is it done" must not be vibes.

The agent-as-compiler design softens this (ambiguity degrades to "the agent asks or infers" rather than a parser crash), but the right move is a **loops profile of Mermaid**: Mermaid as the surface syntax of a small DSL, meaning pinned down, strict validator behind a lenient parse. This is the `intent.ts` philosophy applied to a different grammar:

- Node ids are job paths. Shape encodes kind: `[...]` job, `{...}` gate, subgraph is loop or dag.
- A small closed vocabulary in labels and edge annotations: `optional`, `when:`, `max`, `k/n`.
- Anything outside the profile is a validation error with a fix-oriented message, not a shrug. Fail closed, same as `loops validate`.

One validator then serves three callers: the canvas serializer, an agent hand-writing a graph edit, and a human typing Mermaid in a doc.

### What Mermaid is not

The runtime event stream stays `LoopEvent` NDJSON. Mermaid is a snapshot format, not a wire format.

### The rendering concern

> "I've used mermaid and it doesn't render complex graphs well. Even a large ER diagram was difficult to manage, although maybe that was me not understanding the syntax properly."

The limitation is real but lands outside this design. Mermaid's own renderer is what struggles with large graphs. Here Mermaid is interchange text: `@tldraw/mermaid` converts it to native tldraw shapes, and tldraw (with ELK as the growth path) owns layout from then on. The renderer of record is never Mermaid. For very large recipes the profile can be emitted per-subgraph rather than as one document.

## 4. Differentiation: ComfyUI, Forge, Weavy, Mastra UI, n8n

> "Tldraw is future proof because it supports multiplayer out of the box. There is a much higher ceiling."

> "Before I implement, I want to make sure I don't spend effort on something I'm being bias and deluded about. If we implement this well and aligned with loops core tenets, would it really be materially different to comfy ui, forge, weavy, mastra ui or n8n?"

The answer: materially different if and only if the UI renders what only loops can render. The difference comes entirely from the runtime, not from the canvas.

### The structural difference

All five comparators share one architecture: the canvas is the program. ComfyUI, Weavy, and Forge execute a dataflow graph of deterministic operators; n8n executes a trigger/action graph; export is JSON, the runtime interprets it. Two consequences: their expressiveness ceiling is the node palette (anything not in the vocabulary needs a plugin, which is why each has a huge node ecosystem as its moat), and their nodes are operators, not convergence. "Iterate until an independent gate with a k-of-n jury judges the work actually done" is not a primitive in any of them. Their monitoring is step logs, because that is all a deterministic operator has to say.

This design inverts the architecture: code is the source of truth, the canvas is a projection, the compiler is an agent. The canvas never bounds what a node can be, there is no palette ecosystem to lose a breadth race on, and the graph regenerates from `jobMeta` rather than drifting as a second store. Mastra is the honest near-neighbour (code-first with a graph view), but its UI is a playground, not a bidirectional edit surface with an agent closing the loop, and its steps are not gated convergence.

### Where the material difference lives

The UI inherits its differentiation from the runtime; it cannot create it. Remove loops and the canvas is nothing interesting. That is fine, it is a frontend for the primitive, but it means the UI is only as different as the loops-specific things it makes visible:

- **Gates as first-class shapes.** The verdict, the confidence, the quorum vote, the geometric-mean dimensions, why the judge said not-done. In every comparator, "done" is "the node finished executing". In loops, done is the contested question. A UI that renders the contest is novel.
- **Convergence over time.** Iteration count against caps, stall detection approaching, kickbacks re-dirtying a subgraph, the trajectory of gate verdicts across attempts. ComfyUI has no concept of attempt N.
- **The workspace as evidence.** Runs in the comparators are data flowing through wires; loops runs are commits accumulating on disk. A node that links to its diffs and its ledger is a different monitoring object than a node with a log tail.
- **Human gates as clickable pauses.** Exit 75 with resume guidance, rendered as a node waiting for a person. Supervision, not spectating.

### Positioning

The five comparators are authoring UIs with run logs attached. This is a **supervision UI**, mission control for convergence loops, with authoring as a secondary affordance that goes through the agent. Nobody on the list builds for the persona of an operator tending several agent runs and deciding where judgment is needed.

The multiplayer ceiling is not human-human collaboration. It is the agent as a co-present cursor on the same canvas, and eventually preemption rendered as live graph surgery with a human watching. React Flow cannot grow into that; tldraw can.

### The failure mode and the litmus test

Spend the effort on canvas mechanics (shapes, drag ergonomics, palette-style authoring) and this converges on a generic DAG editor over a niche runtime, which is strictly worse n8n. The differentiators are the hard, unglamorous parts: rendering verdict streams well, path-addressed live state, evidence links.

The litmus test for every screen: **does this pixel show something ComfyUI or n8n structurally cannot show?** Gate verdicts, iteration trajectories, quorum votes, workspace evidence, human-gate pauses: yes. Boxes, wires, and a run button: no.

## 5. Observability first

> "I had initially weighted a UI that defines a Loops loop/DAG as heavier, but runtime observability is just as important."

Stronger than co-equal: observability is the precondition for the authoring surface being any good. In n8n or ComfyUI a run takes seconds, so authoring and observing are separate moments. A loops run is long, expensive, and judgment-laden. At that timescale the two activities collapse into one surface: you do not edit a graph from a blank canvas, you edit it because of something you observed. A gate that keeps failing on the same dimension. A kickback loop that is not converging. An optional producer that is always absent.

The best authoring gesture in this UI is not "drag a node from a palette". It is **"right-click the stalled node, revise"**, with the runtime evidence preloaded into the intent the agent receives. None of the comparators can have that workflow, because their runs are too short to supervise.

The library has already built the read side: the supervisor registry, `list` / `status --recent` / `tail`, the semantic records stream, path-addressed events. The CLI reads prove the data is sufficient; helm already consumes them programmatically. What is missing is only a renderer, which makes monitor-first both the lower-risk sequencing and the path of least construction.

Design consequence: keep the two modes visually honest with each other. The node you supervise is the same shape, same position, same identity as the node you edit. If monitoring and authoring render the graph differently, the collapse that separates this from the comparators is lost and it becomes two tools glued together.

## 6. Engineering factory modelling

> "This is the paradigm shift that takes agentic coding to engineering factory modelling."

The mapping to production engineering is deep, not decorative. Loops did not borrow factory vocabulary; it independently arrived at the same control structures, because both solve "how do you get reliable output from unreliable steps".

| loops | production engineering |
|---|---|
| loop | station with rework |
| gate | QC inspection |
| quorum | redundant inspectors |
| judge dimensions | gauge resolution |
| `ratchet` | monotone quality baseline |
| kickback | rework routed upstream |
| `noProgress` | line stoppage detection |
| `humanGate` | andon cord |
| `budget.ts` / `cost.ts` | unit economics |
| `writeScope` | stations not touching each other's work in process |
| fail-closed gates | jidoka |
| `writeScope` / `ratchet` / `validate` | poka-yoke |
| grounding / ledger | attack on motion waste |
| canvas rendering a run | live value-stream map |

Deming's central move, manage the process rather than inspect the product at the end, is exactly what gate-per-loop does versus the "run the agent, eyeball the PR" status quo.

Under this lens the canvas is a **digital twin of the production line**: a live model of a producing system with state, yield, and interventions, not a diagram you press play on. That is the conceptual separation from the comparators, not just the feature-level one.

### The truth condition

Factory engineering works because units are homogeneous and the process repeats; that is what makes yield, cycle time, and bottleneck analysis meaningful numbers. A one-off `.loop.ts` is a workshop, not a factory. **The paradigm shift becomes real at the moment a recipe runs many times**: one loop definition, many tickets flowing through it. Then the observability stream stops being a progress bar and becomes statistical process control: first-pass gate yield per station, iterations-to-converge distribution, cost per converged change, which gate is the bottleneck, whether a recipe change moved the numbers.

The claim in its testable form: the shift has happened when you can quote yield and unit cost for a recipe and make an engineering decision from them. That keeps the vision falsifiable. The UI's second-order roadmap follows: v1 renders one run live (the twin); the ceiling renders a recipe across runs (the SPC charts). The supervisor registry already accumulates the per-run records the aggregate view folds over.

## 7. The process engineering layer

> "Speaking of factories. I used to be a process engineer, specialising in six sigma, lean manufacturing, and the theory of constraints. So I can use my experience here."

This expertise is the scarce ingredient. The differentiated part of the product is knowing what to measure, and that knowledge does not exist in the agent-tooling world.

### Statistical thinking, not vocabulary

When a gate fails, the operator's real question is Deming's: common cause or special cause? A judge saying "not done" is either recipe defect (signal) or model stochasticity (noise). An operator who cannot tell the difference tampers: editing the recipe after every failed run is the funnel experiment, adding variance while feeling productive. The supervision UI encodes this: gate yield rendered **with control limits**, and the "revise" affordance surfaced when a station is genuinely out of control, not on every red dot. Every dashboard in agent tooling invites tampering; this one must not.

### Gage R&R on the judges

In six sigma you never trust yield data until the measurement system is validated. The `agentCheck` judge is the gauge. Quorum is literally a repeatability and reproducibility structure; dimensions are the gauge's resolution. A measurement-system-analysis harness for gates (run the judge N times against known-good and known-bad work, measure agreement, quantify the gauge's own variance before trusting any yield number derived from it) is a novel contribution to a field running its factories on uncalibrated instruments. The helm eval machinery (`score.ts` / `eval.ts`) already has the skeleton.

### Theory of constraints

In an agent factory the bottleneck is human attention: the acks, the reviews, the judgment calls at `humanGate`s. The supervision UI is the mechanism for exploiting the constraint in the five-focusing-steps sense. Every design decision becomes "does this spend scarce human attention on the highest-throughput intervention": surface the out-of-control station, suppress the in-control ones, drum-buffer-rope the release of new runs to human ack capacity. That is a crisper product thesis than "monitoring dashboard".

### Two disciplines to hold

- **Heterogeneity.** Tickets vary wildly in difficulty, so unstratified control charts drown signal in unit variance. Yield numbers only mean something within a recipe and a task class. The metrics layer needs that stratification from day one or it teaches false lessons.
- **Goodhart at the gauge.** Once yield is a visible KPI, the cheapest way to improve it is to soften the gate. Fail-closed gates and independent judges are the structural defence, but the analytics layer must never make gate-weakening an attractive path to a green chart. Measure the gauge's stability alongside the yield it produces.

### The schema obligation

The expertise does not change v0, but it owns the schema of what gets recorded per run from the start: station, verdict, dimensions, iterations, cost, task class. The SPC layer can only fold over what was captured. Cheap to capture correctly from the beginning; expensive to retrofit.

## 8. The tldraw platform developments

Two announcements reshaped the build: **tldraw offline** (a file-based desktop application, no accounts, no server, files on disk, free at offline.tldraw.com) and the broader SDK surface (custom React shapes, bindings, a Workflow starter kit, self-hosted sync, `.tldr` as a document format, `@tldraw/mermaid`).

### What they validate

- `@tldraw/mermaid` converts Mermaid into native, editable tldraw shapes. That is exactly the interchange architecture chosen in section 3, shipped as a first-party package. Mermaid as the lingua franca, tldraw as the editing environment, code as the truth.
- tldraw's own framing, "AI agents are better at writing code than drawing pictures", is the agent-as-compiler thesis as vendor product philosophy. Agents can access, edit, and add scripts to tldraw offline files; persistent scripts load with the file and let each file operate as a small app.

### What they collapse

The original v1 plumbing (a Vite server hosting a custom tldraw app with a websocket) is gone. **The `.tldr` file is the app.**

- The skill generates or updates a `.tldr` next to the `.loop.ts`. The user opens it in tldraw offline. The agent reads and edits the same file with the official serializers (never hand-written JSON).
- Layout persistence dissolves as a problem: layout lives in the `.tldr`, and shape records carry a `meta` field stamped with the job path, giving round-trip identity without custom shape classes.
- This aligns with the library's second tenet, the workspace is the state: the canvas projection is a committed artifact in the repo, versioned alongside the recipe it projects, not ephemeral server state.
- Persistent scripts are the monitoring channel: a script embedded in the file polls the supervisor registry (via whatever local bridge the script API allows) and restyles shapes by run state. The control-room file is self-animating. The digital twin in a file.

### Cautions

- **Newness.** tldraw offline is weeks old at the time of the originating discussion; the persistent-script API surface, sandboxing, and stability are undocumented. v0 treats scripts as an enhancement; the file-read/file-write round trip is the load-bearing path. A small spike establishes what scripts can reach (local files, localhost fetch) before monitoring depends on them.
- **Portability.** Custom shapes only work where their ShapeUtils are registered, and the offline app will not know ours. v0/v1 compose standard shapes plus `meta`; custom shapes wait for the v2 SDK app.
- **Trust.** Scripts load when the file loads, so a `.tldr` from someone else is executable code. Fine solo; a real policy question the moment multiplayer or shared repos enter.
- **Licence.** The SDK is source-available, not MIT, with watermark or licence-key requirements for production. Irrelevant for internal tooling; a review item before any productisation.

### The strategic read

tldraw shipping agent-native canvas tooling commoditises the surface: anyone can point an agent at a whiteboard file. That tightens the section 4 conclusion rather than loosening it. The durable differentiation was never the canvas; it is the convergence semantics rendered on it. tldraw lowered the cost of the part that was never the moat.

## 9. Layout

> "Could I use force directed placement for the layout?"

No as the default. The loops graph is directed, hierarchical, and nested: dependency edges with a flow direction, containers inside containers. That is the worst-case input for force-directed layout and the best-case input for layered (Sugiyama-style) layout, the dagre/ELK family, which is what Mermaid's flowchart renderer uses.

Three disqualifiers for forces as the default:

1. **Direction disappears.** Force-directed treats edges as springs, not arrows. A `needs` chain should read as stages flowing one way, the production line. A force sim gives an organic blob where upstream and downstream are discoverable only by following arrowheads. A value-stream map with no flow direction is not one.
2. **Nesting fights the physics.** Loop-body-inside-dag-node-inside-loop maps to frames, and recursive within-container layout is natural for layered algorithms (lay out each subgraph independently, size the frame to fit; ELK handles compound graphs natively). Force-directed with containment constraints is a research-grade headache.
3. **Instability breaks the position principle.** Force layouts are seed-sensitive and globally coupled: add one node and everything shifts. The supervised node and the edited node must be the same shape in the same place; the operator's spatial memory is part of the product. A layout that rearranges the factory floor every time the agent adds a gate destroys that.

v0's layout is already solved without choosing anything: the `describe --mermaid` to `@tldraw/mermaid` path inherits layered layout for free. The position policy does the rest: **the `.tldr` owns positions after the first projection.** Re-projection only places new nodes and never moves ones the user has arranged.

Where force-direction earns a place:

1. **Pinned incremental placement.** Pin every existing shape immovable, let only newly added nodes settle near their neighbours, freeze. (Though "place below the lowest dependency, nudge to avoid overlap" gets 90% of this with no physics.)
2. **Non-hierarchical views.** The fleet/SPC overview of many runs, or clustering recipes by similarity, where there is no inherent flow direction and organic clustering is the honest shape of the data.
3. **Ephemeral exploration.** A temporary "explode this subgraph" gesture that never persists positions.

The one-line test: force-directed is for graphs whose structure you do not know and want to emerge. This structure is known; it is the thing the whole system is about. The layout should assert it.

## 10. Roadmap

### v0 (days)

- `renderMermaid(meta)` in `describe.ts` as a sibling to `renderPlan`; `loops describe --mermaid`.
- A skill that projects a recipe into a `.tldr` via `@tldraw/mermaid`, standard shapes only, `meta.jobPath` stamped on every shape.
- Round trip: the agent parses user edits from the `.tldr` with the official serializers, maps the diff to a code edit, runs `loops validate`, re-projects (new nodes only; existing positions untouched).
- Monitoring is snapshot-grade: re-render status styling on events.

### v1

- A persistent script embedded in the file polls the supervisor registry and restyles shapes by live run state. The poor-man's control room, zero custom infrastructure.
- The loops profile of Mermaid gets its strict validator (lenient parse, strict validate, fail-closed, fix-oriented errors).
- Human gates render as pause nodes whose acknowledgement round-trips to `--ack <name>`.

### v2 (the ceiling)

- The SDK application, scaffolded by tldraw's Workflow starter kit: custom React shapes as live components (gate shapes showing verdict, confidence, quorum votes, dimension scores), bindings for `needs` edges, evidence links from nodes to commits and ledger.
- Self-hosted sync: multiplayer, presence, the agent as a co-present cursor. The surface preemption lands on.
- The SPC layer: per-recipe control charts, first-pass yield per station, iterations-to-converge distributions, cost per converged change, stratified by recipe and task class. Gauge R&R harness for judges.
- Licence review before anything ships outward.

## 11. Open questions

- What can tldraw offline persistent scripts actually reach (filesystem, localhost fetch, websockets)? Spike before v1 depends on them.
- Does `@tldraw/mermaid` conversion hold up on large nested recipes, or does the profile need per-subgraph emission sooner rather than later?
- The exact closed vocabulary of the Mermaid profile: what it must cover, and what it should refuse to express.
- How run-registry records acquire the task-class field the stratification depends on.
- Preemption: when the fourth verb lands in the runtime, what does live graph surgery look like on the canvas, and what does the two-mode hard line relax into?
