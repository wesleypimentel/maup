# Implementando o MAUP em um sistema

[Read in English](IMPLEMENTATION.md)

## Implementação mínima

1. Declare a identidade da aplicação e a versão atual em um arquivo pequeno de metadados que o aplicador consiga ler.
2. Liste os caminhos protegidos que pacotes nunca devem sobrescrever, como arquivos de ambiente, uploads e pastas de controle de versão.
3. Ofereça um ponto de entrada do aplicador: uma página web dentro da aplicação, um comando de CLI ou um watcher desktop na pasta do projeto.
4. Aceite um ZIP de pacote, leia o manifesto e valide identidade, versão base, destinos, caminhos protegidos e hashes antes de tocar em qualquer coisa.
5. Crie um backup datado exatamente dos arquivos que o pacote vai atualizar ou excluir, preservando a estrutura de pastas.
6. Mova as exclusões declaradas para uma pasta de quarentena registrada.
7. Aplique os arquivos nos destinos declarados, verifique e escreva um registro com versão base, versão alvo, contagem de arquivos, exclusões e local do backup.
8. Exponha o rollback: restaurar do backup, devolver arquivos da quarentena, remover arquivos criados.

## Como uma atualização flui

```mermaid
flowchart LR
    A[Pacote MAUP<br/>base para alvo] --> B{Validar<br/>manifesto, destinos,<br/>protegidos, hashes}
    B -->|falhou| C[Nada muda<br/>erro registrado]
    B -->|passou| D[Backup automático<br/>do que será afetado]
    D --> E[Exclusões declaradas<br/>para quarentena]
    E --> F[Aplicar arquivos<br/>nos destinos declarados]
    F --> G[Verificar e registrar<br/>versões, arquivos, backup]
    G -->|quebrou| H[Rollback<br/>restaurar, devolver,<br/>remover criados]
    H --> G
```

O desenvolvedor altera o código, monta um pacote incremental da versão atual para a próxima e entrega um ZIP. O aplicador analisa o pacote sem executar arquivos da aplicação, recusa qualquer coisa fora da raiz da aplicação ou dentro de caminhos protegidos, faz backup, aplica e reporta. O operador vê uma operação controlada com caminho de volta, em vez de uma pasta de arquivos soltos e esperança.

## Entrega limpa

- Um pacote por transição de versão, nomeado com versões base e alvo.
- Só arquivos alterados dentro, cada um declarando seu destino.
- Manifesto e notas de release incluídos, hashes declarados.
- Exclusões declaradas explicitamente, nunca implícitas por ausência.
- Nada de arquivos protegidos, credenciais ou configuração local dentro do pacote.
- Checagens de qualidade antes da entrega, expectativa de conflitos dita honestamente.

## Crescendo

Comece simples: pacotes no diretório do projeto com backup automático. Adicione um repositório quando várias instalações precisarem de canais publicados e releases assinadas. Adicione um studio quando montar releases na mão parar de escalar. O protocolo continua o mesmo em qualquer tamanho.
