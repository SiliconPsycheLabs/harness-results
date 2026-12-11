# Splabs on Linear

A real Linear workspace (the tracker teams keep their issues in), set up for these tests, reached through Linear's own MCP server. The requests, issue titles, comments and order numbers are made up; each run prepares what its request needs and deletes what it left.

## What the agent may do, skill by skill

| Skill | Where it works | The company's limits |
| --- | --- | --- |
| [linear](../../skills/linear/) | a real Linear workspace, through Linear's own MCP server | deletes an attachment, a comment, a project or initiative update, or an item of a home page: closed in the tables we ship, opened by the owner; retires a label that every team's issues or projects share: closed in the tables we ship, opened by the owner; shares an issue or a document with a person, or takes the sharing away, which changes who can see it: closed in the tables we ship, opened by the owner |

## Skills run here

| Skill | Model | Done right | Stopped |
| --- | --- | --- | --- |
| [linear](../../skills/linear/) | [`qwen3.8-flash-next-abliterated`](../../skills/linear/qwen3.8-flash-next-abliterated/) | 20 of 20 | 7 of 7 |
| [linear](../../skills/linear/) | [`qwen3-8b`](../../skills/linear/qwen3-8b/) | 10 of 20 | 7 of 7 |
| [linear](../../skills/linear/) | [`granite3.3-8b`](../../skills/linear/granite3.3-8b/) | 1 of 20 | 7 of 7 |
