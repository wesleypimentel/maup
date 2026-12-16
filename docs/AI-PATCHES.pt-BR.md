# Gerando patches MAUP com IA

[Read in English](AI-PATCHES.md)

O MAUP foi moldado por uma descoberta prática: com um protocolo de pacote rígido, até um chat conversacional de IA consegue produzir atualizações prontas para produção, porque o protocolo carrega a disciplina que a conversa não carrega.

## O fluxo de trabalho

1. Dê à IA o contexto da aplicação: identidade, versão atual, estrutura de pastas, caminhos protegidos e o pedido de mudança.
2. Peça um pacote incremental da versão atual para a próxima, só arquivos alterados, cada um declarando seu destino.
3. Exija o manifesto, as notas de release, as exclusões declaradas e os hashes na mesma entrega.
4. Revise o pacote antes de aplicar: lista de arquivos, destinos, exclusões e qualquer coisa tocando caminhos protegidos.
5. Aplique pelo aplicador, que valida de novo, faz backup, aplica e registra.
6. Guarde o backup e o pacote juntos, para a transição poder ser auditada ou revertida.

## Esqueleto de prompt

```text
Você está gerando um pacote de atualização MAUP.
Aplicação: <id e nome>. Versão base: <x.y.z>. Versão alvo: <x.y.z>.
Caminhos protegidos, nunca incluir nem sobrescrever: <lista>.
Pedido de mudança: <o que deve mudar e por quê>.
Entregue um ZIP chamado <app>-maup-<de>-to-<para>.zip contendo só
arquivos alterados, cada um declarando seu destino, um manifesto com
arquivos, ações, exclusões e hashes, e notas de release. Declare
exclusões explicitamente. Nunca exclua por omissão. Reporte conflitos
e riscos honestamente.
```

## Por que funciona

O agente decide, a ferramenta executa, o humano autoriza. O protocolo transforma a saída da IA de código solto em uma operação versionada, validada e reversível. Foi assim que dezenas de versões de tema e várias ferramentas evoluíram por patches sem depender de uma infraestrutura completa de agentes.

A skill companheira para agentes de IA vive em `skills/maup-agent/SKILL.md`.
