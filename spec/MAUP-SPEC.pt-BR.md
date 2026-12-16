# Especificação MAUP

Versão 1.0. Managed Application Update Protocol, Protocolo de Atualização Gerenciada de Aplicações, criado por Wesley Pimentel.

[Read in English](MAUP-SPEC.md)

## 1. Propósito

O MAUP define como uma aplicação web baseada em arquivos é atualizada por meio de um pacote gerenciado, com validação prévia, backup automático, aplicação registrada, exclusões declaradas e rollback. Ele substitui o envio manual de arquivos por FTP em ambientes sem pipeline de deploy estruturado.

## 2. Escopo

O MAUP atualiza arquivos em aplicações com estrutura de pastas. Ele não atualiza banco de dados, não roda migrations e não substitui controle de versão. Git é recomendado, nunca exigido.

## 3. Papéis

- **Pacote**: o artefato de atualização versionado.
- **Aplicador**: o motor que valida, faz backup, aplica e registra. Aplicadores de referência incluem um aplicador web dentro da aplicação e um aplicador desktop no Windows.
- **Repositório**: uma fonte opcional e configurada de pacotes publicados, canais e chaves públicas.
- **Studio**: uma central opcional que monta e publica releases.

O protocolo não exige nenhuma ferramenta específica. Uma implementação está em conformidade com o MAUP quando segue as regras de pacote, validação, backup, exclusão e rollback desta especificação.

## 4. Formato do pacote

Um pacote MAUP é um arquivo ZIP, incremental sobre uma versão base declarada sempre que possível.

Convenção de nome: `<app>-maup-<de>-to-<para>.zip`, por exemplo `wes-maup-1.30.0-to-1.31.0.zip`.

Um pacote contém:

- Os arquivos do payload, preservando a estrutura de pastas de destino ou declarando o destino de cada arquivo explicitamente.
- Um manifesto declarando identidade da aplicação, versão base, versão alvo, lista de arquivos, destinos, exclusões e hashes de integridade.
- Notas de release e changelog opcionais.

Forma original, agosto de 2026: um ZIP externo contendo dois ZIPs internos, o pacote do motor e o pacote de arquivos, com um arquivo de instruções declarando o diretório de destino. O manifesto generaliza essas instruções.

## 5. Declaração de destino

Todo arquivo de um pacote declara para onde vai. Implementações podem usar a árvore de pastas do payload, uma entrada no manifesto ou um marcador de caminho dentro do arquivo. Na implementação do tema wes, todo arquivo, incluindo Markdown e arquivos novos, carrega um marcador de caminho para o aplicador descobrir seu destino.

Se nenhum destino for declarado, o destino padrão é a raiz da aplicação. Destinos fora da raiz da aplicação são inválidos e devem ser recusados. Path traversal é um erro que cancela o pacote inteiro.

## 6. Validação antes da aplicação

Antes de alterar qualquer arquivo, o aplicador deve validar:

- Estrutura do pacote e integridade do manifesto.
- Identidade da aplicação e compatibilidade da versão base.
- Todo caminho de destino, recusando qualquer coisa fora da raiz permitida.
- Caminhos protegidos, que nunca são sobrescritos, por exemplo arquivos de ambiente, pastas de controle de versão e uploads do usuário.
- Hashes dos arquivos quando declarados, SHA-256 recomendado.
- Conflitos com arquivos modificados localmente ou protegidos. Conflitos em arquivos protegidos nunca são forçados.

A análise é interrompida antes da instalação quando a validação falha. Um pacote que falha não altera nada.

## 7. Backup

Antes de aplicar, o aplicador cria um backup automático exatamente do estado que o pacote vai afetar: arquivos que serão atualizados ou excluídos, preservando a estrutura de pastas, nomeado com data e hora ou com a transição de versão. Arquivos personalizados fora do pacote permanecem intocados.

## 8. Aplicação

A aplicação é transacional na intenção: validar tudo, fazer backup, aplicar, verificar e registrar. Se a aplicação falhar no meio, o backup continua disponível e o rollback deve ser possível. Um aplicador desktop deve tratar o pacote como tudo-ou-nada.

Implementações com Smart Merge podem mesclar alterações de arquivos e devem reportar a contagem de conflitos. Zero conflitos é o resultado esperado de um pacote incremental limpo.

## 9. Exclusões

Um arquivo ausente de um pacote nunca é excluído por omissão. A exclusão é sempre declarada explicitamente no manifesto ou em um arquivo de exclusões gerado com simulação antes do agendamento.

Exclusões declaradas movem os arquivos para uma quarentena ou lixeira registrada dentro da estrutura, em vez de apagá-los de imediato, para uma exclusão por engano poder ser reconciliada e restaurada. A exclusão é reversível e auditável, espelhando o backup.

## 10. Rollback

O rollback restaura os arquivos atualizados a partir do backup, devolve os arquivos excluídos da quarentena ou do backup e remove os arquivos criados pelo pacote. No método original o rollback é manual, extraindo o pacote de backup sobre a raiz da aplicação. Implementações podem automatizá-lo, e nunca devem prometer rollback automático que não executam de verdade.

## 11. Versionamento

Versionamento semântico, independente por peça: especificação do protocolo, runtime, bootstrapper, studio, repositório e cada aplicação. Atualizar o runtime não atualiza a aplicação. Os nomes dos pacotes declaram a transição da versão base para a versão alvo.

## 12. Adoção

Uma aplicação existente se torna pronta para MAUP de forma progressiva. Metadados não são exigidos em todo arquivo legado; caminho e hash bastam para começar. Um bootstrapper pode analisar uma aplicação sem executar seus arquivos, configurar identidade e caminhos protegidos ou ignorados, instalar os endpoints do aplicador e se remover ao final.

## 13. Regras de segurança

- Caminhos protegidos nunca são alterados por um pacote.
- Destinos ficam confinados à raiz da aplicação.
- Hashes verificam integridade; releases assinadas com chave pública, por exemplo Ed25519, verificam origem quando um repositório é usado.
- O aplicador registra o que foi validado, copiado para backup, aplicado, excluído e revertido.
- Um pacote que falha na validação não altera nada.
