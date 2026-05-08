# ⚡ Quick Start: JARVIS in VS Code (5 Minutes)

## What You Need
- VS Code installed
- Node.js installed (check: `node --version`)
- Cline extension (recommended) or Continue/Cursor

---

## 🎯 The Quick Steps

### Step 1️⃣: Open VS Code
```
Open VS Code → File > Open Folder > Select your project
```

### Step 2️⃣: Open Terminal
```
Press: Ctrl + ` (backtick)
or: View > Terminal
```

### Step 3️⃣: Run Installation Command
```bash
npx skills add your-org/jarvis-repo
```

**Example:**
```bash
npx skills add my-company/jarvis-repo
```

### Step 4️⃣: Select Your Agent
```
When prompted:
  ◉ Cline (recommended)
  ◉ Continue
  ◉ Cursor
  
Press Space to select
Press Enter to confirm
```

### Step 5️⃣: Reload Agent
```
Press: Ctrl + Shift + P
Type: "Reload"
Select: "Cline: Reload" (or your agent)
Press: Enter
```

### Step 6️⃣: Use JARVIS
```
In Cline chat, type:

/jarvis Build a real-time chat application
```

**Done! ✅**

---

## Visual Walkthrough

### Opening Terminal in VS Code
```
VS Code Window:
┌─────────────────────────────────────┐
│ File  Edit  View  Run  Help         │
├─────────────────────────────────────┤
│ 📁 Explorer                         │
│   your-project/                     │
│   ├── src/                          │
│   ├── package.json                  │
│                                     │
│ [Editor pane showing code...]       │
├─────────────────────────────────────┤
│ $ Terminal                          │ ← Click here or Ctrl+`
└─────────────────────────────────────┘
```

### Running Installation
```
Terminal:
$ npx skills add my-company/jarvis-repo

? Select agents to install to:
  ◉ Cline (.agents/skills/)
  ☐ Continue (.continue/skills/)
  ☐ Cursor (.agents/skills/)
  
(Press Space to toggle, Enter to confirm)
```

### Verifying Installation
```
Terminal:
$ npx skills list

Installed Skills:

  Project Skills:
    ◉ jarvis
       Installed to: Cline
       Path: .agents/skills/jarvis/SKILL.md
```

### Using JARVIS in Cline
```
Cline Chat:
┌─────────────────────────────────────┐
│ 🤖 Cline                            │
├─────────────────────────────────────┤
│ 📝 Conversation                     │
│                                     │
│ You:                                │
│ /jarvis Build authentication system │
│                                     │
│ Cline:                              │
│ JARVIS analyzing objective...      │
│ - Identified: Auth, DB, API        │
│ - Complexity: MEDIUM                │
│ - Strategy: Plan → Build → Verify  │
│                                     │
│ Planning architecture...            │
│                                     │
├─────────────────────────────────────┤
│ /jarvis [Type your task...]        │ ← Input here
└─────────────────────────────────────┘
```

---

## ✅ Verification Checklist

After installation, verify everything works:

```bash
# 1. Check Node.js
node --version
# Output: v18.0.0 (or higher)

# 2. Check skills CLI
npx skills --version
# Output: v1.0.0 (or higher)

# 3. List installed skills
npx skills list
# Output: Should show "jarvis" in the list

# 4. Check file exists
ls .agents/skills/jarvis/SKILL.md
# Output: Shows the SKILL.md file path
```

All showing results? ✅ **You're good to go!**

---

## 🎓 Usage Examples

Once installed, use JARVIS in your agent:

### Example 1: Build Something Simple
```
Cline Chat:

You: /jarvis Create a CLI tool to format code
```

### Example 2: Build Something Complex
```
Cline Chat:

You: /jarvis Build microservices architecture for payment processing
     with Stripe integration, webhook handling, and real-time analytics
```

### Example 3: Add to Existing Code
```
Cline Chat:

You: /jarvis Add TypeScript support to existing JavaScript project @./src
     while maintaining backward compatibility
```

### Example 4: With Requirements
```
Cline Chat:

You: /jarvis Create API that handles 1M+ records
     must load in < 3 seconds
     using PostgreSQL and Redis caching
```

---

## ⚠️ Common Issues & Fixes

### Issue: "npx: command not found"
```
❌ Problem: Node.js not installed
✅ Fix: Download from https://nodejs.org/
        Then restart terminal
```

### Issue: "Skill not found in agent"
```
❌ Problem: Agent not reloaded after installation
✅ Fix: Ctrl+Shift+P → "Reload" → Enter
        Or: Restart VS Code completely
```

### Issue: "SKILL.md not found"
```
❌ Problem: Installation path wrong
✅ Fix: Check if .agents/ folder exists
        Run: ls .agents/skills/jarvis/
        Should show: SKILL.md
```

### Issue: "Repository not found"
```
❌ Problem: Wrong GitHub path
✅ Fix: Use correct path:
        npx skills add your-username/your-repo
        Or: npx skills add ./local-path
```

### Issue: Installation asking "Add to git?"
```
✅ This is normal. You can:
   - Press 'y' to add .agents/ to .gitignore
   - Press 'n' to skip
   Either is fine.
```

---

## 🎯 Next Actions

After installation is complete:

1. **Tell JARVIS a complex task:**
   ```
   /jarvis Build [your objective]
   ```

2. **Review TASK_JOURNAL.md:**
   JARVIS creates this file with complete documentation

3. **Use across projects:**
   ```bash
   # Install globally (optional)
   npx skills add your-repo -g
   ```

4. **Share with team:**
   - Push JARVIS to GitHub
   - Team members run same install command
   - Everyone gets JARVIS automatically

---

## 🔗 Useful Commands

```bash
# After installation, you can use:

# Update JARVIS to latest version
npx skills update jarvis

# Remove JARVIS if needed
npx skills remove jarvis

# List all skills
npx skills list

# Search for skills
npx skills find

# Reinstall if something breaks
npx skills add your-repo -y --copy
```

---

## 📞 Quick Reference Card

```
Installation:
  $ npx skills add your-org/jarvis-repo

Verify:
  $ npx skills list

Reload Agent:
  Ctrl+Shift+P → "Reload" → Enter

Use JARVIS:
  In agent chat: /jarvis [your task]

Update:
  $ npx skills update jarvis

Remove:
  $ npx skills remove jarvis
```

---

## 🚀 You're Ready!

```
┌──────────────────────────────┐
│  VS Code Setup Complete ✅   │
│                              │
│  ✓ Node.js installed        │
│  ✓ Cline installed          │
│  ✓ JARVIS skill added       │
│  ✓ Agent reloaded           │
│                              │
│  Ready to use JARVIS! 🤖     │
└──────────────────────────────┘
```

**Next:** Open Cline and type:
```
/jarvis [Your objective here]
```

Enjoy intelligent orchestration! 🎉

---

## 💡 Pro Tips

**Tip 1: Use context files**
```
/jarvis Build feature @./src/existing-code
```

**Tip 2: Be specific with requirements**
```
/jarvis Create dashboard, must show real-time data
        and handle 10k concurrent users
```

**Tip 3: Global installation for all projects**
```bash
npx skills add your-repo -g
```

**Tip 4: Keep JARVIS updated**
```bash
npx skills update jarvis
```

**Tip 5: Check TASK_JOURNAL.md**
After JARVIS finishes, review TASK_JOURNAL.md to see all decisions made.

---

**Questions? Check VSCODE-INSTALLATION.md for detailed troubleshooting.**

**Ready? Open VS Code and run: `npx skills add your-org/jarvis-repo` 🚀**
