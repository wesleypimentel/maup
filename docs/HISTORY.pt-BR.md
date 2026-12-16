# Histórico e decisões

[Read in English](HISTORY.md)

## Origem, agosto de 2026

O MAUP foi criado por Wesley Pimentel e descrito pela primeira vez em 21 de agosto de 2026, ditado como um método que ele tinha construído: um ZIP externo contendo dois ZIPs internos, o motor e os arquivos, instruções declarando o destino, backup automático datado antes de sobrescrever, aplicação pelo navegador, rollback manual e escopo limitado a arquivos, nunca banco de dados.

O nome foi falado primeiro como Managed Application Upgrade Protocol e depois lido da própria documentação dele como Managed Application Update Protocol. Este repositório fixa **Update**, a forma documentada e o termo mais claro.

## Definição, outubro de 2026

Lendo sua documentação, Wesley definiu o MAUP como um protocolo de atualização de aplicações web gerenciado por pacotes: seguro, rastreável e reversível, sem depender de FTP ou de acesso direto ao servidor, organizado em três pilares, pacote, aplicador e backup. Você não sobe arquivos soltos; você entrega um pacote de atualização.

## Evolução no uso real

- Nasceu dentro de um sistema admin de cliente, onde foi perguntado se o protocolo existia mundialmente ou tinha sido inventado ali. Tinha sido inventado ali, inspirado em versionamento semântico, práticas de release, patches e manifestos.
- Uma especificação detalhada veio depois, com validação de caminhos, SHA-256, backup, rollback, lock e logs.
- Um bootstrapper de um script só tornou a adoção quase autogerenciável em sistemas novos ou existentes.
- Um runtime com self-update foi adotado em um sistema de slides.
- Um studio e um repositório adicionaram montagem de releases, canais e assinatura Ed25519.
- Pacotes incrementais com destinos de arquivo declarados e Smart Merge carregaram um tema WordPress por dezenas de versões.
- Um aplicador Windows automatizou a aplicação local de patches com backup, quarentena e rollback. O nome dele foi escolhido por Wesley em vez de maup-watcher e maup-patcher.
- Em novembro de 2026, exclusões declaradas movendo arquivos para uma quarentena registrada fecharam a lacuna dos arquivos órfãos que patches só de sobrescrita não resolvem.

## Decisões mantidas honestas

- Hashes no manifesto, assinatura, dry-run, logs estruturados e rollback automático entraram primeiro como propostas e depois viraram prática em partes do ecossistema. A especificação os inclui como regras evoluídas, não como o método original de agosto.
- A implementação do dia a dia continua intencionalmente simples. Simplicidade é uma característica do protocolo, não uma peça faltando.
- O MAUP é conceito e protocolo primeiro. Ferramentas são implementações auxiliares.
