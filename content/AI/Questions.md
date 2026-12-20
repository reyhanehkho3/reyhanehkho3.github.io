---
title: Questions
publish: true
date created: 2026-08-03
tags:
  - ai

  - agent

  - rag

---
## When do you NOT build an Agent? #card
When the workflow is fixed, deterministic, and expressible with rules; or when the risk of action is high and the benefit of autonomy is low. I start with the simplest pipeline and only make ambiguous decision points agentic.

## How does Memory differ from RAG? #card
Memory holds interaction information and the user/agent state; RAG retrieves relevant knowledge from an external corpus. Both provide context, but the source, lifecycle, and access policies are different.

## Why does an Agent loop stop? #card
A valid final answer, reaching the goal, max iterations/timeout/budget, no-progress repetition, unrecoverable error, or need for human approval.

## How do you reduce hallucinations to zero? #card
Zero is not realistic. I reduce and manage it with grounding, deterministic tools, evaluation, abstention, citation, validation, and human review for high-risk cases.

## Why might an Agent choose the wrong tool? #card
Vague descriptions, tool overlap, too many tools, weak context, poor schema, or mismatched model. Solution: small and dynamic tool sets, precise schemas, routing, and tool selection evaluation.

## When is retry dangerous? #card
When the action is not idempotent, e.g., a payment or email might be duplicated. Idempotency keys, deduplication, and checking previous results are necessary.
(An idempotent action or operation, gives the exact same result no matter how many times you do it.)

## Fine-tuning or RAG? #card
RAG is for variable, private, and attributable knowledge; fine-tuning is more for behavior, style, or task patterns. They are not full substitutes and can be combined.

## How do you choose the similarity threshold? #card
With a real validation set and a precision/recall trade-off; not a single fixed number. Scores from different models and indexes are not directly comparable.

## When does multi-agent make sense? #card
When specialties, permissions, or contexts are genuinely separate and decomposition is clear. Otherwise, coordination overhead outweighs the benefit.

## Where do you put Human-in-the-loop? #card
Before high-risk actions, when confidence is low, when evidence conflicts, when budget is exceeded, or upon user escalation. The approval must clearly show the action and its effect.

---
[[AI]]
[[Agent]]
