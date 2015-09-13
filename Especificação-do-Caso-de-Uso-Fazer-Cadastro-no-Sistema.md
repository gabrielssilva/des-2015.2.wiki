## Descrição do Caso de Uso
Este caso de uso, a ser executado pelo ator Jogador, tem como finalidade a criação de um novo registro de usuário para acesso ao sistema.

## Fluxo de Eventos
### Fluxo Básico
O caso de uso é iniciado assim que o Jogador escolhe a opção de Fazer Cadastro no Sistema.

|Passo|Ação do Usuário|Resposta do Sistema|
|---|---|---|
|1|O usuário seleciona a opção Fazer Cadastro no Sistema|O sistema apresenta um formulário com informações a serem preenchidas|
|2|O usuário preenche todas as informações necessárias e submete o formulário.|O sistema valida as informacões, apresentando uma mensagem de sucesso, e criando um novo registro de usuário no sistema.|
|||[O Caso de Uso é encerrado]|

### Fluxos Alternativos
#### Fluxo Alternativo 1: FA1
No Passo 2 do fluxo Principal, o usuário fecha a página de formulário, após a primeira resposta do sistema.

|Passo|Ação do Usuário|Resposta do Sistema|
|---|---|---|
|1|O usuário fecha a página após a abertura do formulário|O sistema não registra nenhuma informação e não apresenta nenhuma mensagem de erro|
|||[O Caso de Uso é encerrado]|

### Fluxos de Exceção
#### Fluxo de Exceção 1: FE1

No passo 2 do fluxo principal, o usuário preenche informações incorretamente.

|Passo|Ação do Usuário|Resposta do Sistema|
|---|---|---|
|1|O usuário preenche as informações do formulário incorretamente, ou deixa campos exigidos em branco.|O sistema apresenta uma mensagem de erro|
|||[O Caso de Uso retorna ao Passo 2 do Fluxo Principal]|

## Requisitos Especiais
Este caso de uso não apresenta requisitos especiais.

## Condições Prévias
Este caso de uso não apresenta condições prévias. 

## Condições Posteriores
### Condição Posterior 1: Persistência
Após a execução do caso de uso, um novo registro de usuário deve ser registrado no sistema, possibilitando o registro de um novo usuário.

## Pontos de Extensão
Este caso de Uso não apresenta pontos de extensão.