# Ralph Wiggum Workflow Template

Autonomous, iterative development with browser-based validation proof.

## What Is This?

A template for running **Claude Code in autonomous loops** that:
1. Execute tasks from a structured plan
2. Validate each change works via **browser testing**
3. Capture proof (screenshots, console, network)
4. Only mark complete when **actually verified working**

Based on the [Ralph Wiggum technique](https://github.com/anthropics/claude-code/tree/main/plugins/ralph-wiggum) + Claude in Chrome for validation.

---

## Quick Start

### 1. Copy Template to Your Project

```bash
cp -r ralph-workflow-template/* /path/to/your/project/
```

### 2. Fill Out the Documents

1. **`docs/PRD.md`** - Define what you're building/fixing
2. **`docs/PLAN.md`** - Break down into ordered tasks with validation steps

### 3. Install Requirements

Ensure you have:
- [Claude Code CLI](https://docs.anthropic.com/claude-code)
- [Claude in Chrome extension](https://chrome.google.com/webstore/detail/claude-in-chrome) (for browser validation)
- Ralph Wiggum plugin (optional): `/plugin install ralph-wiggum@claude-plugins-official`

### 4. Start the Loop

**Option A: With Ralph Plugin**
```
/ralph-loop "Execute docs/PLAN.md with browser validation per CLAUDE.md" --max-iterations 100
```

**Option B: Manual**
```
# Paste contents of prompts/ralph-loop.md into Claude Code
# Keep responding "Continue" when Claude tries to stop
```

---

## File Structure

```
your-project/
├── CLAUDE.md              # Workflow rules (Claude reads this)
├── docs/
│   ├── PRD.md             # Product requirements
│   └── PLAN.md            # Task list with validation criteria
├── validation/            # Proof gets saved here
│   ├── TASK-001/
│   │   ├── screenshot.png
│   │   ├── console.log
│   │   └── network.log
│   └── TASK-002/
├── prompts/
│   └── ralph-loop.md      # The loop prompt
└── src/                   # Your actual code
```

---

## How It Works

```
┌─────────────────────────────────────────────────────┐
│                  RALPH LOOP                         │
│                                                     │
│  ┌───────────────────────────────────────────────┐  │
│  │ 1. Read PLAN.md → Find next [ ] task          │  │
│  │ 2. Implement code changes                     │  │
│  │ 3. Run tests (must pass)                      │  │
│  │ 4. Run build (must succeed)                   │  │
│  │ 5. Open browser via Claude in Chrome          │  │
│  │ 6. Navigate to validation URL                 │  │
│  │ 7. Execute validation steps                   │  │
│  │ 8. Screenshot + console + network logs        │  │
│  │ 9. If ALL pass → mark [x], save proof         │  │
│  │ 10. If ANY fail → fix and retry               │  │
│  │ 11. Repeat until no [ ] tasks remain          │  │
│  └───────────────────────────────────────────────┘  │
│                                                     │
│  EXIT: grep "^\- \[ \]" PLAN.md returns 0 matches  │
└─────────────────────────────────────────────────────┘
```

---

## Task Format

Each task in `PLAN.md` should have:

```markdown
- [ ] **TASK-XXX**: Brief description
  - **Files**: `src/path/to/file.ts`
  - **Changes**: What specifically to modify
  - **Validation URL**: http://localhost:3000/page
  - **Validation Steps**:
    1. Navigate to page
    2. Click/interact with element
    3. Verify expected result
  - **Proof Required**:
    - Screenshot of successful state
    - Console shows no errors
    - Network request returns 200
```

---

## Validation Types

| Type | What Claude Does | Tool Used |
|------|------------------|-----------|
| Visual | Takes screenshot | `computer` action:screenshot |
| Functional | Clicks, types, navigates | `computer`, `navigate`, `find` |
| Console | Checks for errors | `read_console_messages` |
| Network | Verifies API calls | `read_network_requests` |

---

## Tips

### Write Good Validation Steps
```markdown
# BAD - vague
Validation: Check if it works

# GOOD - specific
Validation Steps:
1. Navigate to /dashboard
2. Click "Add Item" button
3. Fill form with test data
4. Click Submit
5. Verify new item appears in list
6. Verify no console errors
7. Verify POST /api/items returns 201
```

### Order Tasks by Dependency
```markdown
# Foundation first
- [ ] TASK-001: Set up database schema
- [ ] TASK-002: Create API endpoints  # Depends on 001

# Then features
- [ ] TASK-003: Build UI components   # Depends on 002
- [ ] TASK-004: Wire up forms         # Depends on 003
```

### Use Phases
Group related tasks to make progress visible:
```markdown
### Phase 1: Database (2 tasks)
### Phase 2: API (4 tasks)
### Phase 3: Frontend (6 tasks)
### Phase 4: Integration (3 tasks)
```

---

## Troubleshooting

### Claude Stops Early
- Check if dev server is running
- Paste: "Continue. There are still unchecked tasks in PLAN.md."

### Validation Fails Repeatedly
- Make validation steps more specific
- Check if the feature actually works manually
- Add debug logging

### Browser Not Responding
- Ensure Claude in Chrome extension is installed and connected
- Check MCP server is running
- Try: `mcp__claude-in-chrome__tabs_context_mcp` to verify connection

---

## Requirements

- Claude Code CLI
- Claude in Chrome MCP extension
- Node.js (or your project's runtime)
- A web app to test against

---

## License

MIT - Use however you want.

---

## Credits

- [Ralph Wiggum Plugin](https://github.com/anthropics/claude-code/tree/main/plugins/ralph-wiggum) - The autonomous loop pattern
- [Claude in Chrome](https://github.com/anthropics/claude-in-chrome) - Browser automation
- [Continuous Claude v2](https://github.com/nicholasoxford/ContinuousClaude) - Session persistence patterns
