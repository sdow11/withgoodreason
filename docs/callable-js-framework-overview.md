# callable.js Framework Overview

Instrumentation framework for AI-native applications where functions become agent-callable, voice-callable, and logic-validated via an ASP chronicle.

## 1. Introduction

callable.js is a zero-dependency TypeScript/JavaScript instrumentation layer. Developers decorate normal functions with `@callable`; callable.js auto-registers function schemas, exposes protocol surfaces, and records execution events into an ASP chronicle.

Core philosophy: **the function is the schema**.

## 2. Architecture

Key modules:

- `@callable` decorator
- Function registry
- Executor
- ASP chronicle
- Clingo reasoner
- LLM reasoner
- Context broker
- Agent + voice connectors

## 3. ASP Chronicle

Events are stored in ASP facts and become directly queryable by the reasoner.

- Formal drift detection
- Chronological causality
- Replay-driven undo/redo
- Session-level analytics and export

## 4. Clingo Reasoner

Before execution:

1. Facts assembled from state + chronicle
2. Pending function injected
3. Rules solved by Clingo
4. Hard constraints block invalid calls
5. Soft warnings passed through

Also supports planning mode (minimal valid action sequence to a goal).

## 5. Context Broker

Builds compact semantic context for agents from:

- user message
- selection
- attachments
- summarized module state
- pinned references

Maintains token budgets and relevance.

## 6. Voice Integration

Voice is a first-class caller:

voice transcript → intent resolution → same executor path as MCP/agent/UI.

## 7. Multi-App Design

Supports multiple modules/apps sharing:

- one chronicle
- shared assets
- unified context broker
- single agent layer

## 8. Headless + Protocol Surfaces

Runs in browser, Node, edge, Deno, Bun.

Protocol adapters:

- MCP server
- A2A server/client

Both are first-class chronicle callers.

## 9. Plugin Model

Swappable interfaces for:

- reasoner
- agent provider
- voice provider
- persistence
- chronicle backend
- protocol transports

Null implementations enable incremental adoption.

## 10. callable.cloud Relationship

callable.cloud is the hosted relay layer for callable.js MCP endpoints.

- callable.js remains instrumentation/runtime layer.
- callable.cloud provides hosted auth/routing/relay infrastructure.
- inference remains local to the user model runtime.
