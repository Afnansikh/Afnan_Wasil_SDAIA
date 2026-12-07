# Wasil (واصل)

A bilingual (Arabic/English) AI assistant prototype for passenger service at
Darb, a fictional transit authority. Built during SDAIA Academy's
"Building AI Agent Systems" program. All data is synthetic.

## Problem & Scope
(2-3 sentences: a single rider message mixes trip status, refund policy,
and complaint filing. Wasil handles each and reports each result separately.)
Out of scope: real refunds, real ticketing systems, public deployment.


## Project Progress
| Day | Version | Task | Status | Key decision / result |
|-----|---------|------|--------|-----------------------|
| 1 | v0.1 | Identity, versioned instructions, usage log, retries | Done | v1 passes both tests, v2 rejected, v3 saved |
| 2 | v0.2 | Schema extraction, bounded repair, two tools, workflow vs agent loop | Done | STEP_LIMIT = (your value), because (your measurement) |
| 3 | v0.3 | Policy retrieval (RAG), citations, abstention | Planned | |
| 4 | v1.0 | Evaluation, guardrails, /health and /ask service | Planned | |

## How to Run
(Colab, scripted simulator, no API key. Dependencies. Checkpoints in /checkpoints.)


## Course Labs
Based on SDAIA Academy AE-203 labs:
https://github.com/SDAIAAcademy/ae-203
