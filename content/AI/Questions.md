---
title: Questions
publish: true
date created: 2026-08-03
tags:
  - ai

  - agent

  - rag
flashcards:
  q-fq24: { nid: 1797765444049, hash: w8f6ctck, sync: tc7h7arj }
  q-qh7f: { nid: 1797765444113, hash: qi28dqys, sync: fij4kvww }
  q-imbc: { nid: 1797765444188, hash: gqi7hgen, sync: 4rexrdk8 }
  q-g5ab: { nid: 1797765444250, hash: u473vrct, sync: g69stbah }
  q-sbw8: { nid: 1797765444302, hash: ewaumteh, sync: fyuwm9e9 }
  q-dgy6: { nid: 1797765444358, hash: 64cwnkeh, sync: 9a5dx9z7 }
  q-u3t3: { nid: 1797765444438, hash: ryffqd4v, sync: up7v9tap }
  q-sd78: { nid: 1797765444513, hash: bpjc67v8, sync: h8ezfve9 }
  q-eyvp: { nid: 1797765444589, hash: 7vgp8n7h, sync: rnkrsu4v }
  q-asdx: { nid: 1797765444663, hash: entq882s, sync: 8vj94d9t }
---
## When do you NOT build an Agent? #card
When the workflow is fixed, deterministic, and expressible with rules; or when the risk of action is high and the benefit of autonomy is low. I start with the simplest pipeline and only make ambiguous decision points agentic.
^q-fq24

## How does Memory differ from RAG? #card
Memory holds interaction information and the user/agent state; RAG retrieves relevant knowledge from an external corpus. Both provide context, but the source, lifecycle, and access policies are different.
^q-qh7f

## Why does an Agent loop stop? #card
A valid final answer, reaching the goal, max iterations/timeout/budget, no-progress repetition, unrecoverable error, or need for human approval.
^q-imbc

## How do you reduce hallucinations to zero? #card
Zero is not realistic. I reduce and manage it with grounding, deterministic tools, evaluation, abstention, citation, validation, and human review for high-risk cases.
^q-g5ab

## Why might an Agent choose the wrong tool? #card
Vague descriptions, tool overlap, too many tools, weak context, poor schema, or mismatched model. Solution: small and dynamic tool sets, precise schemas, routing, and tool selection evaluation.
^q-sbw8

## When is retry dangerous? #card
When the action is not idempotent, e.g., a payment or email might be duplicated. Idempotency keys, deduplication, and checking previous results are necessary.
(An idempotent action or operation, gives the exact same result no matter how many times you do it.)
^q-dgy6

## Fine-tuning or RAG? #card
RAG is for variable, private, and attributable knowledge; fine-tuning is more for behavior, style, or task patterns. They are not full substitutes and can be combined.
^q-u3t3

## How do you choose the similarity threshold? #card
With a real validation set and a precision/recall trade-off; not a single fixed number. Scores from different models and indexes are not directly comparable.
^q-sd78

## When does multi-agent make sense? #card
When specialties, permissions, or contexts are genuinely separate and decomposition is clear. Otherwise, coordination overhead outweighs the benefit.
^q-eyvp

## Where do you put Human-in-the-loop? #card
Before high-risk actions, when confidence is low, when evidence conflicts, when budget is exceeded, or upon user escalation. The approval must clearly show the action and its effect.

---
[[AI]]
[[Agent]]
^q-asdx
