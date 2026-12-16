# MAUP Specification

Version 1.0. Managed Application Update Protocol, created by Wesley Pimentel.

[Leia em português](MAUP-SPEC.pt-BR.md)

## 1. Purpose

MAUP defines how a file-based web application is updated through a managed package, with prior validation, automatic backup, recorded application, declared deletions, and rollback. It replaces manual file upload by FTP in environments without a structured deploy pipeline.

## 2. Scope

MAUP updates files in applications with a folder structure. It does not update databases, does not run migrations, and does not replace version control. Git is recommended, never required.

## 3. Roles

- **Package**: the versioned update artifact.
- **Applier**: the engine that validates, backs up, applies, and logs. Reference appliers include a web applier inside the application and a desktop applier on Windows.
- **Repository**: an optional configured source of published packages, channels, and public keys.
- **Studio**: an optional central that builds and publishes releases.

The protocol does not require any specific tool. An implementation is MAUP-compliant when it follows the package, validation, backup, deletion, and rollback rules in this specification.

## 4. Package format

A MAUP package is a ZIP archive, incremental over a declared base version whenever possible.

Naming convention: `<app>-maup-<from>-to-<to>.zip`, for example `wes-maup-1.30.0-to-1.31.0.zip`.

A package contains:

- The payload files, preserving the destination folder structure, or declaring each file destination explicitly.
- A manifest declaring application identity, base version, target version, file list, destinations, deletions, and integrity hashes.
- Optional release notes and changelog.

Original form, August 2026: an outer ZIP containing two inner ZIPs, the engine package and the files package, with an instructions file declaring the destination directory. The manifest generalizes those instructions.

## 5. Destination declaration

Every file in a package declares where it goes. Implementations may use the payload folder tree, a manifest entry, or an in-file path marker. In the wes theme implementation, every file, including Markdown and new files, carries a path marker so the applier discovers its destination.

If no destination is declared, the default destination is the application root. Destinations outside the application root are invalid and must be refused. Path traversal is an error that cancels the whole package.

## 6. Validation before application

Before changing any file, the applier must validate:

- Package structure and manifest integrity.
- Application identity and base version compatibility.
- Every destination path, refusing anything outside the permitted root.
- Protected paths, which are never overwritten, for example environment files, version control folders, and user uploads.
- File hashes when declared, SHA-256 recommended.
- Conflicts with locally modified or protected files. Conflicts on protected files are never forced.

Analysis is interrupted before installation when validation fails. A failed package changes nothing.

## 7. Backup

Before applying, the applier creates an automatic backup of exactly the state the package will affect: files that will be updated or deleted, preserving folder structure, named with date and time or with the version transition. Custom files outside the package remain untouched.

## 8. Application

Application is transactional in intent: validate everything, back up, apply, verify, and log. If application fails midway, the backup remains available and rollback must be possible. A desktop applier must treat the package as all-or-nothing.

Smart Merge implementations may merge file changes and must report conflict counts. Zero conflicts is the expected result for a clean incremental package.

## 9. Deletions

A file absent from a package is never deleted by omission. Deletion is always declared explicitly in the manifest or in a deletions file generated with simulation before scheduling.

Declared deletions move files to a registered quarantine or trash area inside the structure, instead of erasing them immediately, so an mistaken deletion can be reconciled and restored. Deletion is reversible and auditable, mirroring the backup.

## 10. Rollback

Rollback restores updated files from the backup, returns deleted files from quarantine or backup, and removes files created by the package. In the original method rollback is manual, extracting the backup package over the application root. Implementations may automate it, and must never claim automatic rollback they do not actually perform.

## 11. Versioning

Semantic versioning, independent per piece: protocol specification, runtime, bootstrapper, studio, repository, and each application. Updating the runtime does not update the application. Package names declare the transition from base to target version.

## 12. Adoption

An existing application becomes MAUP-ready progressively. Metadata is not required in every legacy file; path and hash are enough to start. A bootstrapper may analyze an application without executing its files, configure identity and protected or ignored paths, install the applier endpoints, and remove itself at the end.

## 13. Security rules

- Protected paths are never altered by a package.
- Destinations are confined to the application root.
- Hashes verify integrity; signed releases with a public key, for example Ed25519, verify origin when a repository is used.
- The applier logs what was validated, backed up, applied, deleted, and rolled back.
- A package that fails validation changes nothing.
