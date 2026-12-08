# Wizard: guided type and color selection

Run this when the skill is invoked with no request (for example `/diagram-design` and Enter), or when the user asks for a wizard, a menu, or help choosing a diagram type. It asks a few short questions, then hands off to the normal flow in SKILL.md. When the user's first message already names a type and the content, skip the wizard.

## How to ask

- **Use the host's multiple-choice tool when it has one** (in Claude Code, `AskUserQuestion`). It shows at most four options per question and always adds a free-text "Other" answer, so the steps below are cut to fit four.
- **Without such a tool,** print the options as a numbered list and ask the user to reply with a number or a name. One step per message.
- Every step accepts free text. If the user types a type name, a description, or "you pick", take it and move on. Never make them go back through a menu they've answered.
- Keep each question to one line. Show the one-line description beside each type so the user can choose without knowing the names.

## Step 1: What kind of diagram?

Ask "What do you want to show?" with four options:

| Option | Description shown to the user |
|---|---|
| **Systems & software** | How software is built, deployed, and talks to itself |
| **Processes & workflows** | Who does what, in what order, and where it goes wrong |
| **Data & charts** | Numbers: comparisons, trends, shares, flows |
| **Plans, strategy & structure** | Time plans, positioning, hierarchies, physical objects |

If the user answers "Other" with a description, pick the closest type with the selection table in SKILL.md §3, name it, and go to Step 3.

## Step 2: Which type?

Show the types of the chosen family as a numbered list (the lists are longer than four, so use a numbered message even when a choice tool exists). Each line: number, type name, the description. The user replies with a number or name.

**Systems & software**

1. Architecture: components and their connections in one snapshot
2. Architecture delta: what changes between a before and an after
3. IT current-state: today's legacy landscape by department or phase
4. Deployment: where software runs: zones, hosts, replicas, ports
5. Dependency graph: what depends on what, including cycles
6. Sequence: messages between actors over time
7. State machine: states, transitions, and guards
8. ER / data model: entities, fields, relationships
9. Database schema: tables, column types, keys, indexes
10. UML class: classes, operations, inheritance
11. Data flow: who does what at each pipeline step
12. High-Level: an end-to-end data stack on a cluster
13. Medallion: data tiers by quality (bronze, silver, gold)
14. DP integration: data platform sources, core, consumers
15. DP security matrix: who may access which component
16. Git graph: branches, merges, releases, hotfixes
17. Packet structure: bit fields of a packet or header
18. Event modeling: commands, events, and read models by stage

**Processes & workflows**

1. Flowchart: decision logic with branches
2. Swimlane: a process across teams, with handoffs
3. Process: a multi-actor sequence with data handoffs
4. Steps: a short numbered method
5. Loop: a cycle where the last step feeds the first
6. User journey: what a person does and feels, stage by stage
7. Service blueprint: customer actions vs what happens backstage
8. Kanban: work in progress by state, with limits
9. Procedure chart: people and paperwork through an administrative procedure
10. Fishbone: causes of one problem, grouped
11. Requirement traceability: requirements linked to design and tests
12. SBGN: a biological process

**Data & charts**

1. Bar chart: compare amounts across categories (also dumbbell)
2. Line chart: trends over time (also slopegraph, ridgeline, streamgraph, bump)
3. Scatter plot: two variables (also bubble, beeswarm, box plot)
4. Waterfall: a start total bridged to an end total
5. Treemap: parts of a whole by size (also marimekko)
6. Heatmap: a grid where shade shows the value
7. Sankey: a quantity splitting and merging across stages
8. Radar / spider: several items scored on 3 to 5 criteria
9. Polar chart: one series around a cycle (months, hours)
10. Unit grid: one whole counted in 100 equal units
11. Venn: overlap between sets
12. Pyramid / funnel: ranked levels or conversion drop-off

**Plans, strategy & structure**

1. Timeline: events in time
2. Gantt: tasks and phases on a calendar
3. Schedule network: task order, critical path, float
4. Story map: user stories sliced into releases
5. Quadrant: items on two axes (impact vs effort)
6. Wardley map: a value chain against evolution
7. Tree: parent and children
8. Org chart: teams, reporting, escalation
9. Nested: hierarchy shown as containment
10. Layer stack: stacked levels of abstraction
11. Exploded axonometric: an object's parts pulled apart
12. Axonometric plan: a floor or site seen from above at an angle

When the type has named variants (shown in brackets above), ask which one in the same message only if the user's content doesn't already decide it; the plain type is the default.

## Step 3: Colors

Ask "Which look?" with four options:

| Option | What happens |
|---|---|
| **Standard** | The active skin: the default palette, or the brand or profile already set up for this project |
| **Dark** | The minimal dark variant (`assets/template-dark.html`) |
| **White background** | Pure white paper, same colors otherwise ([style-guide.md § White background](style-guide.md#white-background-opt-in)) |
| **Print, black and white** | Grays, dashes, and hatching for a monochrome printer ([style-guide.md § Print skin](style-guide.md#print-skin-opt-in-black-and-white)) |

Mention under the question: "Or type a website URL to match your brand." A URL answer runs [onboarding.md](onboarding.md), including its trust question, then continues with Standard.

This answer settles the SKILL.md §0 style-guide gate for this diagram: don't ask the brand question again, except that **Standard** in a project whose style guide is still the shipped default may offer to save a profile afterwards, per [profiles.md](profiles.md).

## Step 4: Size

Ask "Where will it go?" with four options, mapped to the size presets in [output-spec.md](output-spec.md):

| Option | Preset |
|---|---|
| **Document or web page** | `doc-inline` (default) |
| **Slide** | `slide-16x9` |
| **Printed page** | `print-a4-landscape` (`print-letter-landscape` if the user says Letter) |
| **Social post** | `social-og` |

When Step 3 was **Print, black and white**, recommend **Printed page** first.

## Step 5: Content

Ask in plain text: "What should it show? List the parts and how they connect, paste notes, or point me to a file." This is free text, never a menu.

Then continue with the normal flow: state the plan (type, look, size, anything the budget will cut) per SKILL.md, draw, and run the checks. At the end, tell the user the one sentence they could type next time to skip the wizard, for example: *"Make a swimlane of our order process, print-friendly black and white, for an A4 page."*
