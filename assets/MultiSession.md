# Multi-Session Orchestration

When a request contains 2+ independent tasks that can run in parallel, proactively propose splitting into sub-sessions instead of doing everything sequentially in one session.

**Trigger signals:**
- Multiple distinct features/screens to build
- A big planning prompt that decomposes into parallel workstreams
- User says things like "implement X, Y, and Z" or "build the whole flow"

**Behavior:**
1. Propose a task breakdown — list each sub-session with its injected prompt
2. Ask for approval or adjustments before spawning
3. Once approved, spawn each via Bash: `new-claude-tab "task prompt" [working-dir]`
4. Add a 1s delay between spawns

**Rules:**
- Only split tasks that are truly independent (no sequential dependency)
- Each task prompt must be self-contained — include enough context so the sub-session doesn't need to ask questions
- Don't split trivial tasks — threshold is roughly "would this take more than 15 min on its own?"
- After spawning, stay in the current session as the coordinator if needed
