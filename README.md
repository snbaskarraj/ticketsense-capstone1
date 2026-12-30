# TicketSense: an LLM order desk for Kartly

**Mini Capstone 1 · AI Forward Deployed Engineering (IIT Delhi × Varsity by InterviewBit), Cohort Oct '26**
**Author:** Baskarraj S N
**Notebook:** [`ReferenceNotebookForProject.ipynb`](ReferenceNotebookForProject.ipynb) (code, real outputs and written answers)

> **Please read first:** Groq's free plan now allows only 100 requests per model per day, so the final TEST comparison
> covers **3 of 60 tickets**. I raised this in **Discord ticket-0045** and went with **Option 1**, as the TA recommended.
> See [The issue I faced](#the-issue-i-faced-groqs-daily-request-limit-ticket-0045).

## Contents

1. [What it does](#what-it-does)
2. [Results](#results)
3. [How it works](#how-it-works)
4. [How to run the notebook](#how-to-run-the-notebook)
5. [The issue I faced (ticket-0045)](#the-issue-i-faced-groqs-daily-request-limit-ticket-0045)
6. [Where each task is](#where-each-task-is)
7. [Safety choices](#safety-choices)
8. [Troubleshooting](#troubleshooting)
9. [Known limitations and next steps](#known-limitations-and-next-steps)

## What it does

Kartly, a fictional online shop in India, gets about 5,000 order-desk messages a day. For each message, TicketSense:

1. **Labels** the intent: one of 12 order-desk intents, or `OTHER` for a person.
2. **Resolves** routine tickets (track, cancel, refund, refund status) with a tool-using agent that follows written policy.
3. **Verifies** every reply against Kartly's records before it is sent.
4. **Hands over to a person** whenever something is uncertain or fails.
5. **Runs as an API** with `POST /tickets` and `GET /healthz`.

The rule behind every design choice: never share unverified information, and never break company policy.

## Results

These numbers come from the outputs saved in the notebook (run on 30 December 2026).

| Success criterion | Target | Result | Comment |
|---|---|---|---|
| Intent accuracy on TEST | ≥ 0.85 | 1.000 | **Only 3 of 60 tickets, so not proven** |
| Agent action accuracy | ≥ 0.80 | 0.969 | 31 of 32 tickets |
| Unverified facts sent | 0 | 0 | Met |
| Policy violations | 0 | 0 | Met |
| Cost per 1,000 tickets | Both models | $0.102 SMALL, $0.202 LARGE | Labelling only |
| API tests | 5/5 | 5/5 | Met |

**Prompt comparison on DEV (30 tickets, SMALL model)**

| Prompt | Accuracy | Tokens per ticket | Cost per 1,000 |
|---|---|---|---|
| **`v1-zero` (winner)** | 0.967 | 558 | $0.103 |
| `v2-fewshot` | 0.967 | 776 | $0.140 |
| `v3-cot` | 0.967 | 593 | $0.111 |

All three tied on accuracy, so the coded rule picked the one that uses the fewest tokens.

**TEST coverage before the daily limit**

| Model | Answered | Sent to a person | Accuracy over all 60 (unanswered counted as unsolved) |
|---|---|---|---|
| SMALL, `openai/gpt-oss-20b` | 3 | 57 | 0.050 |
| LARGE, `openai/gpt-oss-120b` | 31 (30 correct) | 29 | 0.500 |

## How it works

```text
customer message
      |
      v
 classify  (SMALL model, strict Pydantic contract)
      |
      +-- OTHER, low confidence, invalid answer or API failure --> a person
      +-- an intent the agent does not handle -------------------> a person
      |
      v
 agent  (LARGE model, JSON ReAct loop, at most 6 steps, 6 tools)
      |
      v
 verify + gate  (ids, dates, amounts, policy)
      |
      +-- any problem --> safe holding reply, then a person
      |
      v
 reply to the customer
```

| Part | Choice |
|---|---|
| Models | `openai/gpt-oss-20b` (SMALL) for labels, `openai/gpt-oss-120b` (LARGE) for the agent, both on Groq |
| Data | Bitext customer-support dataset: 26,872 messages, 27 intents |
| Splits | DEV 30, TEST 60, POOL 30; stratified, seed 42, no overlap |
| Orders | 148 synthetic orders, with "today" fixed at 2026-12-08 |
| Main libraries | `openai`, `datasets`, `pydantic`, `fastapi`, `httpx` |

## How to run the notebook

### What you need

- A free Groq API key from [console.groq.com/keys](https://console.groq.com/keys). It is the only key required.
- A Google account for Colab, or Python 3.11 or newer on your computer. No GPU is needed.

**Keep the key private.** Never put it in a code cell, a screenshot or this repository.

### Option A: Google Colab (recommended)

1. Download `ReferenceNotebookForProject.ipynb` from this repository.
2. Go to [colab.research.google.com](https://colab.research.google.com) and choose **File › Upload notebook**.
3. Click the **key icon** in the left sidebar, then **Add new secret**:
   - Name: `GROQ_API_KEY` (exactly, in capitals)
   - Value: your Groq key
   - **Notebook access:** on
4. Keep the runtime on **CPU**.
5. Choose **Runtime › Run all**, and allow Google Drive access when asked. Finished answers are saved in
   `MyDrive/ticketsense_cache`, so a disconnect does not lose them.
6. Check that Part 0 prints `Groq key found (not printed)` and shows both models as `available`.

### Option B: VS Code or Jupyter on your computer

1. Put the notebook in a new folder and open a terminal there.
2. Create an environment and install the packages:

   ```bash
   python -m venv .venv
   source .venv/bin/activate        # Windows: .venv\Scripts\activate
   pip install openai datasets "fastapi[standard]" httpx pydantic python-dotenv ipykernel
   ```

3. Create a file named `.env` containing `GROQ_API_KEY=<your key>`.
4. Create a `.gitignore` containing `.env` and `.venv/`, so the key is never uploaded.
5. Open the notebook, select the `.venv` kernel, then add and run this as the very first cell:

   ```python
   from dotenv import load_dotenv
   load_dotenv()
   ```

6. Run all cells from top to bottom.

### Running it within the daily limit

A full run from an empty cache needs more than 100 requests per model, so on the free plan expect **at least two days**.

| Where the limit is reached | What happens | What to do |
|---|---|---|
| Task 5 or Task 8 | The notebook stops with a message such as `tickets got no answer` | Choose **Run all** again later |
| Task 10 (TEST) | The notebook continues; unanswered tickets go to `needs_human` and are counted | Run all again later to score more |

- Saved answers are reused, so each run continues where the last one stopped.
- In my runs, Groq gave back about one request every 14 minutes per model.
- Do not edit the prompts between runs: a changed prompt cannot use the saved answers.
- The saved answers are in my own Drive, not in this repository, so your first run starts from zero.

## The issue I faced: Groq's daily request limit (ticket-0045)

**What happened.** The playbook expects about 30 requests a minute and 200,000 tokens a day per model, enough for one full
run a day. On 30 December 2026 my run stopped in Task 5 with this error:

```text
RateLimitError 429 ... on requests per day (RPD): Limit 100, Used 100, Requested 1.
Please try again in 14m24s.
```

The limit I reached was the number of **requests**, not tokens. A full run needs about 170 requests on the SMALL model.

**What I tried.** I looked at Groq's paid Developer plan, but its billing page said upgrades were temporarily unavailable
due to high demand.

**What I raised.** I opened **Discord ticket-0045** with the course team and set out three options:

| Option | Description |
|---|---|
| **1 (chosen)** | Submit on time with only part of TEST scored, and explain why in the notebook |
| 2 | Submit on time, then replace it with the full 60-ticket run the next day |
| 3 | Use another provider that hosts the same two models |

**Decision.** The TA recommended **Option 1**: keep the Drive cache on, let tickets that hit the limit go to `needs_human`,
and explain it in the note. I followed that.

**What I changed in the notebook**

- **Cell 0.4:** `SAVE_CACHE_TO_DRIVE = True`, so finished answers are kept.
- **Cell 0.4b (added):** at most 8 requests a minute, no pointless retries after the daily limit, and a clear stop in Tasks 5
  and 8 instead of a misleading score.
- **Task 10:** tickets without an answer go to `needs_human`. The two models are compared only on tickets both answered, and
  a separate table shows accuracy over all 60.
- **Ticket order in Task 10:** the TA suggested running TEST in order. TEST is grouped by label, so I send a balanced set of
  30 first and then the rest. The order never depends on any result.

**Effect on the results.** Fewer tickets were scored than I had hoped. SMALL answered 3 TEST tickets and LARGE answered 31, so
only 3 could be compared, all from the ORDER category. The TEST score is therefore not reliable evidence. The other results
(DEV, agent and API tests) are complete.

## Where each task is

| Phase | Tasks | What to look for |
|---|---|---|
| 1. Baseline | 1 | Zero-shot classifier: 0.95 on 20 tickets, with cost |
| 2. Data | 2 | Label mapping and stratified DEV, TEST and POOL sets |
| 3. Prompts as code | 3, 4, 5, W1 | Pydantic contract, three prompts, winner chosen in code |
| 4. Agent | 6, 7 | Six tools and the ReAct loop |
| 5. Verify and scale | 8, 9, 10, W2 | Reply checks, async batch with retries, SMALL vs LARGE |
| 6. API | 11, 12 | FastAPI service and five tests |

The API runs inside the notebook through FastAPI's `TestClient`, so no server or port is needed. It is not deployed.

## Safety choices

- **Model output is untrusted.** An invented label, an extra field or plain text becomes `OTHER` and goes to a person.
- **Policy lives in code.** `cancel_order` itself refuses shipped, delivered or already cancelled orders.
- **Cancelling is restricted.** The agent can cancel only an order id that appears in the customer's message.
- **Facts must come from tools.** Order ids, tracking ids, dates and amounts in a reply are checked against tool results.
- **Look-alike characters are normalised,** so an unusual hyphen in an order id cannot slip past the check.
- **Failures are safe.** If the model is down, the API returns 200 with `needs_human: true`, not a 500.
- **Logs contain no ticket text,** only ids, labels and numbers.

## Troubleshooting

| You see | What to do |
|---|---|
| `No Groq API key found` | Name the secret exactly `GROQ_API_KEY` and switch on Notebook access |
| `Groq rejected the key (401)` | Create a new key and paste it without spaces or quotes |
| `tickets got no answer` or `DailyLimitReached` | The daily limit is used up. Run all again later |
| `RateLimitError ... retrying` | Normal: a short per-minute limit. The notebook waits and retries |
| `NameError` | A cell was skipped or the session restarted. Run all from the top |
| A warning about `HF_TOKEN` | Safe to ignore. The dataset is public |

## Known limitations and next steps

1. **Finish TEST.** Score all 60 tickets on both models when the quota allows.
2. **Investigate ticket A31,** the agent's one miss: it escalated a refund-status ticket that it should have answered.
3. **Extend the checks.** `verify()` does not yet check status words such as "shipped".
4. **Separate the prompts better.** One DEV ticket is worth 3.3 points, so 30 tickets cannot rank three close prompts.

## Acknowledgements

The case study, starter notebook and helper functions come from the IIT Delhi × Varsity course team. The customer messages
come from Bitext's public customer-support dataset. I used an AI assistant while building and documenting this project.
Thanks to the TAs for their help on ticket-0045.
