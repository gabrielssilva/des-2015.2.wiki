# Especificação de Caso do Solicitar Empréstimo

## Descrição do Caso de Uso
Este caso de uso, a ser executado pelo ator Jogador, tem como finalidade a solicitação de empréstimo de um jogo anteriormente anunciado por outro Jogador.

## Fluxo de Eventos
### Fluxo Básico
O caso de uso é iniciado assim que o Jogador seleciona a opção Solicitar Empréstimo na página de um anúncio, apresentado pelo sistema no Passo 3 do fluxo principal do Caso de Uso Buscar Jogo.

|Passo|Ação do Usuário|Resposta do Sistema|
|---|---|---|
|1|O usuário seleciona a opção Propor Troca a partir de um anúncio|O sistema apresenta um formuário com as informações necessárias para a proposta da troca|
|2|O usuário preenche as informações requisitadas pelo sistema e submete o formulário|O sistema valida as informações e confirma o envio da proposta|
|||[O Caso de Uso é encerrado]|

### Fluxos Alternativos
#### Fluxo Alternativo 1: FA1
No Passo 2 do fluxo Principal, o Jogador fecha a página de formulário, após a primeira resposta do sistema.

|Passo|Ação do Usuário|Resposta do Sistema|
|---|---|---|
|1|O usuário fecha a página após a abertura do formulário|O sistema não registra nenhuma informação e não apresenta nenhuma mensagem de erro|
|||[O Caso de Uso é encerrado]|


### Fluxos de Exceção
#### Fluxo de Exceção 1: FE1

No Passo 2 do fluxo Principal, o Jogador preenche incorretamente o formulário apresentado.

|Passo|Ação do Usuário|Resposta do Sistema|
|---|---|---|
|1|O usuário preenche o formulário de solicitação de empréstimo incorretamente|O sistema apresenta uma mensagem de erro a respeito da validação das informações|
|||[O Caso de Uso retorna ao Passo 2 do Fluxo Principal]|

## Requisitos Especiais
Este caso de uso não apresenta requisitos especiais.

## Condições Prévias
### Condição Prévia 1: Acesso
O usuário deve estar logado ao sistema com um registro válido

## Condições Posteriores
### Condição Posterior 1: Persistência
Uma nova solicitação de empréstimo deve ser registrada no sistema após a execução do caso de uso

## Pontos de Extensão
Este caso de uso não apresenta pontos de extensão