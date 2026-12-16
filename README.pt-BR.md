# MAUP

**Managed Application Update Protocol**, Protocolo de Atualização Gerenciada de Aplicações.

O MAUP é um protocolo para atualizar aplicações web baseadas em arquivos por meio de pacotes gerenciados: seguro, rastreável e reversível, sem depender de FTP ou de acesso direto ao servidor.

Você não sobe arquivos soltos. Você entrega um pacote de atualização. Um aplicador valida o pacote, registra a operação, cria um backup automático do estado atual e só então altera os arquivos. Se algo der errado, você volta atrás a partir desse backup.

## Os três pilares

1. **Pacote**: um pacote de atualização versionado que declara o que muda, para onde cada arquivo vai e o que deve ser removido.
2. **Aplicador**: o motor que valida o pacote, confere os destinos, faz o backup, aplica e registra.
3. **Backup**: uma cópia automática exatamente do que o pacote vai afetar, feita antes de qualquer alteração, para toda atualização poder ser desfeita.

## Por que o MAUP existe

Aplicações web personalizadas costumam viver em hospedagens sem pipeline de deploy estruturado. O fluxo comum é gerar os arquivos, subir por FTP e torcer para funcionar. Esse modelo esquece arquivos, sobrescreve por engano, não guarda histórico, não cria backup e não permite reverter rápido.

O MAUP padroniza essa operação. Ele traz para aplicações web simples o controle que pipelines modernos de deploy oferecem, sem exigir infraestrutura complexa.

## O que o MAUP é e o que não é

O MAUP é um conceito e um protocolo. Ferramentas podem implementá-lo, e existem implementações de referência, mas o produto é o protocolo: formato de pacote, regras de validação, semântica de backup e rollback, caminhos protegidos, exclusões declaradas e versionamento.

O MAUP atualiza arquivos. Ele não atualiza banco de dados. Funciona para qualquer aplicação web baseada em arquivos com estrutura de pastas, incluindo temas e plugins WordPress, sistemas PHP personalizados e sites estáticos.

## Estado honesto

O MAUP foi criado por Wesley Pimentel em agosto de 2026 e evoluiu no uso real: um método manual de pacotes, uma especificação, um bootstrapper, um runtime, um studio e repositório, patches incrementais de tema e um aplicador para Windows. A implementação do dia a dia é intencionalmente simples: pacotes seguindo as premissas MAUP com backup automático. Este repositório documenta o protocolo como foi desenhado, como evoluiu e como é usado de verdade, separando origem, evolução e prática atual.

## Mapa do repositório

- `spec/MAUP-SPEC.md`: a especificação do protocolo.
- `docs/GETTING-STARTED.md`: documentação humana, o que é, por que importa e como adotar.
- `docs/HISTORY.md`: origem, decisões e evolução.
- `examples/`: exemplos de formato de pacote.
- `skills/maup-agent/SKILL.md`: uma skill para agentes de IA gerarem, validarem e aplicarem pacotes MAUP.

## Licença

MIT. Veja `LICENSE`.
