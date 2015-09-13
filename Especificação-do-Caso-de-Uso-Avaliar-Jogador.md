## Descrição do Caso de Uso
Este caso de uso, a ser executado pelo ator Jogador, tem como finalidade avaliar um jogador por uma transação realizada com ele.

## Fluxo de Eventos
### Fluxo Básico

O caso de uso é iniciado assim que o Jogador escolhe a opção de Avaliar Jogador.

|Passo|Ação do Usuário|Resposta do Sistema|
|---|---|---|
|1|O usuário seleciona a opção Avaliar Jogador|O sistema apresenta as transações ainda não avaliadas|
|2|O usuário escolhe uma transação a ser avaliada|O sistema exibe as informações necessárias para a avaliação|
|3|O usuário digita as informações necessárias para a avaliação e submente o formulário|O sistema valida as informações e registra a avaliação.|
|||[O Caso de Uso é encerrado]|

### Fluxos Alternativos
#### Fluxo Alternativo 1: FA1
No Passo 3 do fluxo Principal, o usuário fecha a página de formulário, após a primeira resposta do sistema.

|Passo|Ação do Usuário|Resposta do Sistema|
|---|---|---|
|1|O usuário fecha a página após a abertura do formulário|O sistema não registra nenhuma informação e não apresenta nenhuma mensagem de erro|
|||[O Caso de Uso é encerrado]|


### Fluxos de Exceção
#### Fluxo de Exceção 1: FE1

No passo 1 do fluxo principal, o sistema não retorna nenhuma transação a ser avaliada.

|Passo|Ação do Usuário|Resposta do Sistema|
|---|---|---|
|1|O usuário seleciona a opção Avaliar Jogador|O sistema não retorna nenhuma transação a ser avaliada|
|||[O Caso de Uso é encerrado]|

#### Fluxo de Exceção 2: FE2

No passo 3 do fluxo principal, o usuário preenche informações incorretamente.

|Passo|Ação do Usuário|Resposta do Sistema|
|---|---|---|
|1|O usuário preenche as informações do formulário incorretamente, ou deixa campos exigidos em branco.|O sistema apresenta uma mensagem de erro|
|||[O Caso de Uso retorna ao Passo 3 do Fluxo Principal]|

## Requisitos Especiais
Este caso de uso não apresenta requisitos especiais.

## Condições Prévias
### Condição Prévia 1: Acesso ao sistema
Para executar a operação, o usuário deve ter acessado o sistema com um registro válido.

## Condições Posteriores
### Condição Posterior 1: Persistência
Após a execução do caso de uso, a transação deverá ser registrada como avaliada, e deixar de aparecer na lista de transações a serem avaliadas.

## Pontos de Extensão
Este caso de Uso não apresenta pontos de extensão.