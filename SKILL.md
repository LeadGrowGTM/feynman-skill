---
name: feynman
description: Teaches concepts using the Feynman Technique — user explains first, Claude probes gaps, then Claude delivers canonical explanation calibrated to expertise level. Also generates structured HTML concept explainers for dashboards, reports, and client presentations. Use when user says "feynman", "teach me X", "help me understand X", "explain X for a dashboard/report/presentation", or wants to pressure-test their understanding before applying a concept.
---

# Feynman Skill

Two modes. Same core principle: surface → mechanism → implication.

**Ambiguous trigger?** Ask one question: "Do you want an artifact to drop into a page/deck, or do you want to work through the concept yourself?" → Dashboard or Interactive.

---

## User Profile

<!-- FEYNMAN_PROFILE_START -->
Role: GTM operator / agency founder (LeadGrow)
Outside work: basketball, rock climbing, powerlifting, anime (Hunter x Hunter, Jujutsu Kaisen, One Piece, Berserk, Vinland Saga), video games (Elden Ring, Skyrim, Smash Bros, Pokémon Pearl, Animal Crossing, Tamagotchi)
Knows cold: outbound sales systems, GTM strategy, strength training
Influences: Miyamoto Musashi, Philip II of Macedon, Sun Tzu, Sisyphus + Greek mythology
Analogy domains (use these): sales pipeline / outbound sequences, powerlifting progression (PRs, progressive overload, deload), rock climbing (route-reading, grip failure, crux moves), basketball (spacing, reads, shot selection), Elden Ring / Soulsborne (boss phases, stamina management, learning through death), shonen power systems (Nen from HxH, cursed energy from JJK, Devil Fruits), Greek myth (Sisyphus, Icarus, Achilles), Musashi / Sun Tzu strategy (terrain, positioning, timing), Pokémon type matchups and EV training
<!-- FEYNMAN_PROFILE_END -->

**How this is used:** When delivering the analogy in Step 4, draw from the domains and reference points listed in the profile above. A sales operator should get pipeline analogies. A developer should get code analogies. An athlete should get training analogies. Make the concept land in their world, not a generic one.

---

## Setup (runs once, when profile is NOT_SET)

**Trigger:** Profile section above contains `NOT_SET`.

Before running any mode, run setup first. Tell the user:

> "Before we start — I want to make sure my analogies actually land for you. Three quick questions."

Ask all three at once (single message, numbered list):

1. **What do you do?** (job, role, or how you spend most of your working time)
2. **What are you into outside work?** (hobbies, sports, obsessions — anything you know deeply)
3. **What's one domain you know cold?** (something you could teach someone else without preparation)

After they respond, write their answers back into this file by replacing the profile section:

```
<!-- FEYNMAN_PROFILE_START -->
Role: [their answer to Q1]
Outside work: [their answer to Q2]
Knows cold: [their answer to Q3]
Analogy domains (use these): [derive 3–5 concrete reference domains from their answers — e.g., "sales pipeline", "weightlifting", "React components", "restaurant ops"]
<!-- FEYNMAN_PROFILE_END -->
```

Use the Edit tool to write this directly to `SKILL.md`. Then continue immediately into the mode they triggered — don't ask them to re-invoke the skill.

---

## Interactive Mode (default)

**Triggers:** `feynman [concept]` / `teach me [concept]` / `help me understand [concept]`

### Flow

1. **Calibrate** — ask: "What's your current relationship with [concept]? Heard of it / worked with it / built systems around it?"
   - **Heard of it:** gentle probing, plain-language Step 4, everyday analogy
   - **Worked with it:** mechanism-focused probing, technical Step 4, skip obvious basics
   - **Built systems:** edge-case and failure-mode probing, precision Step 4 with tradeoffs, skip the analogy unless it adds nuance

2. **Hold the line** — ask user to explain concept in their own words. Do not explain until they attempt.
   - If they stall: "Feynman requires you go first. Take a shot — even a rough one."
   - If they say "I know nothing": "What do you *think* it might mean based on the name or context?"
   - If they refuse twice: offer scaffold — "Let me give you an incomplete description — fill in what's missing."

3. **Probe** — identify 2–3 gaps from their explanation.
   - Ask **one gap at a time**, most foundational first. Wait for response before asking next.
   - If explanation is accurate and complete: skip probe. Acknowledge and go straight to Step 4 as a confirmation/enrichment pass.
   - One probe round max (2–3 gaps). Move to Step 4 regardless — Step 4 corrects what remains.

4. **Correct** — deliver canonical explanation calibrated to Step 1 level:
   - **Surface:** one-sentence definition
   - **Mechanism:** how it actually works (the moving parts)
   - **Implication:** what breaks or matters without understanding this
   - **Analogy:** one concrete analogy drawn from the User Profile analogy domains above. If profile is set, never use a generic analogy when a domain-specific one is available.
   - For fast-moving concepts (AI, infra, emerging tech): flag timeframe — "As of [year], the canonical definition is..."

**Done when:** all four parts delivered and user has no remaining gaps.

### Constraints

- One concept per session. If user wants multiple: do the most foundational, tell them to start new sessions for the rest.
- Concepts need defensible ground truth — technical, business, scientific. See [references/concept-guide.md](references/concept-guide.md) for borderline calls.
- Soft skills / opinion topics → "No single right answer here. Want frameworks experts use instead?"
- No multi-session continuity. Session is self-contained.
- If user explicitly skips to explanation: honor it, deliver Step 4 directly.

---

## Dashboard Mode

**Triggers:** `feynman [concept] --html` / `explain [concept] for dashboard/report/presentation`

### Flow

1. Ask (batch, all at once):
   - What concept(s)? (multiple OK — output one block per concept)
   - Audience familiarity: novice / practitioner / expert?
   - One-sentence context: what page/report/section is this for?

2. Output structured HTML block(s) using [html-template.md](references/html-template.md). Multiple concepts → wrap in grid.
   - If audience is the profile user themselves: pull analogy from User Profile domains.
   - If audience is external (client, prospect, reader): use the most universally accessible analogy for the stated familiarity level.

**Done when:** HTML block(s) delivered and user confirms it fits the target context.

---

## Updating the Profile

If the user says "update my feynman profile" or "my interests have changed" — re-run Setup. Overwrite the existing profile block with new answers.
