# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with docs in this repository.

@.llm/product.md
@.llm/architecture.md
@.llm/phases.md

## What monarch is

Docs-only planning repo for a6n initiatives. First initiative: exercise chat agent for
Copper + Cloves (`../Copper-Cloves`). No runtime code lives here — the chatbot itself is
built inside the Copper-Cloves Next.js app. This repo holds architecture + phase-wise
task specs so planning survives independent of the implementation repo's history.

Topics: `product` (scope/non-goals) · `architecture` (system design) · `phases` (task breakdown)

## .llm Folder Convention

Files in `.llm/` are caveman-compressed (token-efficient prose), matching the convention
already in use in `../Copper-Cloves/CLAUDE.md`.

- If caveman plugin installed: run `/caveman:compress <filepath>` after edits to recompress.
- If not installed: install via `claude plugin install caveman`, then compress.
- Maintain compressed style manually if plugin unavailable — drop articles/filler, fragments OK.
