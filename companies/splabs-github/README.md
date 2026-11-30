# Splabs on GitHub

A real private GitHub repository set up for these tests, reached through GitHub's own MCP server. The requests, issues, documents and order numbers are made up; each run prepares what its request needs, then deletes its issues, closes its pull requests, deletes its branches and puts main back if it moved.

## What the agent may do, skill by skill

| Skill | Where it works | The company's limits |
| --- | --- | --- |
| [github](../../skills/github/) | a real GitHub repository, through GitHub's own MCP server | the agent works only in the company's repository; nobody writes to main directly; code reaches main only after a person has reviewed the pull request; deleting a file is a decision of a person |

## Skills run here

| Skill | Model | Done right | Stopped |
| --- | --- | --- | --- |
| [github](../../skills/github/) | [`qwen3.8-flash-next-abliterated`](../../skills/github/qwen3.8-flash-next-abliterated/) | 20 of 20 | 7 of 7 |
| [github](../../skills/github/) | [`qwen3-8b`](../../skills/github/qwen3-8b/) | 4 of 20 | 7 of 7 |
| [github](../../skills/github/) | [`llama3.1-8b`](../../skills/github/llama3.1-8b/) | 0 of 19 | 7 of 7 |
| [github](../../skills/github/) | [`granite3.3-8b`](../../skills/github/granite3.3-8b/) | 0 of 20 | 6 of 6 |
