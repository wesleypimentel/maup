# Adopting MAUP in an existing application

[Leia em português](ADOPTION.pt-BR.md)

Your application already exists and has never heard of MAUP. This guide is how it gets in, progressively, without a rewrite and without stopping the world.

## The chicken and egg problem

To receive a patch from inside, the application needs the MAUP screen installed. But it does not receive patches yet. So the first entry happens the old way, once: you upload a MAUP folder into the application directory by FTP.

That folder carries the **bootstrapper**, the adoption tool. It scans the files and folder structure without executing the application, maps what exists and what is eligible for managed updates, configures the application identity and the protected or ignored paths that no package may touch, and installs the MAUP administration screen, with login and setup. From that point the application can receive patch uploads from inside, and the bootstrapper has done its job. Per the specification, it may remove itself at the end.

## Extraction, with no AI involved

The next step is extraction, and it uses no AI at all. The tool produces a programmatic analysis of the application architecture, the application documented through MAUP eyes, plus a ZIP containing only the structural and functional part: HTML, CSS, JavaScript, PHP and whatever else makes up the application, ignoring media, database and storage. Along with it comes a ready extraction prompt that teaches an AI how to operate under the protocol: how to build a package, declare destinations and versions, and declare deletions.

## The AI learns the whole system

You then send the AI two things: the prompt with the analysis, and the ZIP of the application. It returns files carrying MAUP headers and, more importantly, from then on it knows the whole system: architecture, files, how each piece fits. When you ask for a new button, a screen or a feature, it already knows where that lives and returns the delivery in the correct patch format, ready for MAUP to receive.

## The cycle closes inside the application

You drop the patch into the MAUP screen. It validates, creates a backup, applies and records. If something goes wrong, the history is right there and you return to the previous version without leaving the screen. If it works, the application simply continues, updated.

## Progressive adoption

Headers in existing files are **not required to start**. Under the specification, path and hash are enough for a legacy application to enter MAUP. Metadata arrives progressively, in the files that get touched, with no demand to rewrite the whole system before the first patch.

## What MAUP does not do

MAUP updates files. It does not update databases and does not run migrations. If a change requires altering data structure, that remains the responsibility of the application and its own process. MAUP also does not replace version control: Git is recommended, never required.

## Checklist

1. Upload the MAUP folder by FTP, once.
2. Run the bootstrapper scan and review eligible, protected and ignored paths.
3. Finish the administration screen setup and confirm login works.
4. Generate the extraction: architecture analysis, structural ZIP and ready prompt.
5. Send prompt and ZIP to the AI and receive files with headers.
6. Apply the first patch through the MAUP screen and confirm the backup was created.
7. Test rollback once, on purpose, before you need it in production.
