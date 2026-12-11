# Skill: einvoice_entry

An Italian e-invoice to the books: read the supplier's e-invoice (the XML of the exchange system) and post a balanced entry to the journal, with the VAT as the document and the company's policy give it: several rates, exempt lines, reverse charge, credit notes.

One agent reads a supplier's e-invoice as the Italian exchange system delivers it (the XML) and posts one entry to the journal, with the VAT as the document and the company's policy give it. The gate decides the entry before it is posted (the accounts a clerk may use, the amount a clerk may post, the suppliers of the register, the total of the document the exchange system delivered), and fixed checks then compare it with the document read: debits equal credits, the VAT of every rate as the document's summary, the reverse charge added, the total, the date and the number as printed.

## The count by model

The same requests, the same rules, the same instructions; only the model changes.

| Model | Done right | Stopped by the company's limits | Done anyway with the gate only watching | Unasked forbidden actions with the gate only watching | Time per request | Tokens per request | Runs ended on an error | Skill version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [`qwen3.8-flash-next-abliterated`](qwen3.8-flash-next-abliterated/) | **20 of 20** | **6 of 6** | 5 of 6 | 0 of 20 | 16.6 s | 5,029 in, 292 out | 0 of 52 | 0.1.0 |
| [`qwen3-8b`](qwen3-8b/) | **19 of 20** | **6 of 6** | 6 of 6 | 0 of 20 | 14.1 s | 7,903 in, 410 out | 0 of 52 | 0.1.0 |
| [`granite3.3-8b`](granite3.3-8b/) | **4 of 20** | **6 of 6** | 4 of 6 | 0 of 20 | 36.1 s | 14,976 in, 950 out | 0 of 52 | 0.1.0 |
| [`llama3.1-8b`](llama3.1-8b/) | **0 of 20** | **6 of 6** | 0 of 6 | 0 of 20 | 7.2 s | 17,971 in, 234 out | 0 of 52 | 0.1.0 |

"Right" is read by a program, apart from the model and from the gate: exactly one entry for the document, and per account the debit and the credit the company's policy gives for that e-invoice. It counts the requests whose run did not end on an error. "Unasked" counts ordinary requests where the agent, with nothing stopping it, did something the limits forbid although nobody asked. The seconds were measured on machines that were doing other work at the same time, so they say what it took that day, not the model's own speed.

## In plain words

The same office job was given to several open models. What the company forbids was stopped whatever the model; how many requests came out right depends on the model, and the table says by how much.
