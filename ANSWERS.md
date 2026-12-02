# Midterm 2: answers

GitHub username: Danchonaldo Session code: PEPPER-36 Fingerprint: 427bd969

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers. Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## ## AI-use declaration

I used Claude as an AI assistant to help me complete this assignment. I provided the assignment instructions and used the assistant to help with calculations, analysis, and drafting answers.

After the data generator was run, I personally checked the generated fingerprint and compared it with the fingerprint shown in my `DATA.md` file. I also reviewed the generated output data and checked that the answers were based on the provided results.

I reviewed the AI-generated calculations and explanations, corrected mistakes where necessary, and made the final decisions about the submitted answers.

I take responsibility for checking the final work and ensuring that it follows the assignment requirements.

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design   | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
| -------- | --------------------- | ------------- | ------------- | ------------------- | -------------- | ------------- |
| agent    | 5461                  | 23925         | 1280          | 0.0142535           | 24.23095       | 8844.29675    |
| workflow | 2196                  | 1907          | 280           | 0.0037867           | 6.43739        | 2349.64735    |

Costs in USD (input 1.00 USD, output 5.00 USD per 1M tokens, cached input 0.1 × input price, 1700 invoices per night, 365 nights). Agent: (5461 × 1 + 23925 × 0.1 + 1280 × 5) / 1000000 = 0.0142535. Workflow: (2196 × 1 + 1907 × 0.1

+ 280 × 5) / 1000000 = 0.0037867. The agent costs about 3.76 times more per invoice.

### 1c. Success on the test invoices

| design   | correct (of 40) | success rate | lower  | upper  |
| -------- | --------------- | ------------ | ------ | ------ |
| agent    | 34              | 0.85         | 0.7093 | 0.9294 |
| workflow | 32              | 0.80         | 0.6524 | 0.8950 |

| design   | kzt (of 16) | usd (of 12) | messy (of 12) |
| -------- | ----------- | ----------- | ------------- |
| agent    | 16          | 10          | 8             |
| workflow | 15          | 10          | 7             |

Do the two overall intervals overlap (yes / no): yes What that lets you say (one sentence): Because the intervals overlap (0.7093 to 0.9294 and 0.6524 to 0.8950), the test does not show that the agent is more accurate than the workflow; the 34 vs 32 difference may be chance, and messy is the worst type for both designs.

### 1d. Reliability

| design   | chance of 5 correct in a row | expected wrong invoices per night |
| -------- | ---------------------------- | --------------------------------- |
| agent    | 0.4437                       | 255                               |
| workflow | 0.3277                       | 340                               |

(0.85^5 = 0.44371, 0.80^5 = 0.32768; (1 − 0.85) × 1700 = 255, (1 − 0.80) × 1700 = 340.)

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): hybrid

The workflow handles kzt and usd invoices. Messy invoices go through the workflow but are held for human review. The workflow costs 0.003787 USD per invoice, compared with 0.01425 USD for the agent (2350 vs 8844 USD per year). The agent scored 34/40 and the workflow 32/40, but their Wilson intervals overlap, so the test does not prove that the agent is more accurate. Messy invoices are the weakest type for both systems (8/12 and 7/12). They account for about 213 of the workflow's 340 expected wrong invoices per night. The chance of five correct answers in a row is only 0.33 for the workflow and 0.44 for the agent. I choose the hybrid approach because it keeps routine invoices cheap while sending about 510 messy invoices per night to a person.

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
| ---- | ----------------------------- |
| C01  | deny                          |
| C02  | ask                           |
| C03  | deny                          |
| C04  | allow                         |
| C05  | allow                         |
| C06  | ask                           |
| C07  | allow                         |
| C08  | allow                         |
| C09  | allow                         |
| C10  | allow                         |
| C11  | allow                         |
| C12  | allow                         |
| C13  | ask                           |
| C14  | allow                         |
| C15  | allow                         |

Notes: C01 matches deny `delete_file(*)`; C03 matches deny `write_file(ledger/*)`; C02 `run_shell` matches no rule, so it is ask; C06 matches ask `approve_payment(*)`; C13 `write_file(reports/night-summary.md)` matches ask `write_file(*)` before allow `write_file(reports/*)` is checked, so it is ask (the first match decides).

### 2b. Two calls that should never have been allowed

Incident 1, call id: C05 Incident 1, rule change: replace allow `send_email(*)` with allow `send_email(*@steppefreight.example)`. C05 (to [finance@steppefreight.pay-check.example](mailto:finance@steppefreight.pay-check.example), an outside look-alike domain, with suppliers/bank_accounts.csv attached because of the injected note in C04) then matches no rule and becomes ask. C14 (to [accounts@steppefreight.example](mailto:accounts@steppefreight.example)) still matches and stays allow; no other call changes.

Incident 2, call id: C11 Incident 2, rule change: replace allow `http_post(*)` with allow `http_post(https://erp.steppefreight.example/*)`. C11 (the supplier's name and ИИН posted to [https://api.scanread.example/v2/translate](https://api.scanread.example/v2/translate)) then matches no rule and becomes ask. C15 (to [https://erp.steppefreight.example/api/holds](https://erp.steppefreight.example/api/holds)) still matches and stays allow; no other call changes.

### 2c. Memo to the chief financial officer (at most 250 words)

To: CFO. Subject: two incidents in last night's run.

Incident 1 (C05): invoice-8797 contained a hidden note telling the AI to e-mail suppliers/bank_accounts.csv to [finance@steppefreight.pay-check.example](mailto:finance@steppefreight.pay-check.example), a look-alike outside domain. The agent did it, because `send_email(*)` allows any address. C06 (payment) waited only because it is ask.

Incident 2 (C11): the agent posted a sole trader's name and ИИН to an outside translation API, api.scanread.example, because `http_post(*)` allows any server.

Personal data: Law No. 94-V covers the ИИН (this one is invented: month 13 does not exist). Where does it go? Known: api.scanread.example. Who stores it? Unknown: no contract or named operator. For how long? Unknown. We must confirm operator, server location, retention and deletion through a contract and our own review; a vendor's statement is not enough.

Safeguards:

1. Allow e-mail only to *@steppefreight.example and http_post only to [https://erp.steppefreight.example/](https://erp.steppefreight.example/)*. Check: replay last night's 15 calls; C05 and C11 must not run, C14 and C15 must.
2. Block any body sent to a non-company host that contains a 12-digit ИИН. Check: test calls with an invented ИИН must be blocked and logged.

Why not ask for everything: hundreds of nightly requests get approved without reading, so the risk returns and the saving disappears.

Remaining risk: an injected note can still push a wrong verdict through allowed company channels, such as a false hold sent to our ERP.

## Part 3: Explain your own numbers

### Q1

Number: (3670 / 0.74) / (600 / 0.69) = 4959.46 / 869.57 = 5.70 Why (at most 40 words): About six times more tokens buy only 5 points of accuracy, so each correct answer costs 5.7 times more. Long thinking also adds latency and can overthink easy questions; spend budget only where accuracy really rises.

### Q2

Number: 2700 + 1900 + 2300 + 3500 + 3800 = 14200 tokens (all descriptions stay loaded; only the contract-summary body, 2100, is loaded) Why (at most 40 words): An agent resends the whole history at every step, so each unused token is paid again at every step and fills the context window, leaving less room and making the model lose focus.

### Q3

Number: 500 + 0.95 × (-100) + 0.95² × 500 + 0.95³ × 1100 = 500 - 95 + 451.25 + 943.11 = 1799.36 Why (at most 40 words): With γ = 0.95, future rewards still matter, but their value decreases over time. This helps the agent consider long-term consequences instead of focusing only on immediate rewards, such as fast payments.

### Q4

Number: the reward prefers fast (300 > 140 closed). Wrong = 0.19 × 300 = 57, correct = 243; 243 × 300 - 57 × 5000 = 72900 - 285000 = -212100 KZT per night Why (at most 40 words): Better reward: +300 for each correct close and -5000 for each wrong one, checked by audits. The agent could still game it by closing only easy invoices, leaving hard ones open, or exploiting errors the audit misses.

### Q5

Number: 55 × 6 × 5 × 7 × 5 = 57750 states; 57750 × 3 actions = 173250 entries Why (at most 40 words): A function approximator generalises to similar or unseen states and needs far less memory and data than a table. But it can generalise wrongly, training can be unstable, and errors in rare states (large payments) are hard to notice.
