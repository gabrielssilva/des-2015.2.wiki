## Descrição do Caso de Uso
Este caso de uso, a ser executado pelo ator Jogador, tem como finalidade possbilitar a busca de anúncios de jogos registrados no sistema.

## Fluxo de Eventos
### Fluxo Básico

O caso de uso é iniciado assim que o Jogador escolhe a opção de Buscar Jogo.

|Passo|Ação do Usuário|Resposta do Sistema|
|---|---|---|
|1|O usuário seleciona a opção Buscar Game.|O sistema apresenta um campo de busca e uma lista dos últimos anúncios registrados no sistema|
|2|O usuário digita o nome do jogo de interesse no campo disponível e submete a busca|O sistema apresenta uma lista de resultados para a busca do usuário.|
|3|O usuário seleciona um dos anúncios da lista retornada pelo sistema|O sistema exibe as informações do anúncio desejado|
|||[O Caso de Uso é encerrado]|

### Fluxos Alternativos
#### Fluxo Alternativo 1: FA1
No Passo 2 do fluxo Principal, o sistema retorna uma lista de resultados vazia para o usuário.

|Passo|Ação do Usuário|Resposta do Sistema|
|---|---|---|
|1|O usuário digita o nome do jogo de interesse no campo disponível e submete a busca|O sistema não encontra nenhum registro do jogo pesquisado, e retorna uma lista de resultados vazia|
|||[O Caso de Uso é encerrado]|

### Fluxos de Exceção
Este caso de uso não apresenta nehum fluxo e exceção.

## Requisitos Especiais
Este caso de uso não apresenta requisitos especiais.

## Condições Prévias
Este caso de uso não apresenta condições prévias.

## Condições Posteriores
Este caso de uso não apresenta condições posteriores.

## Pontos de Extensão
### Caso de Uso Propor Troca

No Passo 3 do fluxo principal, o Jogador pode ativar o Caso de Uso Propor Troca.

### Caso de Uso Solicitar Empréstimo
No Passo 3 do fluxo principal, o Jogador pode ativar o Caso de Uso Solicitar Empréstimo.