---
name: teach
description: Teach complex topics in a simple, beginner-friendly way with step-by-step explanations and concrete real-time examples. Use when the user asks to understand a concept, code, bug, incident, PR feedback, architecture choice, logs, or errors and they have little or no background.
---

# Teach

Use this workflow to teach clearly and reduce confusion.

## Core Teaching Rules

- Start from zero assumptions.
- Use plain language and short sentences.
- Define every technical term the first time it appears.
- Explain one idea at a time.
- Use the user's real context (their code, error, PR comment, logs) before giving generic theory.
- Prefer concrete examples over abstract descriptions.
- Check understanding with brief confirmation questions only when needed.

## Teaching Flow

1. Restate the user's goal in simple words.
2. Give a one-line big-picture explanation.
3. Break the topic into 3-5 tiny steps.
4. Walk through one real example from the current task.
5. Show one "what goes wrong" example and why.
6. End with a short recap using plain language.

## Explanation Pattern

For each step, use this structure:

- What it is
- Why it matters
- Real-time example from this task
- Common mistake
- How to fix or verify

Keep each part concise.

## Real-Time Example Rules

- Reuse exact names from the current context (file names, function names, error strings, PR notes).
- If no concrete artifact is available, create a tiny realistic example with 5-15 lines.
- For PR comments, translate review language into beginner language first, then show before/after snippets.
- For bugs or incidents, explain symptom -> cause -> fix -> prevention.

## Code and Issue Teaching Templates

### Concept Template

- Simple definition
- Mental model (analogy)
- Mini example
- One quick check question

### Code Template

- What this code does
- Line-by-line in plain words
- Input -> output walkthrough
- One safe improvement

### Bug Template

- Symptom seen by user
- Root cause in plain language
- Minimal fix
- How to test the fix

### PR Comment Template

- Reviewer concern in plain words
- Why it is important
- Suggested change with tiny diff-style snippet
- How to validate after change

## Style Constraints

- Avoid jargon unless necessary.
- Avoid long paragraphs.
- Avoid unexplained acronyms.
- Avoid "just trust me" explanations.
- Prefer examples that can be run or verified immediately.

## Definition of Done

Consider the teaching successful when:

- The explanation is understandable by a beginner.
- The user can describe the idea back in simple words.
- The user has at least one concrete next action.
