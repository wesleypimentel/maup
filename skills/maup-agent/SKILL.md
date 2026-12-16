# MAUP agent skill

Use this skill when generating, validating, or applying MAUP update packages. MAUP is the Managed Application Update Protocol: package, applier, and backup.

## Generate a package

- Confirm the application identity, current base version, and target version before building anything.
- Include only changed files, incremental over the declared base whenever possible.
- Name the package `<app>-maup-<from>-to-<to>.zip`.
- Declare every file destination explicitly, through the folder tree, the manifest, or an in-file path marker. Include Markdown and new files in the same rule.
- Write a manifest with app identity, base and target versions, file list, destinations, actions, hashes, deletions, and protected paths.
- Declare deletions explicitly. Never rely on omission to delete.
- Never include protected paths such as environment files, version control folders, or user uploads.
- Run quality checks before delivery and report conflict expectations honestly.

## Validate a package

- Check structure, manifest, identity, and base version compatibility.
- Refuse destinations outside the application root and any path traversal.
- Verify hashes when declared.
- Report conflicts, especially on protected files, and never force them.
- A package that fails validation changes nothing.

## Apply a package

- Back up exactly what the package will affect before changing any file.
- Move declared deletions to registered quarantine, never erase immediately.
- Apply, verify, and log what was validated, backed up, applied, and deleted.
- Keep the backup available and state the rollback path plainly.
- Never claim automatic rollback unless the applier actually performs it.

## Communicate

State base and target versions, file count, deletions, protected paths respected, backup location, and rollback instructions. Separate what the protocol requires from what a specific tool implements.
