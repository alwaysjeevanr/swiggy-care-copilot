# Swiggy Care Copilot

## Overview
When an order arrives late or an item is missing, a support agent needs to know which team should handle the complaint and what the customer can expect. Care managers also need a way to spot orders that may lead to refund requests before a complaint arrives.

Swiggy Care Copilot is being designed around three decisions.

| Who | Decision | Planned support |
|---|---|---|
| Care manager | Which orders need attention first? | Rank orders by estimated refund risk for review. |
| Support team | Who should handle this ticket? | Classify the complaint and suggest a queue. |
| Care agent | What can I tell the customer? | Cite the relevant policy and flag cases where the available evidence is insufficient. |

For example, if a customer reports a missing item, the planned workflow will route the ticket, show the applicable policy and identify what the agent still needs to verify. A risk score alone should never determine whether someone receives a refund.

**Status** — Planning and repository setup are complete. Implementation and evaluation are pending.

**Data scope** — Development uses synthetic Swiggy-style orders, tickets and example policies. These examples do not represent official Swiggy policy or live customer records. Performance on real orders has yet to be established.

## Setup
There is no runnable application yet. Setup instructions will accompany the first working data pipeline.

## How to reproduce
Verified commands will be recorded as tasks are completed.

## Repository layout
Reusable Python belongs in src/, inputs and derived tables in data/, trained artifacts in models/, instructions in prompts/, checks in tests/ and written evidence in docs/.

## Versions used
No runtime has been selected.

## Results summary
No experiments have run.

## Model card
Pending training and evaluation.

## Monitoring and retraining
Pending measured baselines and triggers.

## Versioning
Pending artifact inventory.

## Responsible AI checklist
Pending evidence review in Part F.
