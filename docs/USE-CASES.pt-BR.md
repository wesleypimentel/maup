# Casos de uso

[Read in English](USE-CASES.md)

## Atualizar um sistema de cliente sem FTP

Um admin PHP personalizado roda em hospedagem compartilhada. O desenvolvedor monta `leads-admin-maup-3.5.0-to-3.6.0.zip`, envia para o cliente ou joga na pasta do projeto, e o aplicador valida destinos, faz backup dos arquivos afetados com data e hora, aplica e registra a transição. O cliente nunca abre um cliente FTP e nunca sobrescreve arquivos na mão.

## Atualizar um tema WordPress

Um tema evolui por pacotes incrementais como `wes-maup-1.30.0-to-1.31.0.zip`. Todo arquivo declara seu destino, incluindo Markdown e arquivos novos. O aplicador reporta conflitos antes de instalar, recusa caminhos protegidos e mantém o estado anterior restaurável. Dezenas de versões podem ser entregues assim, sem pipeline de deploy.

## Atualizar suas próprias ferramentas

Ferramentas desktop e web que você mesmo mantém recebem a mesma disciplina dos sistemas de cliente: versões base e alvo declaradas, backup antes da mudança, quarentena para exclusões e rollback. O protocolo é o hábito, não o tamanho do projeto.

## Entregar uma atualização para uma pessoa não técnica

O pacote carrega as instruções. A pessoa joga um ZIP no lugar certo e abre o aplicador, ou o aplicador desktop percebe o pacote na raiz do projeto. Validação e backup acontecem antes de qualquer coisa mudar, então a parte arriscada é engenharia, não memória.

## Recuperar de uma atualização ruim

Um pacote quebra a produção. O backup feito antes da aplicação guarda exatamente o estado anterior dos arquivos afetados, e as exclusões declaradas estão na quarentena. O rollback restaura arquivos atualizados, devolve os excluídos e remove os criados. Recuperação é procedimento, não improviso.
