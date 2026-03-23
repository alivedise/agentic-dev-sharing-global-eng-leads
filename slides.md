---
theme: seriph
title: "Agentic Development Sharing"
info: |
  Sharing agentic development strategy and adoption patterns
  for global engineering leadership.
addons:
  - slidev-addon-excalidraw
drawings:
  persist: false
transition: slide-left
mdc: true
---

# Agentic Engineering Share

---

# Overview

**What's in?**
1. What we have done in agentic engineering
2. What agentic engineering may become in the future
3. Q&A

**What's not included?**
1. Technical details

> So if you hear a new term that sounds technical, it is intentional -- it is mentioned as a core concept.

---

# About Me

**Alive C. Kuo (alive.kuo@deltaww.com)** | 14+ years in software engineering

<div class="text-sm mt-4">

- **Mozilla** -- The open-source browser company, worked alongside world class industry veterans such as David Flanagan, the JavaScript Language Creator, and lots of well-known OpenSource developers.
  - Core maintainer and contributor of a large open-source project (millions of lines of code, hundreds of developers)
  - System-level engineering on a compliated software which is equivalent to an operating system, deeply involved into lots design/plan of WebAPIs(NFC, Bluetooth, Audio, BrowserAPI, ...)
  - Conference speaker
- **VIVOTEK** -- frontend architecture across multiple products, API design standardization, advanced technology exploration
- In personal time, providing: 1:1 engineering carrer advisor, technical consultant
- Focus: Web, API, Browser, Agentic Coding

</div>

---

## ADAT Formed -- Agentic Development Alignment Taskforce

<div class="grid grid-cols-2 gap-x-8 text-sm">
<div>

**What**
- An engineering working group from different background(backend, frontends) formed in Oct 2025 with SF/Diro's support
- Product context: **VORTEX** (VSAAS cloud platform)
- Mission: explore and experiment with agentic development for real product delivery

**How**
1. Training: agent fundamentals, context engineering, Claude Code in practice
2. Practice with real product features and codebase cleanup work
3. Explore workflows with agents

</div>
<div>

**What we gained and learned**
- <span style="color: #2563eb">**at least 70%+ effort reduction** on well-scoped, single-task engineering task no matter how complicated it is comparing to L1-L2.</span>
- <span style="color: #2563eb">**Zero manual coding is achievable in many areas** with proper discipline: spec-driven development, test-driven validation, and structured review.</span>
- <span style="color: #2563eb">**Document normalization** -- by adopting SDD, all documents including specs (both high-level and technical) become fully normalized -- agents need proper, clear context to produce qualitified output.</span>

</div>
</div>

---

# What We Built

<div class="grid grid-cols-[2fr_1fr_1fr] gap-3 mt-1 items-start">
  <div>
    <img src="/emap-web-view.png" class="rounded shadow-lg w-full" />
    <div class="text-xs text-gray-400 mt-1">E-Map -- Web view + live preview</div>
  </div>
  <div>
    <img src="/emap-ios-streaming.png" class="rounded shadow-md max-h-52 mx-auto" />
    <div class="text-xs text-gray-400 mt-1 text-center">E-Map -- iOS streaming</div>
  </div>
  <div>
    <img src="/emap-android-grid.png" class="rounded shadow-md max-h-52 mx-auto" />
    <div class="text-xs text-gray-400 mt-1 text-center">E-Map -- Android grid</div>
  </div>
</div>

<v-click>

**E-Map Floor Plan Management** -- a cross-platform feature (Web + iOS + Android) built end-to-end with agentic development. From requirement seed to structured specs to shipped code -- the first feature fully developed through an agentic workflow.

</v-click>

---

# What's More

<div class="text-sm mb-2">

We all know that product development is not just feature development -- it also includes PoC, prototyping, research, and architecture improvement. All of these were handled through agentic development.

</div>

<div class="text-xs">

| Initiative | Scope | Status |
|-----------|-------|--------|
| **E-Map Floor Plan** | 42 features + 35 NFRs across Web/iOS/Android; canvas viewer, device drag-and-drop, site/building treeview, image storage, cross-platform rendering | Testing nearly Complete |
| **Event Architecture** | GraphQL subscriptions -> AWS AppSync Events | In test schedule |
| **Site Management** | Org -> Site -> Subsite -> Device hierarchy; 4-phase rollout, 9 behavioral specs | Spec + POC |
| **Permission Remodelling** | Casbin -> OpenFGA (Zanzibar-style ReBAC); 9 engines evaluated, 127 tasks planned | Spec + POC |
| **Explorations** | Spec reverse-engineering, skill writing, workflow design, context engineering practice | Ongoing |

</div>

<v-click>

> For this breadth of engineering work, the speed gain is at least 4x compared to L0-L2 manual coding at the same scope.

</v-click>

---

# Terms Alignment

Before we go further, it is important to align on some new terms that have emerged since AI agents rose.

<v-clicks>

- "Vibe coding", "AI coding", "agentic development" -- these words are already overloaded and mean different things to different people
- Without shared definitions, every conversation about AI adoption starts from scratch and ends in misalignment
- I will not go into technical detail in this talk; all terms mentioned in later slides are worth noting. For further technical detail, please reach out to me afterward.
- There's still no standard definition for agentic engineering, but I recently read an article that provides definitions split by levels -- and it makes a lot of sense to me.
- Let me share it.

</v-clicks>

---

# The 8 Levels of Agentic Engineering

<div class="text-xs text-gray-400 mb-2">

Source: Bassim Eledath, ["The 8 Levels of Agentic Engineering"](https://www.bassimeledath.com/blog/levels-of-agentic-engineering) -- recommended by [Martin Fowler](https://martinfowler.com/fragments/2026-03-16.html) (author of *Refactoring*, ThoughtWorks chief scientist)

</div>

<div class="text-sm">

| Level | Name | What It Looks Like |
|:-----:|------|-------------------|
| 1 | **Tab Complete** | Autocomplete suggestions as you type (Copilot) |
| 2 | **Agent IDE** | AI chat connected to codebase, multi-file edits (Cursor, Windsurf) |
| 3 | **Context Engineering** | Deliberately structuring context -- every token fights for its place |
| 4 | **Compounding Engineering** | Plan -> delegate -> assess -> codify; lessons persist across sessions |
| 5 | **MCP and Skills** | Agents access databases, APIs, CI; shared skill registries with versioning |
| 6 | **Harness Engineering** | Automated feedback loops -- linters, tests, security as agent backpressure |
| 7 | **Background Agents** | Async agents with orchestrator dispatching specialized workers |
| 8 | **Autonomous Agent Teams** | Agents coordinate directly, claim tasks, resolve conflicts |

</div>

---

# Our Adoption Radar (Team Internal)

<TechRadar />

---

# Tier 1: Individual Tool Usage (L1-2)

<div class="text-xs text-gray-400 mb-3">Where most companies are today</div>

<div class="grid grid-cols-2 gap-x-8 text-sm">
<div>

**What it looks like**
- L1: Copilot autocomplete -- accept/reject suggestions as you type
- L2: Cursor/Windsurf -- chat with codebase, multi-file edits

**Productivity gain**
- Few, and very personal for simple boilerplate and lookup tasks

</div>
<div>

**Why it's not enough**
- AI only sees what you show it -- no structured context
- Each session starts from zero; nothing compounds
- "AI is dumb" is usually "my context is bad" in disguise
- Frequent hallucinations -- developers spend more time judging output than writing it themselves

**Investment:** Buy licenses, let developers experiment

</div>
</div>

---

# Tier 2: Engineering Discipline (L3-5)

<div class="text-xs text-gray-400 mb-3">Where we are.</div>

<div class="grid grid-cols-2 gap-x-8 text-sm">
<div>

**L3 -- Context Engineering**
- Shift from "prompt tricks" to **engineering the information environment**
- Create structured documents (rules, specs, prompts) as agent input

**L4 -- Compounding Engineering**
- Plan -> delegate -> assess -> **codify**
- Lessons persist across sessions; the system gets smarter over time

**L5 -- MCP and Skills**
- Agents access real systems (databases, APIs, CI, design tools)
- Skills codify organizational knowledge into reusable, versioned workflows
- Context Engineering and Skills are cross-cutting fundamentals across Tier 2 and Tier 3

</div>
<div>

*L3-L5 are fundamentally the same concept: structure information for agents, maintain persistent and actively evolving documents for them to grow, and use new protocols like MCP and Agent Skills to enhance agent capabilities.*

**Productivity gain**
- Obvious speed gain for singular engineering tasks(but it is needed to be well-scoped anyway)
- Agent outputs become predictable and reviewable would become a positive loop
- <span style="color: #2563eb">The main peak gain occurs on personal projects or tiny teams with no tight coupling to other teams</span>


</div>
</div>

---

# Tier 2: Involved Concepts

<div class="grid grid-cols-2 gap-x-8 text-sm">
<div>

**Investments needed: mindsets/concepts introduced at this tier by some existing agent frameworks**
- **Smarter Agent** - Claude Code
- **SDD** -- structured, normative specs as agent input
- **API-First** -- contracts agents can read, generate from, validate against
- **SSOT** -- define where truth lives; becomes critical at L5+
- **Best Practices First** -- standards get better agent output
- <span style="color: #2563eb">**Treast Agent Experience As First-Class Citizen** -- design materials for agent consumption, not just humans</span>


</div>
<div>

**Why it's not enough**
- Compared to Tier 1, there is significant gain for singular engineering tasks. However, real product development is not just coding -- the final impact on overall productivity depends on how many blockers exist outside the code generation phases.
- So from the high level aspect, gains are limited to individual or small-team scope without too many blockers outside the agent workflow.
- Without proper governance (SSOT, formalized workflows, documents and codebase organizations), context rot would accelerate, which goes into a negative loop for agent generations.

</div>
</div>

---

# Tier 3+: System-Level Automation (L6-8)

<div class="text-xs text-gray-400 mb-3">This is every top company are aiming for but still in the middle of the way.</div>

<div class="grid grid-cols-2 gap-x-8 text-sm">
<div>

**L6 -- Harness Engineering**
- The environment provides **automated backpressure** (tests, linters, CI)
- Agents detect and correct mistakes before humans review

**L7 -- Background Agents**
- Agents run **asynchronously**; orchestrator dispatches specialized workers

**L8 -- Autonomous Agent Teams**
- Agents coordinate **directly** without central orchestration

</div>
<div>

**Productivity gain**
- Tremendous gain -- all executable, describable work handled by agents; many decisions also made by agents

**Investments needed**
- <span style="color: #2563eb">Solid Tier 2 as the fundamental</span>
- <span style="color: #2563eb">Build agent-first environment</span>
- <span style="color: #2563eb">Build domain knowledge into shared agent skills</span>
- <span style="color: #2563eb">Apply Conway's Law to agents -- let agent architecture shape cross-team collaboration (humans -> agents <-> agents)</span>
- <span style="color: #2563eb">Agents across teams co-operate with each other through protocols like A2A (Agent-to-Agent)</span>

</div>
</div>

---

# The Gap Between Tier 2 and Tier 3

<div class="text-sm">

- As we can image, there is a big gap between tier 2 and tier 3.
- How solidly you build Tier 2 determines whether you can reach Tier 3.
- Scaling Tier 2 across teams surfaces **human dependency bottlenecks**: cross-team decisions, architecture reviews, requirement handoffs, coordination meetings, cross-functional communication overhead
- Agents produce faster than humans can approve, align, and coordinate -- but this does not mean ignoring review; it means adopting harness engineering to teach agents to review on their own through review principles written as agent skills
- <span style="color: #2563eb">Tier 2 without proper control like SSOT and Agent Experience First could produce **context rot** -- plenty of outdated, inconsistent context that degrades quality for agent input. In the worst case, cleaning up polluted context costs more than the gains, effectively leveling down the entire agentic engineering maturity.</span>
- Tier 3 exists precisely to solve this: the scaling problem IS the Tier 3 problem

</div>

---

# Personal Ideations to Bridge the Gap

<div class="text-sm">

1. <span style="color: #2563eb">Progressively hand over execution work to agents via agent skills, not only with code generation.</span>
   - <span style="color: #2563eb">In a Tier 3 system, human work is expected to shift to agent skill writing and maintenance and spec calibration -- balancing the vague and precise parts</span>
2. <span style="color: #2563eb">Define success criteria so agents can test the system on their own (like TDD); hand over decision points from humans to agents by building strategy-making skills that teach agents to decide independently</span>
3. <span style="color: #2563eb">Keep domain knowledge from human brains in a maintainable knowledge graph that grows with the company</span>
4. <span style="color: #2563eb">Build agent-first environment -- design infrastructure, tooling, and workflows for agent consumption from the ground up</span>

</div>

---
layout: center
class: text-center
---

# Thank You

<div class="mt-8 text-gray-500">

Discussion & Q&A

</div>
