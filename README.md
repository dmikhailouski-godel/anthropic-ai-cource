# anthropic-ai-cource

## Overview

This project implements a modular AI orchestration architecture for QA processes, focused on manageability, scalability, and enterprise-grade usage.

## Orchestrator

At the core of the system is the **Orchestrator** — a standalone Python service acting as the control plane.

It is responsible for:
- Receiving requests and managing workflows
- Defining step sequences
- Handling errors, retries, and fallback scenarios
- Centrally controlling LLM selection, integrations, and resource limits

The Orchestrator contains no QA business logic — it is solely responsible for coordination.