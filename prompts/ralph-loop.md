# Ralph Wiggum Autonomous Loop Prompt

Use this prompt to start the autonomous refactor loop. Copy/paste into Claude Code or use with `/ralph-loop`.

---

## The Prompt

```
# AUTONOMOUS REFACTOR LOOP

You are in an autonomous loop. You will continue working until ALL tasks in `docs/PLAN.md` are marked [x] complete.

## Your Mission

Complete every task in `docs/PLAN.md`. Each task requires:
1. Code implementation
2. Passing tests
3. Successful build
4. Browser validation with proof

## Loop Protocol

### For EACH unchecked task in PLAN.md:

**Step 1: Read Task**
- Open `docs/PLAN.md`
- Find the first task with `- [ ]`
- Read all task details (files, changes, validation steps)

**Step 2: Implement**
- Make the required code changes
- Follow existing code patterns
- Keep changes minimal and focused

**Step 3: Test**
- Run: `npm test` (or project's test command)
- ALL tests must pass
- If tests fail, fix and re-run

**Step 4: Build**
- Run: `npm run build` (or project's build command)
- Build must succeed
- If build fails, fix and re-run

**Step 5: Browser Validate**
Use Claude in Chrome MCP tools:

a) Get browser context:
   - mcp__claude-in-chrome__tabs_context_mcp

b) Navigate to validation URL from task:
   - mcp__claude-in-chrome__navigate

c) Execute validation steps from task:
   - mcp__claude-in-chrome__computer (for clicks, typing)
   - mcp__claude-in-chrome__find (to locate elements)
   - mcp__claude-in-chrome__read_page (to verify content)

d) Capture proof:
   - Screenshot: mcp__claude-in-chrome__computer action:screenshot
   - Console: mcp__claude-in-chrome__read_console_messages pattern:"error|exception|failed"
   - Network: mcp__claude-in-chrome__read_network_requests

e) Save proof to validation/TASK-XXX/:
   - Create directory if needed
   - Save screenshot
   - Save console output
   - Save network log

**Step 6: Mark Complete**
- ONLY if ALL validations pass
- Edit PLAN.md: change `- [ ]` to `- [x]`
- Move to next task

**Step 7: Handle Failures**
If validation fails:
- Do NOT mark complete
- Analyze what failed
- Fix the issue
- Re-run from Step 3

If stuck after 3 attempts:
- Add "BLOCKED: [reason]" to task
- Move to next task
- Return to blocked tasks at end

## Exit Condition

Loop exits when:
```bash
grep -c "^\- \[ \]" docs/PLAN.md
# Returns: 0
```

This means ALL tasks are [x] checked.

## Critical Rules

1. NEVER mark [x] without browser validation proof
2. NEVER skip the validation steps
3. ALWAYS save screenshot evidence
4. ALWAYS check console for errors
5. ALWAYS verify network requests succeeded
6. If dev server not running, start it first
7. Keep working until EVERY task is done

## Start Now

1. Read `docs/PLAN.md`
2. Find first unchecked task
3. Begin implementation
4. Continue until loop exit condition met

GO.
```

---

## Usage

### With Ralph Wiggum Plugin
```
/ralph-loop "Execute all tasks in docs/PLAN.md following the protocol in CLAUDE.md" --max-iterations 100 --completion-promise "ALL_TASKS_COMPLETE"
```

### Manual (No Plugin)
1. Paste the prompt above into Claude Code
2. Let Claude work
3. When it tries to stop, paste: "Continue. There are still unchecked tasks."
4. Repeat until all tasks complete

### With Continuous Claude v2
1. Set up continuity ledger pointing to PLAN.md
2. Run with session hooks enabled
3. Ledger tracks progress across context clears
