# Começando com o MAUP

[Read in English](GETTING-STARTED.md)

## O que é o MAUP?

MAUP, Managed Application Update Protocol, é um protocolo para atualizar aplicações web por meio de pacotes gerenciados. Ele foi criado para sistemas hospedados onde não existe pipeline de deploy estruturado, onde atualizar costuma significar subir arquivos por FTP e torcer.

Com o MAUP, você entrega um pacote. O aplicador valida o pacote, cria um backup automático, aplica os arquivos e registra o que aconteceu. Se a atualização quebrar algo, você faz rollback.

## Por que ele é útil

- Nada de arquivos soltos subidos na mão, então nada é esquecido.
- Validação antes de qualquer alteração, incluindo destinos e arquivos protegidos.
- Backup automático exatamente do que vai mudar.
- Exclusões declaradas e reversíveis em vez de arquivos órfãos ou apagamento acidental.
- Histórico do que foi aplicado, quando, e de qual versão para qual versão.
- Funciona em hospedagem simples e sistemas PHP legados, sem infraestrutura complexa.

## Os três pilares

Pacote, aplicador e backup. Todo o resto, studio, repositório, aplicador desktop, é ferramenta auxiliar implementando o mesmo protocolo.

## Adotando o MAUP em uma aplicação existente

1. Identifique a raiz da aplicação e as pastas que nunca devem ser sobrescritas, como arquivos de ambiente, uploads e dados de controle de versão. Elas viram caminhos protegidos.
2. Instale um aplicador: um aplicador web dentro da aplicação ou um aplicador desktop vigiando a pasta do projeto.
3. Declare a versão atual. Ela vira a versão base do primeiro pacote.
4. Monte o primeiro pacote incremental só com os arquivos alterados, cada um declarando seu destino, mais um manifesto com versões base e alvo.
5. Aplique pelo aplicador. Confirme que o backup foi criado antes de os arquivos mudarem.
6. Teste o rollback uma vez, de propósito, antes de precisar dele em produção.

Para o fluxo completo de adoção, bootstrapper, extração e adoção progressiva, veja [Adotando o MAUP em uma aplicação existente](ADOPTION.pt-BR.md).

## Adotando o MAUP em uma aplicação nova

Comece com caminhos protegidos, declaração de versão e nome de pacote desde o primeiro dia. Toda release é um pacote com transição declarada, mesmo quando o time é uma pessoa só e o pipeline é uma conversa de chat.

## Prática diária, honestamente

A implementação do dia a dia pode continuar simples: pacotes seguindo as premissas MAUP, jogados no diretório do projeto, aplicados com backup automático. O protocolo escala dessa simplicidade até repositórios assinados e um studio de releases, sem forçar o aparato inteiro em ninguém.
