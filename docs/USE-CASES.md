# Use cases

[Leia em português](USE-CASES.pt-BR.md)

## Updating a client system without FTP

A custom PHP admin runs on shared hosting. The developer builds `leads-admin-maup-3.5.0-to-3.6.0.zip`, sends it to the client or drops it in the project folder, and the applier validates destinations, backs up the affected files with date and time, applies, and logs the transition. The client never opens an FTP client and never overwrites files by hand.

## Updating a WordPress theme

A theme evolves through incremental packages such as `wes-maup-1.30.0-to-1.31.0.zip`. Every file declares its destination, including Markdown and new files. The applier reports conflicts before installing, refuses protected paths, and keeps the previous state restorable. Dozens of versions can ship this way without a deploy pipeline.

## Updating your own tools

Desktop and web tools you maintain yourself get the same discipline as client systems: declared base and target versions, backup before change, quarantine for deletions, and rollback. The protocol is the habit, not the size of the project.

## Handing an update to a non-technical person

The package carries the instructions. The person drops one ZIP in the right place and opens the applier, or the desktop applier notices the package in the project root. Validation and backup happen before anything changes, so the risky part is engineered, not remembered.

## Recovering from a bad update

A package breaks production. The backup taken before application holds exactly the previous state of the affected files, and declared deletions sit in quarantine. Rollback restores updated files, returns deleted ones, and removes created ones. Recovery is a procedure, not an improvisation.
