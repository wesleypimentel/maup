# Generating MAUP patches with AI

[Leia em português](AI-PATCHES.pt-BR.md)

MAUP was shaped by a practical discovery: with a strict package protocol, even a conversational AI chat can produce production-ready updates, because the protocol carries the discipline the conversation cannot.

## The workflow

1. Give the AI the application context: identity, current version, folder structure, protected paths, and the change request.
2. Ask for an incremental package from the current version to the next, only changed files, each declaring its destination.
3. Require the manifest, release notes, declared deletions, and hashes in the same delivery.
4. Review the package before applying: file list, destinations, deletions, and anything touching protected paths.
5. Apply through the applier, which validates again, backs up, applies, and logs.
6. Keep the backup and the package together, so the transition can be audited or rolled back.

## Prompt skeleton

```text
You are generating a MAUP update package.
Application: <id and name>. Base version: <x.y.z>. Target version: <x.y.z>.
Protected paths, never include or overwrite: <list>.
Change request: <what must change and why>.
Deliver one ZIP named <app>-maup-<from>-to-<to>.zip containing only changed
files, each declaring its destination, a manifest with files, actions,
deletions and hashes, and release notes. Declare deletions explicitly.
Never delete by omission. Report conflicts and risks honestly.
```

## Why it works

The agent decides, the tool executes, the human authorizes. The protocol turns AI output from loose code into a versioned, validated, reversible operation. That is how dozens of theme versions and several tools evolved through patches without depending on a full agent infrastructure.

The companion skill for AI agents lives in `skills/maup-agent/SKILL.md`.
