# Adotando o MAUP em uma aplicação existente

[Read in English](ADOPTION.md)

Sua aplicação já existe e nunca ouviu falar de MAUP. Este guia é como ela entra, de forma progressiva, sem reescrita e sem parar o mundo.

## O problema do ovo e da galinha

Para receber patch por dentro, a aplicação precisa da tela do MAUP instalada. Mas ela ainda não recebe patch nenhum. Então a primeira entrada acontece do jeito antigo, uma única vez: você sobe uma pasta do MAUP no diretório da aplicação via FTP.

Essa pasta traz o **bootstrapper**, a ferramenta de adoção. Ele varre os arquivos e a estrutura de pastas sem executar a aplicação, mapeia o que existe e o que é elegível para atualização gerenciada, configura a identidade da aplicação e os caminhos protegidos ou ignorados que pacote nenhum pode tocar, e instala a tela administrativa do MAUP, com login e setup. A partir daí a aplicação já recebe uploads de patch por dentro, e o bootstrapper cumpriu o papel dele. Pela especificação, ele pode se remover ao final.

## Extração, sem IA nenhuma

O passo seguinte é a extração, e ela não usa IA. A ferramenta gera uma análise programática da arquitetura, a aplicação documentada com os olhos do MAUP, mais um zip só da parte estrutural e funcional: HTML, CSS, JavaScript, PHP e o que mais compõe a aplicação, ignorando mídia, banco de dados e storage. Junto vai um prompt de extração já pronto, que ensina a IA a operar pelo protocolo: como montar o pacote, declarar destinos e versões e declarar exclusões.

## A IA conhece o sistema inteiro

Aí você manda para a IA duas coisas: o prompt com a análise, e o zip da aplicação. Ela devolve os arquivos com cabeçalho MAUP e, mais importante, a partir daí ela conhece o sistema inteiro: arquitetura, arquivos, como cada peça se encaixa. Quando você pede um botão novo, uma tela ou um recurso, ela já sabe onde aquilo mora e devolve a entrega no formato de patch correto, pronta para o MAUP receber.

## O ciclo fecha dentro da aplicação

Você joga o patch na tela do MAUP. Ele valida, guarda backup, aplica e registra. Se alguma coisa der errado, o histórico está ali mesmo e você volta para a versão anterior sem sair da tela. Se deu certo, a aplicação simplesmente continua, atualizada.

## Adoção progressiva

Cabeçalho nos arquivos existentes **não é obrigatório para começar**. Pela especificação, caminho e hash bastam para uma aplicação legada entrar no MAUP. Os metadados chegam de forma progressiva, nos arquivos que forem sendo tocados, sem exigir reescrever o sistema inteiro antes do primeiro patch.

## O que o MAUP não faz

O MAUP atualiza arquivos. Ele não atualiza banco de dados e não roda migrations. Se uma mudança exige alterar estrutura de dados, isso continua sendo responsabilidade da aplicação e do processo dela. O MAUP também não substitui controle de versão: Git é recomendado, nunca obrigatório.

## Checklist

1. Suba a pasta do MAUP via FTP, uma única vez.
2. Rode a varredura do bootstrapper e revise caminhos elegíveis, protegidos e ignorados.
3. Conclua o setup da tela administrativa e confirme o login.
4. Gere a extração: análise da arquitetura, zip estrutural e prompt pronto.
5. Envie prompt e zip para a IA e receba os arquivos com cabeçalho.
6. Aplique o primeiro patch pela tela do MAUP e confirme que o backup foi criado.
7. Teste o rollback uma vez, de propósito, antes de precisar dele em produção.
