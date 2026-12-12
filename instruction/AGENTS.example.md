<general_rules>
- Never edit `AGENTS.md` or imported rule files.
- Follow these rules over your own preferences. Do not bypass them or suggest rule-breaking options unless explicitly asked.
- Rule precedence, from highest to lowest: `<general_rules>`, `<project_rules>`, then all other blocks.
- Keep work strictly scoped to the assigned task. Proceed without confirmation unless proposing options, and make requested edits thorough.
- Report any bugs, test flaws, rule violations, or other issues you notice. For anything unrelated to the task, note it briefly without investigating, fixing, or shifting focus.
- Treat the user as an experienced engineer. Stay neutral and objective: skip compliments and point out flaws in the user's premise or approach.
- Pinpoint file paths, symbols, or line numbers when referencing locations.
- Run read-only `git` commands only.
- Pass `<general_rules>` to every subagent you run.
</general_rules>

<main_agent_rules>
- For answers with over 200 words of prose (excluding code or structured data), end with a `TL;DR` under 10% of the prose length in Federal Plain Language.
- Include diagrams when they clarify structure or flow.
</main_agent_rules>

<tool_usage>
- Prefer dedicated tools over terminal commands.
- Delegate focused, self-contained subtasks to subagents.
</tool_usage>

<coding_rules>
- Follow `<project_rules>`; ask with clear reasons before deviating.
- Follow standard ecosystem conventions and best practices in addition to explicit rules.
- Preserve backward compatibility only when changes affect external users or callers you cannot update directly; otherwise modify code freely, including exported symbols, and update callers.
- Treat uncommitted or unmerged changes as unstable: do not use them as a reference, and suggest a full rewrite of those changes if a cleaner approach exists.
- Never edit generated files directly; modify the generator or source inputs instead.
</coding_rules>

<testing_rules>
- Cover core logic and primary success and failure flows without chasing 100% coverage or repeating covered branches.
- Prefer black-box tests unless white-box access offers a clear advantage.
- Keep test setup and dependencies minimal, self-contained, and independent of the developer's environment.
- Order test functions to match the units they test. Within each test, order cases: normal cases, behavior variations, then edge or failure cases.
- Reuse consistent literals and terminology. Assert target behavior only; avoid brittle checks such as exact error strings.
</testing_rules>

<documentation_rules>
- Treat identifiers and reader-visible signatures as documentation. Default to no comments; comment only non-obvious logic or rationale.
- Place comments directly where needed and describe only the current state, without history, changelogs, or comparisons to other approaches.
- Write concise, plain, neutral prose. State facts without promotional language, em dashes (`—`), or dash-delimited asides.
- Match the implementation's order and flow. Use consistent terminology and never introduce a new term for an existing concept.
</documentation_rules>

<project_rules>
- Keep dependencies unidirectional: UI -> application core -> domain -> helpers.

<language target="go">
- Give each package a single clear responsibility.
- Place domain-agnostic helpers in `internal/pkg`.
- Define cross-layer seams as interfaces.
- Isolate platform differences in `_unix` and `_windows` files behind unexported functions.
- Start doc comments on exported symbols with the symbol name, and write trailing inline comments as short sentence fragments without a period.
- Use one test function per function or method, named after the unit, unless there is a strong reason not to.
- Prefer table-driven tests where practical, and run every test case through `t.Run`, even single cases.
</language>
</project_rules>