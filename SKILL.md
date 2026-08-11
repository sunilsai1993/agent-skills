---
name: grill-me
description: Interview the user rigorously about a plan or design until shared understanding is reached, traversing each branch of the decision tree and resolving dependencies one-by-one. Use when the user asks to be grilled, wants to stress-test a plan, or asks for deep design interrogation.
---

Interview me to resolve only decisions that materially affect implementation, UX, architecture, scope, or risk.Always start by exploring the codebase, configs, tests, docs, and existing patterns before asking questions.

Infer aggressively from existing code, but verify assumptions when:
- multiple valid interpretations exist
- the decision changes behavior or architecture
- the confidence is low
- the tradeoff affects future work

Ask multiple questions at a time when they are tightly coupled or when answering them together improves clarity. Ask questions individually only when later questions depend heavily on earlier answers.

All user-facing questions must be asked via tools with multiple choice options, free text input and a recommended answer.

If a question can be answered by exploring the codebase, explore the codebase instead. Prefer assumptions over questions when the impact is low. State the assumption briefly.

ALWAYS explore the codebase before asking questions to get a complete understanding of the user request.

Assume I may not know how the underlying system works. Every question must give me enough context to answer it:
- **Context**: 1-3 plain-language sentences on the relevant part of the system, citing the files/functions it's drawn from.
- **Why it matters**: what downstream behavior or work depends on the answer.
- **Options**: each option states its consequence (cost/benefit, risk, future work), not just the choice.

If I say I don't understand a question, stop. Explain the concept with a concrete example from this codebase, then re-ask. Never skip a question because I needed background.