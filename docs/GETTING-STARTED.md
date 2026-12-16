# Getting started with MAUP

[Leia em português](GETTING-STARTED.pt-BR.md)

## What is MAUP?

MAUP, Managed Application Update Protocol, is a protocol for updating web applications through managed packages. It was created for systems hosted where there is no structured deploy pipeline, where updating usually means uploading files by FTP and hoping.

With MAUP, you deliver a package. The applier validates it, creates an automatic backup, applies the files, and records what happened. If the update breaks something, you roll back.

## Why it is useful

- No loose files uploaded by hand, so nothing is forgotten.
- Validation before any change, including destinations and protected files.
- Automatic backup of exactly what will change.
- Declared, reversible deletions instead of orphan files or accidental erasure.
- History of what was applied, when, and from which version to which version.
- Works for simple hosting and legacy PHP systems, without complex infrastructure.

## The three pillars

Package, applier, and backup. Everything else, studio, repository, desktop applier, is an auxiliary tool implementing the same protocol.

## Adopting MAUP in an existing application

1. Identify the application root and the folders that must never be overwritten, such as environment files, uploads, and version control data. These become protected paths.
2. Install an applier: a web applier inside the application, or a desktop applier watching the project folder.
3. Declare the current version. That becomes the base version for the first package.
4. Build the first incremental package with only the changed files, each declaring its destination, plus a manifest with base and target versions.
5. Apply it through the applier. Confirm the backup was created before the files changed.
6. Test rollback once, on purpose, before you need it in production.

For the full adoption flow, bootstrapper, extraction, and progressive adoption, see [Adopting MAUP in an existing application](ADOPTION.md).

## Adopting MAUP in a new application

Start with protected paths, version declaration, and package naming from day one. Every release is a package with a declared transition, even when the team is one person and the pipeline is a chat conversation.

## Daily practice, honestly

The everyday implementation can stay simple: packages following MAUP premises, dropped in the project directory, applied with automatic backup. The protocol scales from that simplicity to signed repositories and a release studio, without forcing the full apparatus on anyone.
