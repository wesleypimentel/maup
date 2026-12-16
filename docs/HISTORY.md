# History and decisions

[Leia em português](HISTORY.pt-BR.md)

## Origin, August 2026

MAUP was created by Wesley Pimentel and first described on 21 August 2026, dictated as a method he had built: an outer ZIP containing two inner ZIPs, the engine and the files, instructions declaring the destination, automatic dated backup before overwriting, application through the browser, manual rollback, and a scope limited to files, never databases.

The name was first spoken as Managed Application Upgrade Protocol and later read from his own documentation as Managed Application Update Protocol. This repository fixes **Update**, the documented form and the clearer term.

## Definition, October 2026

Reading his documentation, Wesley defined MAUP as a package-managed update protocol for web applications: safe, traceable, and reversible, without depending on FTP or direct server access, organized in three pillars, package, applier, and backup. You do not upload loose files; you deliver an update package.

## Evolution through real use

- Born inside a client admin system, where the question was asked whether the protocol existed worldwide or had been invented there. It had been invented there, inspired by semantic versioning, release practices, patches, and manifests.
- A detailed specification followed, with path validation, SHA-256, backup, rollback, locking, and logs.
- A one-script bootstrapper made adoption almost self-managed in new or existing systems.
- A runtime with self-update was adopted in a slides system.
- A studio and repository added release building, channels, and Ed25519 signing.
- Incremental packages with declared file destinations and Smart Merge carried a WordPress theme through dozens of versions.
- A Windows applier automated local patch application with backup, quarantine, and rollback. Its name was chosen by Wesley over maup-watcher and maup-patcher.
- In November 2026, declared deletions moving files to a registered quarantine closed the orphan-file gap that overwrite-only patches cannot solve.

## Decisions kept honest

- Manifest hashes, signing, dry-run, structured logs, and automatic rollback entered first as proposals and later became practice in parts of the ecosystem. The specification includes them as evolved rules, not as the original August method.
- The everyday implementation remains intentionally simple. Simplicity is a feature of the protocol, not a missing piece.
- MAUP is a concept and protocol first. Tools are auxiliary implementations.
