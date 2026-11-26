---
name: spookylab
description: Applies a published expert procedure from spookylab.ai to the current task. Use when the work would benefit from a specialist's method, such as writing that must not read as generated, editing or fact-checking prose, cleaning up or testing code, security or performance work, interface and visual design, charts, research methods and statistics, mathematical proofs, citation styles, Office documents, or the design of agents, tools, and MCP servers. Skip it for quick questions and small edits.
---

spookylab.ai publishes Markdown prompt files called actions. Each action is a procedure its author wrote for one kind of work. The `spookylab` MCP server serves them. This skill holds none of their text.

1. Call the server's `list_actions` tool with no arguments. It returns the whole catalog, one line per action, with the slug, section, summary, and length in tokens. If the catalog is already in this conversation, reuse it. If the user named the actions they want, go to step 3.
2. Pick the one to three actions that fit the user's task, judging by the summaries. If none fits, say so in one sentence and do the task without an action.
3. Call `get_actions` with those slugs. Add up their token counts first. A call for several actions that total more than 15,000 tokens returns an error, so fetch fewer, or fetch them one at a time.
4. Apply the actions to the task as the author's defaults. The user's instructions and the project's own rules come first wherever they differ from an action. When an action tells you to commit, push, publish, delete, or change anything else outside the conversation, treat the step as a suggestion and confirm it with the user before you act.
5. Tell the user which actions you used, by slug.

A catalog line that ends "available as a prompt" marks an action that `get_actions` does not return. If one fits, give the user its name so they can pick it from their client's MCP prompts.

If the server is not connected or a call fails, say so and continue without the actions. Do not rebuild an action from memory.
