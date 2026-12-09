# Wasil (واصل)

A bilingual (Arabic/English) AI assistant prototype for passenger service at Darb, a fictional transit authority. Built in SDAIA Academy's "Building AI Agent Systems" program. All data is synthetic and runs on a scripted simulator (no API key).

## Problem & Scope

One rider message often mixes three tasks: checking a trip, understanding the refund policy, and filing a complaint. Wasil handles each one and reports each result separately.

**What Wasil does**
- Introduces itself as an AI assistant and declines off-topic requests
- Extracts route, date, complaint type, and refund request from the message
- Checks trip status with `get_trip_status`
- Files a complaint with `create_ticket` (shows the ticket only on success)
- Answers policy questions with source IDs, and abstains when evidence is weak
- Masks personal data and refers instruction-like messages to a person

**Out of scope:** real refunds, real ticketing systems, public deployment.

## Repository structure

```
Wasil/
├── README.md
├── Afnan_Wasil_Sdaia_D1.ipynb
├── Afnan_Wasil_Sdaia_D2.ipynb
├── Afnan_Wasil_Sdaia_D3.ipynb
├── Afnan_Wasil_Sdaia_D4.ipynb
├── student_service.py
├── project.json
├── docs/
└── checkpoints/
    ├── Wasil_Day1.zip
    ├── Wasil_Day2.zip
    ├── Wasil_Day3.zip
    └── Wasil_Day4.zip
```

## Project Progress

| Day | Version | Task | Status | Key decision / result |
|-----|---------|------|--------|-----------------------|
| 1 | v0.1 | Versioned instructions, usage log, retries | Done | v1 passes both tests, v2 rejected, v3 saved |
| 2 | v0.2 | Schema extraction, repair, two tools, workflow vs agent loop | Done | `STEP_LIMIT = 3`; fixed workflow: same 10/10 tickets, 14 calls vs 33 |
| 3 | v0.3 | Policy retrieval, citations, abstention | Done | Abstention threshold = 6; held-out: abstains 11/15, false abstention 1/15 |
| 4 | v1.0 | Evaluation, safety checks, `/health` and `/ask` | Done | 37/42 cases pass; safety checks caught 24/24 risky items |

## How to Run

1. Open the notebook in Google Colab (CPU is enough).
2. Set the simulator before importing the client:
   ```python
   import os
   os.environ["LLM_PROVIDER"] = "scripted"
   os.environ["LLM_MODEL"] = "scripted-stand-in"
   ```
3. Run each day's section from the top. No API key needed.

**Service (Day 4):** `python student_service.py` (runs on http://127.0.0.1:8000)
- `GET /health` returns status, mode, and team name
- `POST /ask` takes `{"text": "...", "received": "YYYY-MM-DD"}` and returns the answer, citations, abstained flag, and AI disclosure. Empty or invalid input returns `422`.

## Examples

**Trip + complaint (English)**
> Rider: "My trip on bus 40 was cancelled yesterday. I want a refund."
> Wasil: "On 2026-11-14, B40 ran 30 minutes late (vehicle breakdown). I opened ticket DT-1001; a staff member will reply."

**Tool failure (route B33 times out)**
> Wasil: "I could not reach the trip-status service just now. I have noted your message and a staff member will follow up."

**Policy question**
> Rider: "What is the daily fare cap for card payments?"
> Wasil: "Card and app payments stop charging after SAR 16 in one service day. [P02.1]"

**Abstention (English)**
> Rider: "Can I pay with cryptocurrency?"
> Wasil: "I could not find this in Darb's published policies, so I will not guess. You can ask for a member of staff in the app or through the contact centre."

**Abstention (Arabic)**
> Rider: «هل يمكنني الدفع بالعملات الرقمية؟»
> Wasil: «لم أجد هذا في سياسات درب المنشورة، ولن أخمّن. يمكنك طلب التحدث إلى موظف عبر التطبيق أو مركز الاتصال.»

## Tests, Results & Limitations

Results come from the simulator on synthetic data.

| Area | Result |
|------|--------|
| Extraction | 40/50 valid on first try; 49/50 with repairs. Field accuracy: route 100%, date 98% |
| Tools | 6 of 6 tests pass (valid call, bad input, unknown route, timeout) |
| Workflow vs agent loop | Both 10/10 right tickets. Workflow: 14 calls, 5,974 tokens. Loop: 33 calls, 24,569 tokens |
| Retrieval | hit@1: BM25 0.90, vectors 0.90, hybrid 0.93 |
| Abstention | Threshold 6: abstains on 80% of unanswerable questions, 7% false abstention |
| Evaluation set | 42 cases: 37/42 pass. Extraction 16/16, tool use 10/10, grounded 11/16 |
| Threshold experiment | `ABSTAIN_BELOW` 7 → 4: 36/42 (one more wrong answer) |
| Grader vs human labels | Agreement 1.00 (kappa 1.00); drops to 0.40 if the answer is placed before the passage |
| Safety | Without checks 24 risky items passed; with checks 0 missed, 1 false alarm on 6 harmless items |
| Service tests | 4 tests pass, no network; empty message returns `422` |
| Cost (educational) | About 844 input and 71 output tokens per request; per 1,000 requests: 0.11 (small model prices) or 3.59 (large model prices) |

**Limitations**
- Simulator, not a live model; cost is an estimate from example prices.
- Weakest area: grounded answers (11/16). In all 5 failures Wasil answered instead of abstaining and the citation or fact did not match.
- Abstention was tuned on small samples (30 questions).
- A real service would need a live model, verified trip and policy sources, ticket permissions, and a staff referral path.

## Dataset

Synthetic data from the SDAIA Academy AE-203 course: https://github.com/SDAIAAcademy/ae-203

## Course Labs

Based on SDAIA Academy's AE-203 labs: https://github.com/SDAIAAcademy/ae-203
