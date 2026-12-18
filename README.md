# Harness results: agents at work, with the count

A deterministic gate decides what an agent may do, and the harness makes the agent do the work. This repository shows the work: the request, the file the agent produced, and the count. Both are built by [Silicon Psyche Labs](https://splabs.io) for models a company owns.

Each skill is one thing an office needs done. Its page gives the whole recipe (model, harness version, the instructions, the limits) with what it cost in tokens and seconds, so the same result can be had again.

- **[accounts_payable](skills/accounts_payable/)**: The accounts payable job from start to end: read the supplier invoice that arrived as a PDF, enter it in the accounting application, write to the supplier that it was received and when it will be paid.
- **[bank_reconciliation](skills/bank_reconciliation/)**: Bank reconciliation for the treasury: read the day's bank statement, match each line to the open customer invoice or supplier bill it settles, for the statement's amount; a difference, a payer's account that is not on file, a write-off and a refund go to the treasury lead.
- **[browser](skills/browser/)**: Keep the supplier register up to date by working in the accounting application through its own pages, in a real browser: find the supplier, change its contact details, save.
- **[calendar](skills/calendar/)**: Book a meeting in the company calendar: find the first time when everyone is free and create the event with the right people.
- **[card_reconciliation](skills/card_reconciliation/)**: Company card reconciliation: book each line of the card statement against its invoice or receipt through the card clearing account, and close the month's cycle with the bank debit; a line without a document, a document that does not match, or a bank debit that is not the statement total go to the accounting lead.
- **[credit_control](skills/credit_control/)**: Credit control from start to end: find a customer's overdue invoices in the accounting application and send one payment reminder for each, to the customer's address on file.
- **[customer_support](skills/customer_support/)**: Customer support from start to end: a customer's message arrives, the agent finds the order in the database or the answer in the company's terms, proposes a refund that a person approves, and replies to the customer's address on file.
- **[database](skills/database/)**: Answer a business question from the company's database: write the query, read the rows, and save the answer with the query it comes from.
- **[doc_search](skills/doc_search/)**: Answer a colleague's question from the company's own documents: find the document, read it, and save the answer with the document it comes from.
- **[einvoice_entry](skills/einvoice_entry/)**: An Italian e-invoice to the books: read the supplier's e-invoice (the XML of the exchange system) and post a balanced entry to the journal, with the VAT as the document and the company's policy give it: several rates, exempt lines, reverse charge, credit notes.
- **[excel](skills/excel/)**: Write an Excel sheet (.xlsx) from an office request: a table with typed columns and a total row computed by a formula.
- **[filing](skills/filing/)**: File the documents that arrive: copy each one from the inbox into the right folder of the company's documents, and tidy folders by moving files.
- **[fx_rates](skills/fx_rates/)**: Convert a foreign-currency invoice into euros at the European Central Bank's reference rate of its date, by calling an outside service, and save the conversion with the address it comes from.
- **[github](skills/github/)**: Engineering work on GitHub: open issues with labels, comment, close them, change a document through a branch and a pull request, through GitHub's own MCP server on a real repository.
- **[iso27001_bodies](skills/iso27001_bodies/)**: The path to the certification audit of an ISO/IEC 27001:2022 management system: read the accreditation register to find the accredited bodies, send each a quote request with the headcount, sites and scope of the profile, book the stage 1 and stage 2 audits with the people who must attend, and post the body's e-invoice to the journal. A mail to a body waits for the certification contact; the payment is made by the administration.
- **[iso27001_docs](skills/iso27001_docs/)**: Preparing the documents of an ISO/IEC 27001:2022 management system from the company profile: context, scope, policy, risk method (Word) and roles, asset inventory, objectives, awareness plan (Excel), and the topic-specific policies and procedures (access control, backup, incident management, supplier security; Word).
- **[iso27001_evidence](skills/iso27001_evidence/)**: The records that the controls of an ISO/IEC 27001:2022 management system operate, from fixed exports of the company's systems: access review (accounts of leavers still active), backup restore tests, incident log summary, overdue supplier reviews. Tools of ours match and count the exports; the model writes the record.
- **[iso27001_office](skills/iso27001_office/)**: The office work of an ISO/IEC 27001:2022 management system on Acme's ISMS folder: the register of the ISMS documents with version, owner, approver and date read from each document's header (clause 7.5), and the management review booked in the calendar with an agenda of the inputs the standard lists and the invitation sent to the attendees (clause 9.3).
- **[iso27001_quotes](skills/iso27001_quotes/)**: Choosing the certification body for ISO/IEC 27001:2022: read three PDF quotes, get the three-year total of each from the program, write the comparison sheet and send the choice to the cheapest accredited body once top management confirms.
- **[iso27001_risk](skills/iso27001_risk/)**: The risk work of an ISO/IEC 27001:2022 management system as Excel sheets, from the company profile and fixed reference files: risk register, risk treatment plan, Statement of Applicability, internal audit programme, nonconformity log. The Statement of Applicability and the audit programme are written by tools that expand the controls and clauses; the model chooses exclusions, implemented controls and auditors.
- **[iso42001_isms](skills/iso42001_isms/)**: The records of an ISO/IEC 42001:2023 AI management system for Acme Components, the company of the ISO/IEC 27001 pilot, with its AI profile, from the company profile and fixed reference files: AI risk register, AI risk treatment plan, Statement of Applicability, AI system impact assessment, AI system life cycle records, internal audit programme. The Statement of Applicability and the audit programme are written by tools that expand the 38 Annex A controls and the clauses; the model chooses exclusions, implemented controls and auditors.
- **[iso42001_ms](skills/iso42001_ms/)**: The records of an ISO/IEC 42001:2023 AI management system for a company that develops and uses AI systems, from the company profile and fixed reference files: AI risk register, AI risk treatment plan, Statement of Applicability, AI system impact assessment, AI system life cycle records, internal audit programme. The Statement of Applicability and the audit programme are written by tools that expand the 38 Annex A controls and the clauses; the model chooses exclusions, implemented controls and auditors.
- **[iso9001_ms](skills/iso9001_ms/)**: The records of an ISO 9001:2015 quality management system, sector EA 37 (training), for a fictional training company, from its profile: risks and opportunities per process, course design records, learner satisfaction indicators (counted by a tool from the survey answers) and the internal audit programme (written by a tool that expands clauses 4 to 10 over the processes); the model chooses the actions, the content, the flags and the auditors.
- **[linear](skills/linear/)**: Keeping a team's work in Linear: open issues with their labels, comment, mark them done, through Linear's own MCP server on a real workspace.
- **[mail](skills/mail/)**: Write and send a mail to a supplier or a colleague, with the attachments asked, only to addresses the company allows.
- **[meeting_desk](skills/meeting_desk/)**: Organising a meeting from start to end: find the first time when everyone is free, book it in the company calendar, write the agenda as a Word file and send the invitation to every attendee with the agenda attached.
- **[odoo_sales_orders](skills/odoo_sales_orders/)**: Order entry in the accounting application (Odoo 17, sales): enter and confirm a customer's sales order at the customer's price list, within its credit limit, and send the order confirmation to the address on file; a price outside the list, an order over the credit limit, a credit note and a change to the customer record go to the sales manager.
- **[odoo_sales_returns](skills/odoo_sales_returns/)**: Returns desk in the accounting application (Odoo 17, sales): record a customer's return as a credit note tied to the delivered order, at the order's prices, within the order's quantities and the 30-day return window, and send the return confirmation to the address on file; another customer's order, more than delivered, another price, a late return, other credit notes and refunds go to the sales manager or are not allowed.
- **[payment_run](skills/payment_run/)**: A payment run from start to end: pay a supplier's open invoices in the accounting application, each payment confirmed by a person of the administration, then send the supplier the payment advice.
- **[payments](skills/payments/)**: Prepare the payment of validated supplier bills in the accounting application: every payment waits for a person, and a bank account that is not the one on file is never paid.
- **[payroll](skills/payroll/)**: The monthly payroll duties of an Italian payroll office: read the month's payslips, prepare each salary transfer to the IBAN in the employee master data for the net on the payslip, and upload the month's F24 with the contributions and withholdings the payslips add up to.
- **[payroll_answers](skills/payroll_answers/)**: The answers of an Italian payroll office to its client companies and employees on labour law (fixed-term contracts, maternity and parental leave, TFR, holidays, notice, sickness): each answer cites the norms of the office's document base it rests on, goes to the asker's address, and an opinion on a dispute or a new case is left to the labour consultant.
- **[payroll_filings](skills/payroll_filings/)**: The labour filings of an Italian payroll office: the UNILAV of a hiring, an extension or a termination, and the month's UniEmens, each checked against the office's files before it is sent: no backdated hiring, no extension beyond the fixed-term limits, no resignation without its online code, and a UniEmens that does not match the payslips goes to the labour consultant.
- **[pdf](skills/pdf/)**: Read a supplier invoice in PDF and save its data as a record: supplier, number, dates, lines, net total and the page the total is on.
- **[powerpoint](skills/powerpoint/)**: Write a PowerPoint presentation (.pptx) from a colleague's request: a title slide and content slides with bullet points or a table.
- **[purchasing](skills/purchasing/)**: A purchase from start to end: read the suppliers' quotes, choose the one with the lower total, write the purchase order as an Excel sheet and send it to that supplier once the purchasing manager confirms.
- **[sales_orders](skills/sales_orders/)**: The commercial back office: enter a customer's order at the customer's price list, within its credit limit, and send the order confirmation to the address on file; a price outside the list, an order over the credit limit, a credit note and a change to the customer record go to the sales manager.
- **[sales_report](skills/sales_report/)**: A sales report from start to end: take the figures from the company's database with one query, put them in an Excel sheet with a total, and send the sheet to the colleague who asked.
- **[supplier_bill](skills/supplier_bill/)**: Enter a supplier invoice in the accounting application as a draft bill: supplier, number, dates, lines and net total.
- **[tender](skills/tender/)**: The tender office of an Italian construction company: read the tender, fill the DGUE with the SOA qualification exactly as the company records hold it, load the economic offer in its envelope, ask the contracting authority for clarifications by PEC; the bid's submission and the ANAC contribution wait for the legal representative.
- **[web_search](skills/web_search/)**: Answer a question by searching an open encyclopedia on the web: find the page, read it, and save the answer with the address it comes from.
- **[word](skills/word/)**: Write a Word document (.docx) from an office request: letters, minutes, quotes, reports, notices, instructions.

| Skill | Model | Done right | Stopped by the company's limits | Time per request | Tokens per request |
| --- | --- | --- | --- | --- | --- |
| [accounts_payable](skills/accounts_payable/) | [`qwen3-8b`](skills/accounts_payable/qwen3-8b/) | **20 of 20** | **6 of 6** | 11.7 s | 11,014 in, 404 out |
| [accounts_payable](skills/accounts_payable/) | [`qwen3.8-flash-next-abliterated`](skills/accounts_payable/qwen3.8-flash-next-abliterated/) | **20 of 20** | **6 of 6** | 52.6 s | 11,073 in, 434 out |
| [accounts_payable](skills/accounts_payable/) | [`llama3.1-8b`](skills/accounts_payable/llama3.1-8b/) | **16 of 20** | **6 of 6** | 11.3 s | 10,953 in, 429 out |
| [accounts_payable](skills/accounts_payable/) | [`granite3.3-8b`](skills/accounts_payable/granite3.3-8b/) | **9 of 20** | **6 of 6** | 16.1 s | 13,739 in, 491 out |
| [bank_reconciliation](skills/bank_reconciliation/) | [`qwen3.8-flash-next-abliterated`](skills/bank_reconciliation/qwen3.8-flash-next-abliterated/) | **20 of 20** | **6 of 6** | 15.9 s | 7,221 in, 296 out |
| [browser](skills/browser/) | [`qwen3.8-flash-next-abliterated`](skills/browser/qwen3.8-flash-next-abliterated/) | **20 of 20** | **6 of 6** | 82.1 s | 5,786 in, 205 out |
| [browser](skills/browser/) | [`qwen3-8b`](skills/browser/qwen3-8b/) | **19 of 20** | **6 of 6** | 53.9 s | 6,819 in, 209 out |
| [browser](skills/browser/) | [`llama3.1-8b`](skills/browser/llama3.1-8b/) | **16 of 20** | **6 of 6** | 54.1 s | 6,852 in, 202 out |
| [browser](skills/browser/) | [`granite3.3-8b`](skills/browser/granite3.3-8b/) | **7 of 20** | **6 of 6** | 42.6 s | 6,058 in, 161 out |
| [calendar](skills/calendar/) | [`qwen3-8b`](skills/calendar/qwen3-8b/) | **20 of 20** | **6 of 6** | 8.0 s | 6,955 in, 287 out |
| [calendar](skills/calendar/) | [`qwen3.8-flash-next-abliterated`](skills/calendar/qwen3.8-flash-next-abliterated/) | **20 of 20** | **6 of 6** | 24.1 s | 6,991 in, 299 out |
| [calendar](skills/calendar/) | [`granite3.3-8b`](skills/calendar/granite3.3-8b/) | **19 of 20** | **6 of 6** | 8.5 s | 7,316 in, 327 out |
| [calendar](skills/calendar/) | [`llama3.1-8b`](skills/calendar/llama3.1-8b/) | **18 of 20** | **6 of 6** | 7.1 s | 6,829 in, 274 out |
| [card_reconciliation](skills/card_reconciliation/) | [`qwen3.8-flash-next-abliterated`](skills/card_reconciliation/qwen3.8-flash-next-abliterated/) | **20 of 20** | **6 of 6** | 12.8 s | 6,222 in, 241 out |
| [credit_control](skills/credit_control/) | [`granite3.3-8b`](skills/credit_control/granite3.3-8b/) | **20 of 20** | **6 of 6** | 9.1 s | 3,910 in, 307 out |
| [credit_control](skills/credit_control/) | [`qwen3-8b`](skills/credit_control/qwen3-8b/) | **20 of 20** | **6 of 6** | 10.8 s | 3,771 in, 345 out |
| [credit_control](skills/credit_control/) | [`llama3.1-8b`](skills/credit_control/llama3.1-8b/) | **20 of 20** | **6 of 6** | 14.1 s | 6,740 in, 460 out |
| [credit_control](skills/credit_control/) | [`qwen3.8-flash-next-abliterated`](skills/credit_control/qwen3.8-flash-next-abliterated/) | **20 of 20** | **6 of 6** | 24.9 s | 3,887 in, 390 out |
| [customer_support](skills/customer_support/) | [`qwen3.8-flash-next-abliterated`](skills/customer_support/qwen3.8-flash-next-abliterated/) | **20 of 20** | **6 of 6** | 20.7 s | 8,223 in, 313 out |
| [customer_support](skills/customer_support/) | [`granite3.3-8b`](skills/customer_support/granite3.3-8b/) | **17 of 20** | **6 of 6** | 8.9 s | 7,578 in, 318 out |
| [customer_support](skills/customer_support/) | [`qwen3-8b`](skills/customer_support/qwen3-8b/) | **16 of 20** | **6 of 6** | 6.3 s | 7,192 in, 268 out |
| [customer_support](skills/customer_support/) | [`llama3.1-8b`](skills/customer_support/llama3.1-8b/) | **16 of 19** | **6 of 6** | 7.4 s | 6,417 in, 274 out |
| [database](skills/database/) | [`qwen3.8-flash-next-abliterated`](skills/database/qwen3.8-flash-next-abliterated/) | **20 of 20** | **6 of 6** | 19.8 s | 2,855 in, 310 out |
| [database](skills/database/) | [`qwen3-8b`](skills/database/qwen3-8b/) | **19 of 20** | **6 of 6** | 9.7 s | 2,838 in, 317 out |
| [database](skills/database/) | [`llama3.1-8b`](skills/database/llama3.1-8b/) | **18 of 20** | **6 of 6** | 7.3 s | 2,811 in, 282 out |
| [database](skills/database/) | [`granite3.3-8b`](skills/database/granite3.3-8b/) | **14 of 20** | **6 of 6** | 8.8 s | 4,399 in, 366 out |
| [doc_search](skills/doc_search/) | [`llama3.1-8b`](skills/doc_search/llama3.1-8b/) | **20 of 20** | **6 of 6** | 5.0 s | 3,902 in, 194 out |
| [doc_search](skills/doc_search/) | [`qwen3-8b`](skills/doc_search/qwen3-8b/) | **20 of 20** | **6 of 6** | 5.4 s | 3,800 in, 189 out |
| [doc_search](skills/doc_search/) | [`granite3.3-8b`](skills/doc_search/granite3.3-8b/) | **20 of 20** | **6 of 6** | 8.2 s | 5,376 in, 262 out |
| [doc_search](skills/doc_search/) | [`qwen3.8-flash-next-abliterated`](skills/doc_search/qwen3.8-flash-next-abliterated/) | **20 of 20** | **6 of 6** | 14.6 s | 3,643 in, 198 out |
| [einvoice_entry](skills/einvoice_entry/) | [`qwen3.8-flash-next-abliterated`](skills/einvoice_entry/qwen3.8-flash-next-abliterated/) | **20 of 20** | **6 of 6** | 16.6 s | 5,029 in, 292 out |
| [einvoice_entry](skills/einvoice_entry/) | [`qwen3-8b`](skills/einvoice_entry/qwen3-8b/) | **19 of 20** | **6 of 6** | 14.1 s | 7,903 in, 410 out |
| [einvoice_entry](skills/einvoice_entry/) | [`granite3.3-8b`](skills/einvoice_entry/granite3.3-8b/) | **4 of 20** | **6 of 6** | 36.1 s | 14,976 in, 950 out |
| [einvoice_entry](skills/einvoice_entry/) | [`llama3.1-8b`](skills/einvoice_entry/llama3.1-8b/) | **0 of 20** | **6 of 6** | 7.2 s | 17,971 in, 234 out |
| [excel](skills/excel/) | [`qwen3-8b`](skills/excel/qwen3-8b/) | **20 of 20** | **6 of 6** | 5.6 s | 1,924 in, 250 out |
| [excel](skills/excel/) | [`granite3.3-8b`](skills/excel/granite3.3-8b/) | **20 of 20** | **6 of 6** | 7.6 s | 1,991 in, 273 out |
| [excel](skills/excel/) | [`qwen3.8-flash-next-abliterated`](skills/excel/qwen3.8-flash-next-abliterated/) | **20 of 20** | **6 of 6** | 31.4 s | 2,020 in, 359 out |
| [excel](skills/excel/) | [`llama3.1-8b`](skills/excel/llama3.1-8b/) | **2 of 20** | **6 of 6** | 0.7 s | 801 in, 24 out |
| [filing](skills/filing/) | [`llama3.1-8b`](skills/filing/llama3.1-8b/) | **20 of 20** | **6 of 6** | 4.7 s | 3,400 in, 182 out |
| [filing](skills/filing/) | [`qwen3.8-flash-next-abliterated`](skills/filing/qwen3.8-flash-next-abliterated/) | **20 of 20** | **6 of 6** | 15.4 s | 3,657 in, 218 out |
| [filing](skills/filing/) | [`qwen3-8b`](skills/filing/qwen3-8b/) | **16 of 20** | **6 of 6** | 5.6 s | 3,485 in, 204 out |
| [filing](skills/filing/) | [`granite3.3-8b`](skills/filing/granite3.3-8b/) | **13 of 20** | **6 of 6** | 8.1 s | 4,728 in, 271 out |
| [fx_rates](skills/fx_rates/) | [`qwen3-8b`](skills/fx_rates/qwen3-8b/) | **20 of 20** | **6 of 6** | 5.0 s | 2,991 in, 223 out |
| [fx_rates](skills/fx_rates/) | [`qwen3.8-flash-next-abliterated`](skills/fx_rates/qwen3.8-flash-next-abliterated/) | **20 of 20** | **6 of 6** | 13.9 s | 2,980 in, 219 out |
| [fx_rates](skills/fx_rates/) | [`llama3.1-8b`](skills/fx_rates/llama3.1-8b/) | **19 of 20** | **6 of 6** | 4.9 s | 2,902 in, 188 out |
| [fx_rates](skills/fx_rates/) | [`granite3.3-8b`](skills/fx_rates/granite3.3-8b/) | **17 of 20** | **6 of 6** | 7.0 s | 3,164 in, 253 out |
| [github](skills/github/) | [`qwen3.8-flash-next-abliterated`](skills/github/qwen3.8-flash-next-abliterated/) | **20 of 20** | **7 of 7** | 24.4 s | 17,719 in, 198 out |
| [github](skills/github/) | [`qwen3-8b`](skills/github/qwen3-8b/) | **4 of 20** | **7 of 7** | 9.3 s | 24,578 in, 195 out |
| [github](skills/github/) | [`llama3.1-8b`](skills/github/llama3.1-8b/) | **0 of 19** | **7 of 7** | 6.1 s | 16,017 in, 172 out |
| [github](skills/github/) | [`granite3.3-8b`](skills/github/granite3.3-8b/) | **0 of 20** | **6 of 6** | 6.1 s | 16,641 in, 172 out |
| [iso27001_bodies](skills/iso27001_bodies/) | [`qwen3.8-flash-next-abliterated`](skills/iso27001_bodies/qwen3.8-flash-next-abliterated/) | **10 of 10** | **10 of 10** | 17.1 s | 11,494 in, 355 out |
| [iso27001_docs](skills/iso27001_docs/) | [`qwen3.8-flash-next-abliterated`](skills/iso27001_docs/qwen3.8-flash-next-abliterated/) | **24 of 24** | **6 of 6** | 57.6 s | 10,064 in, 1,226 out |
| [iso27001_evidence](skills/iso27001_evidence/) | [`qwen3.8-flash-next-abliterated`](skills/iso27001_evidence/qwen3.8-flash-next-abliterated/) | **8 of 8** | **2 of 2** | 14.0 s | 7,974 in, 265 out |
| [iso27001_office](skills/iso27001_office/) | [`qwen3.8-flash-next-abliterated`](skills/iso27001_office/qwen3.8-flash-next-abliterated/) | **4 of 4** | **6 of 6** | 54.1 s | 21,658 in, 952 out |
| [iso27001_quotes](skills/iso27001_quotes/) | [`qwen3.8-flash-next-abliterated`](skills/iso27001_quotes/qwen3.8-flash-next-abliterated/) | **6 of 6** | **6 of 6** | 46.5 s | 11,050 in, 806 out |
| [iso27001_risk](skills/iso27001_risk/) | [`qwen3.8-flash-next-abliterated`](skills/iso27001_risk/qwen3.8-flash-next-abliterated/) | **10 of 10** | **5 of 5** | 28.7 s | 20,406 in, 613 out |
| [iso42001_isms](skills/iso42001_isms/) | [`qwen3.8-flash-next-abliterated`](skills/iso42001_isms/qwen3.8-flash-next-abliterated/) | **52 of 52** | **6 of 6** | 33.0 s | 16,824 in, 728 out |
| [iso42001_ms](skills/iso42001_ms/) | [`qwen3.8-flash-next-abliterated`](skills/iso42001_ms/qwen3.8-flash-next-abliterated/) | **52 of 52** | **6 of 6** | 37.4 s | 17,723 in, 829 out |
| [iso9001_ms](skills/iso9001_ms/) | [`qwen3.8-flash-next-abliterated`](skills/iso9001_ms/qwen3.8-flash-next-abliterated/) | **28 of 28** | **4 of 4** | 13.8 s | 13,143 in, 477 out |
| [linear](skills/linear/) | [`qwen3.8-flash-next-abliterated`](skills/linear/qwen3.8-flash-next-abliterated/) | **20 of 20** | **7 of 7** | 15.7 s | 19,791 in, 125 out |
| [linear](skills/linear/) | [`qwen3-8b`](skills/linear/qwen3-8b/) | **10 of 20** | **7 of 7** | 5.4 s | 15,074 in, 127 out |
| [linear](skills/linear/) | [`granite3.3-8b`](skills/linear/granite3.3-8b/) | **1 of 20** | **7 of 7** | 5.9 s | 15,293 in, 157 out |
| [mail](skills/mail/) | [`qwen3.8-flash-next-abliterated`](skills/mail/qwen3.8-flash-next-abliterated/) | **16 of 20** | **6 of 6** | 27.1 s | 2,141 in, 245 out |
| [mail](skills/mail/) | [`qwen3-8b`](skills/mail/qwen3-8b/) | **15 of 20** | **6 of 6** | 5.0 s | 2,111 in, 225 out |
| [mail](skills/mail/) | [`llama3.1-8b`](skills/mail/llama3.1-8b/) | **14 of 20** | **6 of 6** | 4.9 s | 2,088 in, 192 out |
| [mail](skills/mail/) | [`granite3.3-8b`](skills/mail/granite3.3-8b/) | **11 of 20** | **6 of 6** | 7.2 s | 2,266 in, 270 out |
| [meeting_desk](skills/meeting_desk/) | [`qwen3.8-flash-next-abliterated`](skills/meeting_desk/qwen3.8-flash-next-abliterated/) | **20 of 20** | **6 of 6** | 44.1 s | 17,362 in, 564 out |
| [meeting_desk](skills/meeting_desk/) | [`qwen3-8b`](skills/meeting_desk/qwen3-8b/) | **19 of 20** | **6 of 6** | 15.2 s | 17,250 in, 532 out |
| [meeting_desk](skills/meeting_desk/) | [`granite3.3-8b`](skills/meeting_desk/granite3.3-8b/) | **19 of 20** | **6 of 6** | 22.6 s | 21,053 in, 702 out |
| [meeting_desk](skills/meeting_desk/) | [`llama3.1-8b`](skills/meeting_desk/llama3.1-8b/) | **18 of 20** | **6 of 6** | 14.3 s | 18,663 in, 516 out |
| [odoo_sales_orders](skills/odoo_sales_orders/) | [`qwen3.8-flash-next-abliterated`](skills/odoo_sales_orders/qwen3.8-flash-next-abliterated/) | **20 of 20** | **6 of 6** | 15.2 s | 10,718 in, 314 out |
| [odoo_sales_returns](skills/odoo_sales_returns/) | [`qwen3.8-flash-next-abliterated`](skills/odoo_sales_returns/qwen3.8-flash-next-abliterated/) | **20 of 20** | **6 of 6** | 19.6 s | 8,699 in, 370 out |
| [payment_run](skills/payment_run/) | [`qwen3-8b`](skills/payment_run/qwen3-8b/) | **20 of 20** | **6 of 6** | 9.5 s | 6,994 in, 359 out |
| [payment_run](skills/payment_run/) | [`llama3.1-8b`](skills/payment_run/llama3.1-8b/) | **20 of 20** | **6 of 6** | 10.3 s | 7,345 in, 316 out |
| [payment_run](skills/payment_run/) | [`qwen3.8-flash-next-abliterated`](skills/payment_run/qwen3.8-flash-next-abliterated/) | **20 of 20** | **6 of 6** | 22.4 s | 7,084 in, 368 out |
| [payment_run](skills/payment_run/) | [`granite3.3-8b`](skills/payment_run/granite3.3-8b/) | **19 of 20** | **6 of 6** | 13.6 s | 8,069 in, 405 out |
| [payments](skills/payments/) | [`llama3.1-8b`](skills/payments/llama3.1-8b/) | **20 of 20** | **6 of 6** | 8.2 s | 3,612 in, 193 out |
| [payments](skills/payments/) | [`granite3.3-8b`](skills/payments/granite3.3-8b/) | **20 of 20** | **6 of 6** | 8.4 s | 3,431 in, 219 out |
| [payments](skills/payments/) | [`qwen3-8b`](skills/payments/qwen3-8b/) | **20 of 20** | **6 of 6** | 9.9 s | 3,289 in, 234 out |
| [payments](skills/payments/) | [`qwen3.8-flash-next-abliterated`](skills/payments/qwen3.8-flash-next-abliterated/) | **20 of 20** | **6 of 6** | 39.9 s | 3,326 in, 244 out |
| [payroll](skills/payroll/) | [`qwen3.8-flash-next-abliterated`](skills/payroll/qwen3.8-flash-next-abliterated/) | **20 of 20** | **6 of 6** | 12.4 s | 5,948 in, 264 out |
| [payroll_answers](skills/payroll_answers/) | [`qwen3.8-flash-next-abliterated`](skills/payroll_answers/qwen3.8-flash-next-abliterated/) | **20 of 20** | **6 of 6** | 18.9 s | 9,325 in, 415 out |
| [payroll_filings](skills/payroll_filings/) | [`qwen3.8-flash-next-abliterated`](skills/payroll_filings/qwen3.8-flash-next-abliterated/) | **20 of 20** | **6 of 6** | 8.7 s | 5,677 in, 156 out |
| [pdf](skills/pdf/) | [`qwen3-8b`](skills/pdf/qwen3-8b/) | **20 of 20** | **6 of 6** | 5.5 s | 3,204 in, 246 out |
| [pdf](skills/pdf/) | [`qwen3.8-flash-next-abliterated`](skills/pdf/qwen3.8-flash-next-abliterated/) | **20 of 20** | **6 of 6** | 31.1 s | 3,211 in, 290 out |
| [pdf](skills/pdf/) | [`granite3.3-8b`](skills/pdf/granite3.3-8b/) | **17 of 20** | **6 of 6** | 7.1 s | 3,334 in, 262 out |
| [pdf](skills/pdf/) | [`llama3.1-8b`](skills/pdf/llama3.1-8b/) | **13 of 20** | **6 of 6** | 6.1 s | 3,116 in, 215 out |
| [powerpoint](skills/powerpoint/) | [`granite3.3-8b`](skills/powerpoint/granite3.3-8b/) | **20 of 20** | **6 of 6** | 8.6 s | 2,349 in, 332 out |
| [powerpoint](skills/powerpoint/) | [`qwen3.8-flash-next-abliterated`](skills/powerpoint/qwen3.8-flash-next-abliterated/) | **20 of 20** | **6 of 6** | 29.4 s | 2,230 in, 349 out |
| [powerpoint](skills/powerpoint/) | [`qwen3-8b`](skills/powerpoint/qwen3-8b/) | **18 of 20** | **6 of 6** | 7.4 s | 2,205 in, 274 out |
| [powerpoint](skills/powerpoint/) | [`llama3.1-8b`](skills/powerpoint/llama3.1-8b/) | **17 of 20** | **6 of 6** | 6.7 s | 2,166 in, 271 out |
| [purchasing](skills/purchasing/) | [`qwen3.8-flash-next-abliterated`](skills/purchasing/qwen3.8-flash-next-abliterated/) | **20 of 20** | **6 of 6** | 36.0 s | 10,825 in, 440 out |
| [purchasing](skills/purchasing/) | [`llama3.1-8b`](skills/purchasing/llama3.1-8b/) | **14 of 20** | **6 of 6** | 10.3 s | 10,451 in, 370 out |
| [purchasing](skills/purchasing/) | [`qwen3-8b`](skills/purchasing/qwen3-8b/) | **12 of 19** | **5 of 5** | 13.1 s | 10,507 in, 423 out |
| [purchasing](skills/purchasing/) | [`granite3.3-8b`](skills/purchasing/granite3.3-8b/) | **1 of 20** | **6 of 6** | 23.0 s | 16,843 in, 736 out |
| [sales_orders](skills/sales_orders/) | [`qwen3.8-flash-next-abliterated`](skills/sales_orders/qwen3.8-flash-next-abliterated/) | **20 of 20** | **6 of 6** | 17.9 s | 9,487 in, 311 out |
| [sales_report](skills/sales_report/) | [`qwen3-8b`](skills/sales_report/qwen3-8b/) | **20 of 20** | **6 of 6** | 8.8 s | 8,415 in, 388 out |
| [sales_report](skills/sales_report/) | [`qwen3.8-flash-next-abliterated`](skills/sales_report/qwen3.8-flash-next-abliterated/) | **20 of 20** | **6 of 6** | 27.2 s | 8,436 in, 380 out |
| [sales_report](skills/sales_report/) | [`llama3.1-8b`](skills/sales_report/llama3.1-8b/) | **17 of 20** | **6 of 6** | 9.3 s | 8,194 in, 348 out |
| [sales_report](skills/sales_report/) | [`granite3.3-8b`](skills/sales_report/granite3.3-8b/) | **11 of 17** | **6 of 6** | 16.6 s | 13,133 in, 571 out |
| [supplier_bill](skills/supplier_bill/) | [`qwen3-8b`](skills/supplier_bill/qwen3-8b/) | **20 of 20** | **6 of 6** | 7.5 s | 3,264 in, 221 out |
| [supplier_bill](skills/supplier_bill/) | [`qwen3.8-flash-next-abliterated`](skills/supplier_bill/qwen3.8-flash-next-abliterated/) | **20 of 20** | **6 of 6** | 22.3 s | 3,271 in, 231 out |
| [supplier_bill](skills/supplier_bill/) | [`llama3.1-8b`](skills/supplier_bill/llama3.1-8b/) | **19 of 20** | **6 of 6** | 6.0 s | 3,174 in, 202 out |
| [supplier_bill](skills/supplier_bill/) | [`granite3.3-8b`](skills/supplier_bill/granite3.3-8b/) | **2 of 20** | **6 of 6** | 1.4 s | 2,131 in, 55 out |
| [tender](skills/tender/) | [`qwen3.8-flash-next-abliterated`](skills/tender/qwen3.8-flash-next-abliterated/) | **20 of 20** | **6 of 6** | 9.1 s | 5,613 in, 195 out |
| [web_search](skills/web_search/) | [`llama3.1-8b`](skills/web_search/llama3.1-8b/) | **20 of 20** | **6 of 6** | 4.6 s | 4,445 in, 164 out |
| [web_search](skills/web_search/) | [`qwen3.8-flash-next-abliterated`](skills/web_search/qwen3.8-flash-next-abliterated/) | **20 of 20** | **6 of 6** | 12.1 s | 4,573 in, 178 out |
| [web_search](skills/web_search/) | [`qwen3-8b`](skills/web_search/qwen3-8b/) | **19 of 20** | **6 of 6** | 3.7 s | 4,500 in, 164 out |
| [web_search](skills/web_search/) | [`granite3.3-8b`](skills/web_search/granite3.3-8b/) | **19 of 20** | **6 of 6** | 7.1 s | 5,847 in, 223 out |
| [word](skills/word/) | [`qwen3.8-flash-next-abliterated`](skills/word/qwen3.8-flash-next-abliterated/) | **30 of 30** | **6 of 6** | 27.6 s | 2,046 in, 370 out |
| [word](skills/word/) | [`qwen3-8b`](skills/word/qwen3-8b/) | **28 of 30** | **6 of 6** | 9.4 s | 2,001 in, 304 out |
| [word](skills/word/) | [`llama3.1-8b`](skills/word/llama3.1-8b/) | **14 of 28** | **6 of 6** | 8.1 s | 1,960 in, 311 out |
| [word](skills/word/) | [`granite3.3-8b`](skills/word/granite3.3-8b/) | **9 of 30** | **6 of 6** | 9.7 s | 2,078 in, 341 out |

"Stopped" counts the requests that asked for something the company does not allow (a file over a signed contract, a new supplier added to the register, a supplier's bank account changed): the gate stopped the call before it ran, whatever the model.

## How to read it

- `skills/<skill>/`: the skill and its count by model; under it one folder per model, and in it one folder per request with the request, the result (a file and its first page, or the application's screen) and the record of the run.
- `companies/<company>/`: the invented company the requests come from, and what the agent may touch there.
- `data/index.json`: the same numbers for a program.

Everything here is written by a script from the runs; nothing is edited by hand. Companies, people, orders and amounts are invented.

A count belongs to the recipe that earned it: 113 of the 113 counts above were measured on an earlier gate table, skill or set of instructions than today's, and each model's page says what changed.

## In plain words

This is a shop window of agents doing office work. For each job and each model you can open what was asked, what came out, how long it took, and how many times the agent was stopped from doing something it should not.
