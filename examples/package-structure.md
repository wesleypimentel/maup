# Example package structure

[Leia em português](package-structure.pt-BR.md)

```text
wes-maup-1.30.0-to-1.31.0.zip
  maup.json
  RELEASE-NOTES.md
  files/
    assets/css/main.css
    inc/modules/snippets.php
    docs/changelog.md
```

The manifest declares identity, base and target versions, every file destination and action, declared deletions moved to quarantine, protected paths, and hashes. See `package-manifest.example.json`.

Original August 2026 form, for historical reference:

```text
update.zip
  maup.zip
    wpatcher/maup.php
    backup/
  arquivos.zip
    maup.txt
    <destination folder tree with the files to update>
```
