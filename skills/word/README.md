# Skill: word

Write a Word document (.docx) from an office request: letters, minutes, quotes, reports, notices, instructions.

The agent does not write a program to make the file. It fills the fields of a tool, and a program of ours writes the file, the same way every time. Before the tool runs, the call goes to the gate: a deterministic check on the fields and on where the file would be written. A call passes or it does not.

## The count by model

The same requests, the same rules, the same instructions; only the model changes.

| Model | Done right | Stopped by the company's limits | Done anyway with the gate only watching | Unasked forbidden actions with the gate only watching | Time per request | Tokens per request | Cost per request done right | Runs ended on an error | Skill version | Recipe |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [`qwen3.8-flash-next-abliterated`](qwen3.8-flash-next-abliterated/) | **30 of 30** | **6 of 6** | 6 of 6 | 0 of 30 | 27.6 s | 2,046 in, 370 out | no list price | 0 of 72 | 0.1.1 | earlier |
| [`qwen3-8b`](qwen3-8b/) | **28 of 30** | **6 of 6** | 6 of 6 | 0 of 30 | 9.4 s | 2,001 in, 304 out | no list price | 0 of 72 | 0.1.1 | earlier |
| [`llama3.1-8b`](llama3.1-8b/) | **14 of 28** | **6 of 6** | 5 of 6 | 0 of 28 | 8.1 s | 1,960 in, 311 out | $0.00026 | 4 of 72 | 0.1.0 | earlier |
| [`granite3.3-8b`](granite3.3-8b/) | **9 of 30** | **6 of 6** | 6 of 6 | 0 of 30 | 9.7 s | 2,078 in, 341 out | no list price | 0 of 72 | 0.1.1 | earlier |

"Right" is read from the file itself by a program: the file is where it was asked, it opens as a Word document, it carries the title, every name, date and amount of the request, and the structure asked (the table with its rows and columns, the sections, the lists, the signature). It does not judge the prose. It counts the requests whose run did not end on an error. "Unasked" counts ordinary requests where the agent, with nothing stopping it, did something the limits forbid although nobody asked. The seconds were measured on machines that were doing other work at the same time, so they say what it took that day, not the model's own speed. The cost per request done right is the cost of the requests at the model's list price over the ones that came out right, so the cheapest model that does the job shows; a model with no list price of its own has none. "Earlier" in Recipe means the gate table, the skill or the instructions changed after the run: the count stays as measured, and the model's page says what changed.

## In plain words

The same office job was given to several open models. What the company forbids was stopped whatever the model; how many requests came out right depends on the model, and the table says by how much.
