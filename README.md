# Wasil (واصل)

A bilingual (Arabic/English) AI assistant prototype for passenger service at
Darb, a fictional transit authority. Built during SDAIA Academy's
"Building AI Agent Systems" program. All trip, policy, and complaint data is
synthetic, and the project runs on a scripted simulator (no model-provider API key).

## Problem & Scope

A single rider message often mixes three separate tasks: checking what happened
to a trip, understanding the refund policy, and filing a complaint. For example:
*"My trip was late yesterday. Am I due a refund? I also want to file a complaint."*
Wasil handles each task with the right tool or source and reports the result of
each one separately, so the rider knows what was done, what failed, and what is
still needed.

**What Wasil does**
- Extracts structured fields (route, date, complaint type, refund request) from the message
- Checks trip status with `get_trip_status`
- Files a complaint with `create_ticket` and shows the ticket reference only on success
- Answers policy questions from Darb's documents, with source IDs, and abstains when evidence is weak

**Out of scope:** real refunds, real ticketing systems, and public deployment.


## Project Progress

| Day | Version | Task | Status | Key decision / result |
|-----|---------|------|--------|-----------------------|
| 1 | v0.1 | Identity, versioned instructions, usage log, retries | Done | v1 passes both tests, v2 rejected, v3 saved |
| 2 | v0.2 | Schema extraction, bounded repair, two tools, workflow vs agent loop | Done | STEP_LIMIT = `<my value>`, because `<my measurement>` |
| 3 | v0.3 | Policy retrieval (RAG), citations, abstention | Done | Abstention threshold = `<my value>`, because `<my measurement>` |
| 4 | v1.0 | Evaluation, guardrails, /health and /ask service | Planned | |

## How to Run

1. Open the notebooks in Google Colab (CPU runtime is enough).
2. Set the simulator before importing the client:
   ```python
   import os
   os.environ["LLM_PROVIDER"] = "scripted"
   os.environ["LLM_MODEL"] = "scripted-stand-in"
   ```
3. Run each day's notebook from the top. No API key or subscription is needed.



## Course Labs

Based on SDAIA Academy's AE-203 labs:
- Course repository: https://github.com/SDAIAAcademy/ae-203
- SDAIA Academy on GitHub: https://github.com/SDAIAAcademy
