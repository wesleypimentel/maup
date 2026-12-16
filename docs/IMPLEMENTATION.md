# Implementing MAUP in a system

## Minimal implementation

1. Declare the application identity and current version in a small metadata file the applier can read.
2. List protected paths that packages must never overwrite, such as environment files, uploads, and version control folders.
3. Provide an applier entry point: a web page inside the application, a CLI command, or a desktop watcher on the project folder.
4. Accept a package ZIP, read its manifest, and validate identity, base version, destinations, protected paths, and hashes before touching anything.
5. Create a dated backup of exactly the files the package will update or delete, preserving folder structure.
6. Move declared deletions to a registered quarantine folder.
7. Apply files to their declared destinations, verify, and write a log entry with base version, target version, file count, deletions, and backup location.
8. Expose rollback: restore from the backup, return quarantined files, remove created files.

## How an update flows

The developer changes code, builds an incremental package from the current version to the next, and delivers one ZIP. The applier analyzes the package without executing application files, refuses anything outside the application root or inside protected paths, backs up, applies, and reports. The operator sees one controlled operation with a way back, instead of a folder of loose files and hope.

## Clean delivery

- One package per version transition, named with base and target versions.
- Only changed files inside, each declaring its destination.
- Manifest and release notes included, hashes declared.
- Deletions declared explicitly, never implied by absence.
- No protected files, no credentials, no local configuration inside the package.
- Quality checks before delivery, conflict expectations stated honestly.

## Growing up

Start simple: packages in the project directory with automatic backup. Add a repository when several installations need published channels and signed releases. Add a studio when building releases by hand stops scaling. The protocol stays the same at every size.
