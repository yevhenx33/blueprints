# ADR 0001: Blueprint Repository Structure

## Status

Accepted

## Context

The repository is intended to preserve best-practice approaches from many industries so they can be reused as high-quality context in future AI-assisted work. The risk is that examples become a loose note pile: interesting to read, but hard to retrieve, compare, or paste into prompts.

To be useful, blueprints need a consistent structure that supports both human browsing and direct LLM context injection.

## Decision

Use a lightweight Markdown repository organized around three content types:

1. `blueprints/` for deep, reusable reference patterns.
2. `patterns/` for smaller mechanisms that can appear inside multiple blueprints.
3. `templates/` for authoring formats that keep future contributions consistent.

Every full blueprint should include:

- problem shape
- source domain
- core principles
- operating model
- transfer map
- failure modes
- anti-patterns
- prompt triggers

## Consequences

This structure favors portability and prompt reuse over academic completeness. It intentionally asks authors to translate practices into abstract principles and to name where those principles should not be applied.

The trade-off is that blueprints require more writing discipline than free-form notes. That is acceptable because the repository's main purpose is to create high-signal context for future reasoning, not to maximize capture speed.
