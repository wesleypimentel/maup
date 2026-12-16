# MAUP

[Leia em português](README.pt-BR.md)

**Managed Application Update Protocol**

MAUP is a protocol for updating file-based web applications through managed packages: safe, traceable and reversible, without depending on FTP or direct server access.

You do not upload loose files. You deliver an update package. An applier validates it, records it, creates an automatic backup of the current state, and only then changes files. If something goes wrong, you roll back from that backup.

## The three pillars

1. **Package**: a versioned update package that declares what changes, where each file goes, and what must be removed.
2. **Applier**: the engine that validates the package, checks destinations, backs up, applies, and logs.
3. **Backup**: an automatic snapshot of exactly what the package will affect, taken before any change, so every update can be undone.

## How an update flows

```mermaid
flowchart LR
    A[MAUP package<br/>base to target] --> B{Validate}
    B -->|failed| C[Nothing changes]
    B -->|passed| D[Automatic backup]
    D --> E[Apply and log]
    E -->|broke| F[Rollback]
    F --> E
```

## Why MAUP exists

Custom web applications often live in hosting without a structured deploy pipeline. The common flow is generating files, uploading them by FTP, and hoping everything works. That model forgets files, overwrites by accident, keeps no history, creates no backup, and cannot be reverted quickly.

MAUP standardizes that operation. It brings to simple web applications the control modern deploy pipelines offer, without requiring complex infrastructure.

## What MAUP is and is not

MAUP is a concept and a protocol. Tools may implement it, and reference implementations exist, but the protocol is the product: package format, validation rules, backup and rollback semantics, protected paths, declared deletions, and versioning.

MAUP updates files. It does not update databases. It works for any file-based web application with a folder structure, including WordPress themes and plugins, custom PHP systems, and static sites.

## Honest state

MAUP was created by Wesley Pimentel in August 2026 and evolved through real use: a manual package method, a specification, a bootstrapper, a runtime, a studio and repository, incremental theme patches, and a Windows applier. The everyday implementation is intentionally simple: packages following MAUP premises with automatic backup. This repository documents the protocol as designed, as evolved, and as actually used, separating origin, evolution, and current practice.

This repository publishes the specification, guides, examples, and the AI agent skill. The bootstrapper and applier are described as reference roles in the protocol; their source code is not included in this repository yet. Treat this package as a conceptually complete protocol reference, not as a tested, runnable implementation: validate any implementation in staging, with backups, before using it in production.

## Repository map

- `spec/MAUP-SPEC.md`: the protocol specification.
- `docs/GETTING-STARTED.md`: human documentation, what it is, why it matters, and how to adopt it.
- `docs/ADOPTION.md`: how an existing application becomes MAUP-ready, bootstrapper, extraction, and progressive adoption.
- `docs/HISTORY.md`: origin, decisions, and evolution.
- `docs/USE-CASES.md`: real update scenarios, from client systems to recovery.
- `docs/IMPLEMENTATION.md`: how to implement MAUP in a system and deliver packages cleanly.
- `docs/AI-PATCHES.md`: generating MAUP patches with AI, including a prompt skeleton.
- `examples/`: package format examples.
- `skills/maup-agent/SKILL.md`: a skill for AI agents to generate, validate, and apply MAUP packages.

## License

MIT. See `LICENSE`.
