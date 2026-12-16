# Exemplo de estrutura de pacote

[Read in English](package-structure.md)

```text
wes-maup-1.30.0-to-1.31.0.zip
  maup.json
  RELEASE-NOTES.md
  files/
    assets/css/main.css
    inc/modules/snippets.php
    docs/changelog.md
```

O manifesto declara identidade, versões base e alvo, destino e ação de cada arquivo, exclusões declaradas movidas para quarentena, caminhos protegidos e hashes. Veja `package-manifest.example.json`.

Forma original de agosto de 2026, para referência histórica:

```text
update.zip
  maup.zip
    wpatcher/maup.php
    backup/
  arquivos.zip
    maup.txt
    <árvore de pastas de destino com os arquivos a atualizar>
```
