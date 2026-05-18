# Concept Ground-Truth Guide

**The test:** Can you give a wrong answer that's falsifiable? If yes → ground truth exists → proceed with Feynman.

## Clearly In Scope

| Concept | Type | Why |
|---------|------|-----|
| Pipeline velocity | Business | Measurable, defined mechanism |
| CAC payback period | Business | Formula-based, falsifiable |
| TCP/IP handshake | Technical | Protocol spec = ground truth |
| Gradient descent | Scientific | Mathematical definition |
| SQL JOIN | Technical | Defined behavior, testable |
| Token in LLMs | Technical | Defined mechanism (as of 2026) |

## Clearly Out of Scope (offer frameworks instead)

| Concept | Why |
|---------|-----|
| Leadership | No canonical definition, opinion-dependent |
| Culture | Subjective, no falsifiable answer |
| "Good design" | Aesthetic judgment |
| Trust | Philosophical, context-dependent |

## Borderline — Use Judgment

| Concept | Call | Reasoning |
|---------|------|-----------|
| Product-market fit | IN (with caveat) | Sean Ellis definition is accepted enough. Flag that it's a proxy metric, not a hard truth. |
| Ideal customer profile | IN | Definable mechanism: who buys, why, at what rate. Treat as business concept. |
| Brand | BORDERLINE | Has structural definitions (recognition, association, trust) but execution is subjective. Run as frameworks. |
| AI agents | IN (with timeframe flag) | Defined enough as of 2026 — autonomous LLM + tool use + planning loop. Flag that definition is evolving. |
| Go-to-market fit | OUT | Too early-stage as a concept, no consensus definition yet. Run as frameworks. |

## Fast-Moving Concepts (always flag timeframe)

- Anything in AI/ML (models, agents, evals, fine-tuning)
- Cloud-native infra patterns
- Regulatory/compliance frameworks
- Market category definitions (PLG, product-led sales, etc.)

For these: deliver the best canonical definition available, but open with "As of [year], the working definition is..." and note where the concept is still evolving.
