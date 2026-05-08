# 🤖 JARVIS Multi-Agent Installation & Usage Guide

## Installation (Using Vercel Skills CLI)

JARVIS is installed via the open Vercel Skills framework, which works with 55+ agents.

### Step 1: Install JARVIS

```bash
# From your repository
npx skills add your-github-org/jarvis-repo

# Or from a local directory
npx skills add ./jarvis-repo
```

### Step 2: Select Target Agents

The CLI will detect agents you have installed. Choose which agents to install JARVIS to:

```
? Select agents to install to:
  ◉ Claude Code (.claude/skills/)
  ◉ Cursor (.agents/skills/)
  ◉ OpenCode (.agents/skills/)
  ☐ Cline (.agents/skills/)
  ☐ OpenHands (.openhands/skills/)
  ☐ CodeBuddy (.codebuddy/skills/)
  ... (50+ more agents)
```

### Step 3: Verify Installation

```bash
# List installed skills
npx skills list

# You should see:
# jarvis (installed to: Claude Code, Cursor, OpenCode)
```

---

## Installation: Per-Agent Instructions

### Claude Code
```bash
npx skills add your-repo -a claude-code

# Files installed to: .claude/skills/jarvis/SKILL.md
```

### Cursor
```bash
npx skills add your-repo -a cursor

# Files installed to: .agents/skills/jarvis/SKILL.md
```

### OpenCode
```bash
npx skills add your-repo -a opencode

# Files installed to: .agents/skills/jarvis/SKILL.md
```

### Cline (VS Code Extension)
```bash
npx skills add your-repo -a cline

# Files installed to: .agents/skills/jarvis/SKILL.md
```

### OpenHands (OpenHands.ai)
```bash
npx skills add your-repo -a openhands

# Files installed to: .openhands/skills/jarvis/SKILL.md
```

### GitHub Copilot
```bash
npx skills add your-repo -a github-copilot

# Files installed to: .agents/skills/jarvis/SKILL.md
```

### And 49 More Agents
Cursor, Windsurf, Roo Code, CodeBuddy, Codex, Tabnine, etc.

Full list: https://github.com/vercel-labs/skills#supported-agents

---

## Using JARVIS in Your Agent

### In Claude Code
```bash
# After JARVIS is installed, invoke it:
/jarvis Build a real-time collaborative document editor with conflict resolution
```

### In Cursor
```bash
# Cursor slash commands
/jarvis Create a microservices payment system with Stripe integration
```

### In OpenCode
```bash
# OpenCode commands
/jarvis Build authentication system with JWT and refresh tokens
```

### In Cline
```bash
# Cline tasks
/jarvis Implement real-time analytics dashboard with live streaming data
```

### In OpenHands
```bash
# OpenHands execution
/jarvis Design and implement message queue system for async jobs
```

### In Other Agents
Most agents support similar invocation patterns. Check your agent's documentation for slash command syntax.

---

## JARVIS Syntax

### Basic
```
/jarvis [Your objective]
```

### With Context Files
```
/jarvis [Objective] @./src/existing-code
```

### With Constraints
```
/jarvis [Objective] must handle 10M+ records and complete in < 3 seconds
```

### With Background
```
/jarvis [Objective] using TypeScript, Next.js, PostgreSQL, and Redis
```

### Complex Request
```
/jarvis Build a microservices platform for real-time video streaming
        with transcoding, CDN integration, multi-region failover,
        and analytics. Must handle 100k concurrent users.
        @./architecture/current-system
```

---

## What Happens When You Invoke JARVIS

```
Step 1: JARVIS analyzes your objective
  ↓ Understanding true goal, hidden requirements
  ↓ Complexity assessment
  ↓ Risk identification
  ↓ Strategy design

Step 2: JARVIS spawns specialized agents
  ↓ Planner (if complex architecture needed)
  ↓ Executor (always for implementation)
  ↓ Verifier (for quality assurance)
  ↓ Documenter (for logging & docs)

Step 3: Agents coordinate & execute
  ↓ Plan architecture (if needed)
  ↓ Build implementation
  ↓ Verify quality continuously
  ↓ Document every step

Step 4: JARVIS delivers
  ↓ Working code
  ↓ Comprehensive documentation
  ↓ TASK_JOURNAL.md (complete transparency)
  ↓ All agent sign-offs

Result: Complete, tested, documented solution
```

---

## Examples by Agent

### Example 1: Claude Code
```bash
# In Claude Code terminal
/jarvis Create a Node.js CLI tool that analyzes git commit patterns
        and suggests conventional commit improvements

# JARVIS:
# 1. Analyzes that you need: git parsing + commit analysis + CLI + suggestions
# 2. Plans architecture: Parser → Analyzer → Suggester → CLI
# 3. Executor builds each component
# 4. Verifier validates git parsing accuracy & CLI usability
# 5. Documenter creates README + examples
# 6. Delivers working tool + TASK_JOURNAL.md
```

### Example 2: Cursor
```
/jarvis Add GraphQL subscriptions to existing REST API
        while maintaining backward compatibility @./src/api

# JARVIS understands: Need WebSocket setup, type definitions, migration path
# Results in: Extended API with proper versioning + migration guide
```

### Example 3: OpenHands
```
/jarvis Create a distributed caching layer for PostgreSQL
        with TTL, eviction policy, and consistency guarantees

# JARVIS plans: Cache architecture → Eviction algorithms → Consistency protocol
# Results in: Production-ready caching system + performance tests
```

### Example 4: Cline
```
/jarvis Implement OAuth 2.0 authentication with social providers
        (Google, GitHub, Discord) and role-based access control

# JARVIS breaks down: OAuth flow → Provider integration → RBAC system → Tests
# Results in: Secure auth system + provider setup guides
```

---

## Customizing JARVIS per Agent

JARVIS is agent-agnostic but can be customized for specific agents:

### Option 1: Create Agent-Specific Version
```bash
# Create Cursor-specific JARVIS
npx skills init jarvis-cursor

# Customize SKILL.md for Cursor features
# - cursor-specific settings
# - cursor command syntax
# - cursor performance hints
```

### Option 2: Create Team-Specific Version
```bash
# Create company JARVIS with team conventions
# - Your coding standards
# - Your tool integrations (Linear, Jira, etc.)
# - Your architecture patterns
# - Your documentation requirements
```

### Option 3: Create Domain-Specific Version
```bash
# Create JARVIS-ML for ML/AI tasks
# Create JARVIS-DevOps for infrastructure
# Create JARVIS-Mobile for mobile development
# etc.
```

---

## JARVIS Configuration (Optional)

Create `.jarvis.json` in your project root:

```json
{
  "complexity_levels": {
    "simple": ["executor"],
    "medium": ["planner", "executor", "verifier"],
    "complex": ["planner", "executor", "verifier", "documenter"]
  },
  "escalation_rules": {
    "architecture_decision": "planner",
    "security_issue": "verifier",
    "performance": "verifier"
  },
  "documentation": {
    "generate_task_journal": true,
    "generate_readme": true,
    "generate_api_docs": true,
    "generate_troubleshooting": true
  },
  "verification_checkpoints": [
    "after_architecture",
    "after_implementation",
    "after_testing",
    "before_delivery"
  ]
}
```

---

## Troubleshooting

### JARVIS Not Found
```bash
# Verify installation
npx skills list

# If not listed, reinstall
npx skills add your-repo --skill jarvis -a your-agent -y
```

### JARVIS Not Triggered
Different agents use different syntax:
- Claude Code: `/jarvis`
- Cursor: `/jarvis`
- Cline: `/jarvis` or custom command
- OpenHands: Task description with "JARVIS" prefix

Check your specific agent's documentation for slash command support.

### JARVIS Producing Generic Results
- Provide more context: `@./your-files`
- Be more specific about requirements
- Set `.jarvis.json` with your standards

### Agent-Specific Issues

**Claude Code:**
- Ensure `.claude/skills/jarvis/SKILL.md` exists
- Run `/skills reload` to refresh

**Cursor:**
- Check `.cursor/rules` for skill loading
- Restart Cursor if skill doesn't appear

**OpenHands:**
- Verify `.openhands/skills/jarvis/SKILL.md`
- Check OpenHands documentation for skill syntax

**Cline:**
- Skills may require specific VS Code version
- Check Cline extension settings

---

## Advanced: Creating Custom JARVIS Variants

### Multi-Team JARVIS
```bash
# Clone JARVIS for your team
# Customize with team standards
# Add integrations (Linear, Slack, etc.)
# Deploy to team's agent instances
```

### Domain-Specific JARVIS
```bash
# JARVIS for DevOps tasks
---
name: jarvis-devops
description: Intelligent orchestration for infrastructure and DevOps tasks
metadata:
  tags: [devops, infrastructure, kubernetes, terraform]
---

# JARVIS for ML/Data tasks
---
name: jarvis-ml
description: Intelligent orchestration for machine learning and data engineering
metadata:
  tags: [ml, data-engineering, pytorch, tensorflow]
---

# JARVIS for Web development
---
name: jarvis-web
description: Intelligent orchestration for modern web applications
metadata:
  tags: [web, frontend, backend, full-stack]
---
```

### Enterprise JARVIS
```bash
# Company-specific JARVIS with:
# - Security standards
# - Code review procedures
# - Architecture guidelines
# - Tool integrations
# - Compliance requirements
```

---

## Contributing Improvements

JARVIS is designed to be improved by community:

1. Fork/clone your JARVIS repository
2. Improve the SKILL.md
3. Test with multiple agents
4. Submit improvements

Potential improvements:
- Better complexity assessment
- New agent role types
- Integration with project management tools
- Custom escalation rules
- Domain-specific variants

---

## FAQ

**Q: Does JARVIS work with agents it's not installed to?**
A: No, it must be installed via `npx skills add`. But once installed, it works the same way across all agents.

**Q: Can I use JARVIS with my existing skills?**
A: Yes. JARVIS is a skill like any other. You can use multiple skills together.

**Q: How do I update JARVIS?**
```bash
npx skills update jarvis
```

**Q: Can I create a private JARVIS?**
A: Yes. Keep your JARVIS repository private and install from there.

**Q: How does JARVIS handle different agent capabilities?**
A: JARVIS adapts to each agent. Some agents may not support all features (like hooks or advanced tool definitions), but core functionality works everywhere.

**Q: What's the difference between JARVIS and regular agents?**
A: Agents execute tasks. JARVIS is a skill that makes agents **think intelligently** about complex objectives.

---

## Installation Checklist

- [ ] Installed `npx skills` CLI
- [ ] Installed JARVIS to at least one agent
- [ ] Verified installation: `npx skills list`
- [ ] Tested with simple task
- [ ] Tested with complex task
- [ ] Reviewed TASK_JOURNAL.md output
- [ ] Customized `.jarvis.json` if needed
- [ ] (Optional) Created domain-specific variant

---

## Next Steps

1. **Install JARVIS** to your agent
2. **Give it a complex task**
3. **Review TASK_JOURNAL.md** for transparency
4. **Customize for your team** (optional)
5. **Share with others** in your organization

---

**Ready to use intelligent orchestration across all your agents? 🚀**

```bash
npx skills add your-repo
```
