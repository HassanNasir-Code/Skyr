# Skyr

**Seamless handoffs between AI coding agents.**

## What it's about

Skyr is an open-source Agent Skill designed to help developers transfer project context between AI coding agents.

As AI-assisted development evolves, using multiple AI models within a single workflow is becoming increasingly common. However, switching between agents can result in lost context, duplicated work and unnecessary token consumption.

Skyr aims to solve this problem by generating a structured handoff document that allows another AI agent to understand the project's current state and continue development without starting from scratch.

## How it works

When activated, Skyr instructs the AI agent to generate a handoff document containing:

- The project's overall goal.
- Current development progress.
- Completed, ongoing and pending tasks.
- Important technical decisions and their reasoning.
- Known issues and blockers.
- Relevant development context.
- Recommended next steps.

This document can then be passed to another AI coding agent, allowing development to continue with minimal context loss.

## Why use it?

- Simplify switching between AI coding agents.
- Preserve important project context.
- Reduce duplicated work.
- Minimise unnecessary token consumption.
- Maintain development continuity across sessions.
- Avoid repeatedly explaining the same project.

Skyr is designed to make AI-assisted development less dependent on a single model, provider or session.

See the [fictional example handoff](example/example-handoff.md).
