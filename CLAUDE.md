# Ralph Wiggum Autonomous Refactor Workflow

## Overview

This project uses the **Ralph Wiggum Loop** pattern for autonomous, iterative development with **browser-based validation**. Claude works continuously until ALL tasks are completed and verified working via Claude in Chrome.

## Critical Rules

### 1. Never Mark Done Without Proof

```
WRONG: Implement feature → mark [x]
RIGHT: Implement feature → test → browser validate → screenshot proof → mark [x]
```

A task is NOT complete until you have:
- Passing unit/integration tests
- Successful build
- Browser validation via Claude in Chrome
- Screenshot/console proof saved to `validation/`

### 2. Task Execution Order

Tasks in `docs/PLAN.md` are ordered. Execute them sequentially unless explicitly marked as parallelizable.

### 3. Validation Protocol

For EVERY task, use Claude in Chrome to validate:

```
1. Get browser context: mcp__claude-in-chrome__tabs_context_mcp
2. Navigate to validation URL from task
3. Execute validation steps defined in task
4. Capture proof:
   - Screenshot: mcp__claude-in-chrome__computer (action: screenshot)
   - Console: mcp__claude-in-chrome__read_console_messages
   - Network: mcp__claude-in-chrome__read_network_requests
5. Save evidence to validation/TASK-XXX/
6. Only mark [x] if ALL validations pass
```

### 4. Completion Criteria

The loop exits ONLY when:
```bash
grep -c "^\- \[ \]" docs/PLAN.md
# Returns: 0 (no unchecked tasks remain)
```

### 5. Blocked Tasks

If stuck on a task after 3 attempts:
1. Add `BLOCKED:` prefix to task with reason
2. Continue to next task
3. Return to blocked tasks at end

---

## File Structure

```
project/
├── CLAUDE.md              # This file - workflow rules
├── docs/
│   ├── PRD.md             # Product requirements
│   └── PLAN.md            # Task list (source of truth)
├── validation/            # Proof screenshots/logs
│   ├── TASK-001/
│   │   ├── screenshot.png
│   │   ├── console.log
│   │   └── network.log
│   └── TASK-002/
└── prompts/
    └── ralph-loop.md      # The autonomous loop prompt
```

---

## Starting the Loop

### Option 1: Ralph Wiggum Plugin (if installed)
```
/ralph-loop "Execute all tasks in docs/PLAN.md with browser validation" --max-iterations 100
```

### Option 2: Manual Loop
Use the prompt in `prompts/ralph-loop.md` and keep Claude running until all tasks complete.

---

## Validation Types

### Visual Validation
- Screenshot shows expected UI state
- No visual regressions
- Correct content displayed

### Functional Validation
- Click through user flows
- Forms submit correctly
- Navigation works
- Interactive elements respond

### Technical Validation
- Console has no errors (filter: `error|exception|failed`)
- Network requests return 200/expected status
- No failed API calls
- Performance acceptable (no infinite spinners)

---

## Task Format in PLAN.md

```markdown
- [ ] **TASK-XXX**: Brief description
  - **Files**: `path/to/file.ts`, `path/to/other.ts`
  - **Changes**: What specifically to change
  - **Validation URL**: http://localhost:3000/page
  - **Validation Steps**:
    1. Step one to verify
    2. Step two to verify
  - **Proof Required**: Screenshot of X, console showing Y
```

---

## Integration with Dev Server

Before validation, ensure dev server is running:
```bash
# Check if running
lsof -i :3000 || npm run dev &
sleep 5  # Wait for startup
```

---

## Error Recovery

### Build Fails
1. Read error message
2. Fix the issue
3. Re-run build
4. Do NOT proceed to validation until build passes

### Test Fails
1. Analyze failing test
2. Fix code or update test if requirements changed
3. Re-run tests
4. Do NOT proceed to validation until tests pass

### Browser Validation Fails
1. Screenshot the failure state
2. Check console for errors
3. Check network for failed requests
4. Fix the issue
5. Re-validate from scratch

---

## MCP Tools Required

This workflow requires **Claude in Chrome** MCP server:
- `mcp__claude-in-chrome__tabs_context_mcp` - Get browser tabs
- `mcp__claude-in-chrome__navigate` - Go to URLs
- `mcp__claude-in-chrome__computer` - Screenshots, clicks, typing
- `mcp__claude-in-chrome__read_console_messages` - Check for errors
- `mcp__claude-in-chrome__read_network_requests` - Verify API calls
- `mcp__claude-in-chrome__find` - Locate elements
- `mcp__claude-in-chrome__read_page` - Get page structure

---

## Remember

1. **Prove it works** - Screenshots or it didn't happen
2. **Sequential execution** - Order matters
3. **No skipping validation** - Every task gets browser-tested
4. **Save evidence** - Future debugging needs proof
5. **Exit only when done** - All tasks [x] checked
