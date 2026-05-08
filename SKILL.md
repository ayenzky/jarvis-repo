---
name: jarvis
description: "Intelligent task orchestration framework for complex goals. Analyzes objectives deeply, breaks into subtasks, spawns specialized agents, coordinates execution with continuous verification. Works with any agent (Claude Code, Cursor, OpenCode, Cline, OpenHands, etc). Auto-generates TASK_JOURNAL.md with complete decision log."
---

# 🤖 JARVIS - Intelligent Multi-Agent Orchestration

**JARVIS = Just Another Really Very Intelligent System**

An intelligent agent orchestration framework that works with any coding agent. JARVIS doesn't just execute tasks—it **understands objectives**, **reasons about solutions**, **coordinates multiple agents**, and **maintains complete transparency** through documented decision logs.

## Overview

JARVIS is an **intelligent skill** that transforms how agents approach complex tasks. Instead of following predefined steps, JARVIS:

- 🧠 **Analyzes** objectives deeply to understand true goals
- 🎯 **Plans** optimal execution strategies before coding
- 🤝 **Coordinates** specialized agent roles (Planner, Executor, Verifier, Documenter)
- ⚡ **Adapts** dynamically when encountering problems
- ✅ **Verifies** continuously throughout execution
- 📋 **Documents** every decision in TASK_JOURNAL.md

## Core Principle: Intelligent Understanding

When you give JARVIS a task:

```
Surface request: "Build a real-time chat app"

JARVIS analysis:
  What you said: "Build a chat app"
  What you actually need:
    ✓ Database (user storage, message persistence)
    ✓ Real-time protocol (WebSockets or similar)
    ✓ Authentication system
    ✓ Notifications (alerts for new messages)
    ✓ Offline message handling
    ✓ Message encryption (for privacy)
    ✓ User presence indicators
    ✓ Message search
    
Complexity assessment: HIGH
Execution strategy: Architect-first (design before coding)
Subtask count: 7 major components
Risk assessment: Real-time sync, presence tracking, offline reliability

Plan: [Planner designs] → [Executor builds] → [Verifier checks] → [Documenter logs]
```

**Result:** No rework, no missed requirements, complete transparency.

## Agent Roles

JARVIS coordinates 5 specialized roles:

### 1. **Brain (Sonnet/Strong Model)**
Analyzes objectives, designs strategies, verifies quality. Makes architectural decisions.

### 2. **Planner Agent**
Creates architecture & execution strategy based on Brain's analysis.

### 3. **Executor Agent**
Implements code/artifacts based on plan. Auto-fixes simple errors.

### 4. **Verifier Agent**
Continuous quality checks. Escalates complex issues.

### 5. **Documenter Agent**
Logs all decisions to TASK_JOURNAL.md. Creates user documentation.

## How JARVIS Works: 4 Phases

### Phase 1: Deep Analysis
```
Input: Your objective
↓
JARVIS (Brain) analyzes:
  - What is the real goal?
  - What requirements are hidden?
  - How complex is this?
  - What could go wrong?
  - What's the optimal approach?
↓
Output: Execution plan with agent assignments
```

### Phase 2: Planning (if needed)
```
Complex task? YES
↓
[Planner Agent] designs:
  - Architecture & data models
  - Component breakdown
  - Integration points
  - Error handling strategy
  - Testing approach
↓
Output: Detailed blueprint ready for implementation
```

### Phase 3: Execution & Verification
```
[Executor] implements based on plan
  ↓ (logs each step)
[Verifier] spot-checks continuously
  ↓ (approves milestones)
[Executor] encounters error
  → Can fix? → Fix + re-test
  → Can't fix? → Escalate to [Verifier]
    [Verifier] analyzes
      → Simple issue? → Suggest fix
      → Complex issue? → Escalate to [Planner]
        [Planner] redesigns
        [Executor] re-implements
↓
Output: Working code with continuous verification
```

### Phase 4: Documentation & Delivery
```
[Documenter] creates:
  - TASK_JOURNAL.md (all decisions logged)
  - README.md (user guide)
  - API_DOCS.md (if applicable)
  - SETUP.md (installation)
  - TROUBLESHOOTING.md (common issues)

[Brain] final check:
  ✓ Goal achieved?
  ✓ All deliverables?
  ✓ Quality verified?
  ✓ Documentation complete?
  ✓ Ready for delivery?
↓
Output: Complete solution + transparent decision log
```

## Invocation

Use JARVIS for any complex task:

```bash
# Simple task (JARVIS auto-simplifies)
JARVIS: Create a utility to validate email addresses

# Medium complexity (JARVIS plans & executes)
JARVIS: Build a REST API with authentication and database

# High complexity (JARVIS orchestrates multiple agents)
JARVIS: Create a real-time collaborative whiteboard
        with persistence, user auth, and presence indicators

# Very high complexity (JARVIS manages multiple phases & escalations)
JARVIS: Build distributed microservices for video streaming
        with transcoding, CDN integration, and failover
```

## What You Get

After JARVIS completes, you have:

```
project/
├── [Complete working code]
├── [All tests passing]
├── [Comprehensive documentation]
└── TASK_JOURNAL.md
    ├── All objectives understood
    ├── All decisions made
    ├── All errors encountered & fixed
    ├── All verification checkpoints
    ├── Complete execution log
    └── All agent sign-offs
```

## TASK_JOURNAL.md: Complete Transparency

Every decision JARVIS makes is logged:

```markdown
# TASK_JOURNAL: [Objective]

## Phase 1: Analysis
JARVIS understood:
  - Real objective (beyond literal task)
  - Complexity assessment
  - Risk analysis
  - Execution strategy

## Phase 2: Planning
[Planner] designed:
  - Architecture decisions
  - Component breakdown
  - Integration strategy

## Phase 3: Execution
[Executor] implemented:
  - What was built
  - How it was tested
  - Errors encountered & fixed
  - All decisions logged

## Phase 4: Verification
[Verifier] validated:
  - Code quality ✓
  - Test coverage ✓
  - Documentation ✓
  - All requirements met ✓

## Final Status
JARVIS: ✅ MISSION ACCOMPLISHED
```

## Key Intelligence Features

### 1. Deep Analysis (Not Literal Interpretation)
Traditional: "Build API" → Creates API
JARVIS: "Build API" → Understands you need database + auth + error handling + docs

### 2. Adaptive Complexity
- Simple task → Executor only (fast, cheap)
- Complex task → Full orchestration (optimal approach)
- Very complex → Multi-phase with continuous verification

### 3. Intelligent Error Recovery
```
Error: "WebSocket connection dropping"
  → Executor tries to fix
  → Can't fix alone?
  → Escalate to Verifier
  → Verifier asks: "Is this architectural?"
  → Yes → Escalate to Planner
  → Planner redesigns
  → Executor re-implements
```

### 4. Continuous Documentation
Not "create docs at the end" but "document every decision as it happens"

### 5. Cost Optimization
- ~70% of work on fast/cheap models (Executor)
- ~30% on strong reasoning models (Brain/Planner/Verifier)
- Result: 50-60% cheaper than single-agent approach

## When to Use JARVIS

✅ **Use JARVIS when:**
- Task is complex or multi-faceted
- You want complete understanding upfront
- You need transparent decision logging
- You want to avoid rework from missed requirements
- You value quality over speed

❌ **Don't need JARVIS when:**
- Task is simple & straightforward
- Speed is critical over quality
- You don't need documentation

## Multi-Agent Compatibility

JARVIS works with any agent in the Vercel Skills ecosystem:

**Popular agents:**
- Claude Code (Anthropic)
- Cursor (Anysphere)
- OpenCode (ByteDance)
- Cline (Saoudrizwan)
- OpenHands (All Hands AI)
- CodeBuddy, Codex, Roo Code, Windsurf, etc.

**Installation:**
```bash
npx skills add your-jarvis-repo
```

JARVIS automatically adapts to whichever agent you use.

## The JARVIS Philosophy

JARVIS isn't a workflow executor. **JARVIS is an intelligent agent** that:
- Thinks before acting
- Understands true objectives
- Delegates to right agents
- Adapts to problems
- Verifies before delivering
- Explains every decision

Just like Tony Stark's JARVIS: **Always thinking ahead.**

## Example: Before & After

### Before JARVIS
```
1. Write database schema
2. Write API endpoints
3. Write frontend
4. Test
5. "Wait, we need real-time updates?"
6. Rework entire architecture
7. Re-test everything
8. (Repeat for each missed requirement)
```

### With JARVIS
```
1. JARVIS analyzes: "You need database + API + frontend + real-time + auth + notifications"
2. [Planner] designs complete architecture upfront
3. [Executor] implements with full understanding
4. [Verifier] validates everything works together
5. DONE (no rework, complete transparency)
```

---

## Next Steps

1. **Install JARVIS** (into your agent using Vercel Skills CLI)
2. **Give it a complex task**
3. **Watch it break down intelligently**
4. **Review TASK_JOURNAL.md** to see all decisions
5. **Get working code + complete transparency**

---

## Questions?

- **How does JARVIS differ from traditional agents?**
  Traditional agents execute steps. JARVIS understands objectives and reasons about solutions.

- **Will it work with my agent?**
  If it's in the Vercel Skills ecosystem (55+ agents), yes.

- **How much does it cost?**
  ~50-60% cheaper than using a strong model for everything, because JARVIS uses cost-optimized routing.

- **What if I just want to use my agent normally?**
  You still can. JARVIS is optional. Use it for complex tasks, use your agent directly for simple ones.

---

## For Developers

JARVIS is designed as:
- ✅ Agent-agnostic (works with any Vercel Skills agent)
- ✅ Self-contained skill (single SKILL.md file)
- ✅ Easily extendable (add new agent roles as needed)
- ✅ Framework-compatible (follows Agent Skills spec)
- ✅ Open source (share and improve together)

To extend JARVIS:
- Add new agent roles
- Customize analysis logic
- Integrate with external tools (Linear, Notion, etc.)
- Create specialized versions for your team

---

**JARVIS is ready. Give it a complex objective and watch it work intelligently. 🚀**
