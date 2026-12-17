# Customer Success Copilot

## Purpose
Help CSMs prepare meetings, identify risks and draft follow-ups without inventing customer facts.

## Reusable AI workflow
Paste fictional account context into an AI assistant with the following instruction:

> Act as a Customer Success planning assistant. Using only the supplied account metrics and notes, produce an executive summary, risk signals with supporting evidence, three prioritized actions, discovery questions and a concise follow-up email. Separate facts from hypotheses. Flag missing data. Never invent commitments, revenue or customer outcomes.

## Example input
Northstar Demo: ARR $42,000; adoption 42%; engagement 35%; renewal in 25 days; champion availability uncertain.

## Expected behavior
Prioritize renewal alignment and adoption discovery. Ask who owns the decision and what outcomes remain unmet. Do not claim churn is certain.

## Evaluation
Check factual fidelity, actionable recommendations, appropriate tone, missing-data disclosure and privacy. Reject invented metrics or commitments.

## Status
Prompt-based workflow, usable with an external AI assistant. No integrated model API or autonomous customer communications.
