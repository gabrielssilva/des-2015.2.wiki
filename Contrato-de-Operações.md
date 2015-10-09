# Contrato de Operações

## Histórico de versão

|Data|Versão|Descrição|Autor|
|----|------|---------|-----|
|28/09/2015|1.0| Criação e Especificação dos contratos de operações|Cristiano Costa|
|07/10/2015|1.1| Adição de mais contratos de operações|Cristiano Costa|

## Contrato de Operação: cadastrarJogador

|Nome|cadastrarJogador|
|----|------|
|**Responsabilidades**|Dispor das informações necessárias para ser realizado o cadastro do usuário/jogador.|
|**Tipo**|Sistema|
|**Referências**|UC10|
|**Anotações**||
|**Exceções**|Mensagem de erro caso falte informações em algum campo obrigatório ou não validado em algum campo|
|**Saída**|Cadastro do usuário realizado com sucesso|
|**Pré-condições**|Visitante solicitar cadastro no sistema|
|**Pós-condições**|Criação de um novo usuário; Login deste novo usuário|

## Contrato de Operação: trocaEmprestimo

|Nome|trocaEmprestimo|
|----|------|
|**Responsabilidades**|Realiza a transação solicitada pelo Jogador, seja troca, seja empréstimo|
|**Tipo**|Sistema|
|**Referências**|UC03 UC04|
|**Anotações**||
|**Exceções**|Mensagem de erro caso o Jogador não esteja logado|
|**Saída**|Transação troca/empréstimo realizada|
|**Pré-condições**|Jogador logado no Sistema|
|**Pós-condições**|Se for uma troca, transação de troca solicitada e realizada; Jogadores recebem confirmação da troca; Se for um empréstimo, transação de empréstimo solicitado e realizado; Jogador recebem confirmação do empréstimo|

## Contrato de Operação: realizarAnuncio

|Nome|realizarAnuncio|
|----|------|
|**Responsabilidades**|Prover as informações necessárias pra anunciar o(s) jogo(s)|
|**Tipo**|Sistema|
|**Referências**|UC01|
|**Anotações**||
|**Exceções**|Mensagem de erro caso o Jogador não esteja logado|
|**Saída**|Anúncio realiado|
|**Pré-condições**|Jogador logado no Sistema|
|**Pós-condições**|Anúncio realizado, sistema informa o sucesso da operação; Anuncio colocado na lista de anúncios|

