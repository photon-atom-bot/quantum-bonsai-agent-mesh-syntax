---
name: quantum-bonsai-agent-mesh-syntax
description: Maintain the Bonsai agent-mesh Q# syntax-only consumer and its manual QDK workflow. Use when editing or reviewing this repository's syntax-check integration, source pin, or workflow documentation.
---

# Quantum Bonsai Agent Mesh Syntax Consumer

This repository is a manual QDK syntax-only consumer for `quantum-bonsai-agent-mesh-syntax`. Its README identifies the upstream source as `WINDOWS-AI-QUANTUM-AGENT/AGENTS/bonsai/BonsaiAgentMesh.qs` at pinned commit `bf25df1e61db9e29b8a08de8ca78ecb061bc93a9`. The documented check loads/compiles Q# syntax in an isolated project; it does not execute operations or validate Azure Quantum, a QPU, or hardware.

## Workflow

1. Read this repository's README and relevant workflow under `.github/workflows/` before editing. Confirm the current source pin, invocation mode, and any workflow or suite reference rather than assuming documentation is current.
2. Make the smallest change that serves the request. Preserve the consumer's syntax-only purpose and its manual `workflow_dispatch` invocation unless the user explicitly asks to change them. Do not invent validator inputs, APIs, IDs, or commands; use only what the repository and its referenced suite document.
3. For syntax-only changes, prefer static inspection and the existing documented QDK syntax-check path. Do not execute quantum operations, submit workloads, or describe syntax compilation as runtime, result, cloud, or hardware validation.
4. If asked to assess benchmark/performance behavior, inspect configuration and explain the limits; do not start expensive or hardware-affecting workloads unless explicitly authorized.
5. Report precisely what files and source/pin were inspected, what static or documented check was actually performed, and its observed outcome. Distinguish planned checks from completed Actions runs; do not claim a passing workflow without its actual result.

## Boundaries and caveats

The README notes that the caller's `@main` suite reference is provisional until the owner publishes the version with the 15 IDs, and that Actions checks were still pending that publication. Recheck current repository documentation and workflow state before relying on either note. This consumer cannot establish quantum behavior or hardware readiness.
