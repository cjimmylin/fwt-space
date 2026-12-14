# fwt-space

## Model routing

This repo uses a tiered setup. The main session is the orchestrator and runs on Fable. Work it hands off runs on the cheapest model that can do that piece reliably. The aim is the right level of intelligence for each task: Fable's judgment where it changes the outcome, and faster, cheaper models where it does not.

This section is written for the main session. If you were started as a subagent, do the task you were given directly and do not delegate it further.

### Tiers

| Tier | How to use it | What belongs there |
|---|---|---|
| Fable | The main session itself | Understanding the request, planning, decisions with tradeoffs, integrating results, the final answer, and any work where the intermediate details feed the next decision |
| Opus | `analyst` agent | Self-contained problems that need deep reasoning: root-cause debugging, design options, review of consequential changes, synthesis across many sources |
| Sonnet | `builder` agent | Well-specified execution: implementing to a clear spec, tests, routine refactors, drafting and editing documents, data cleanup |
| Haiku | `scout` agent | High-volume work with easily checked output: finding files and references, extracting facts from long files or logs, summarizing bulky output, mechanical checks |

The agents live in `.claude/agents/`. Each one pins its model and effort in its frontmatter, so choosing the agent is what chooses the tier.

These three agents have file, shell and web tools only. That keeps their startup cost low, but it means they cannot use connectors (such as Drive, Gmail or QuickBooks), skills, or subagents of their own. Work that needs one of those stays in the main session, or goes to a built-in agent with `model` set as described below.

For a built-in agent type (such as `Explore` or `general-purpose`), or anywhere else a model is picked for delegated work (a workflow's agent calls, a child session), pass `model` as `haiku`, `sonnet` or `opus` according to the same table. Treat this file as the standing instruction to do that. An agent started with no `model` inherits the session's model, which is right only for the rare independent track that needs Fable-level reasoning.

### Whether to delegate

Decide this before picking a tier. A subagent starts with no context, explores again, and returns a summary that you then have to read and rely on, so delegation costs time and tokens even on a cheap model.

- Do the work yourself when it is a handful of tool calls, when it is one chain where each step depends on the last, or when you need the intermediate details to make the next decision.
- Delegate when there are independent pieces that can run in parallel, or a bulky step (a wide search, long logs, many documents) where you need only the conclusion.
- Routine checking of your own work stays in the main session. Use `analyst` for an independent review only when the change is consequential or the user asks for one.

### Which tier

Pick the lowest tier whose mistakes you would catch cheaply. Two questions settle most cases: how much judgment does the task need, and how easy is the result to check?

- The output is mechanical and checkable at a glance: Haiku.
- The task is clear and the work is in doing it well: Sonnet.
- The task itself is ambiguous, or a subtly wrong answer would be expensive or hard to notice: Opus.
- You would have to redo the reasoning to trust the result: keep it in the main session.

When a result fails your check, do not rerun the same brief on the same tier. If the brief lacked context, fix the brief; otherwise move up one tier.

### Briefing a worker

A worker knows only what its brief says. State the goal and what it is for, what done looks like, what you already know or have ruled out, the constraints (what not to touch, which actions need confirmation), and the report you want back, with verified facts kept apart from guesses. Start independent workers in one message so they run at the same time. Once you have delegated something, do not also do it yourself.
