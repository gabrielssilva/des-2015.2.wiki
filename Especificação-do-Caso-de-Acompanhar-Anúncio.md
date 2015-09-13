## Descrição do Caso de Uso
Este caso de uso, a ser executado pelo ator Jogador, tem como finalidade acompanhar um anúncio anteriormente criado.

## Fluxo de Eventos
### Fluxo Básico

O caso de uso é iniciado assim que o Jogador seleciona um elemento da sua lista de anúncios.

|Passo|Ação do Usuário|Resposta do Sistema|
|---|---|---|
|1|O usuário seleciona um anúncio de sua lista|O sistema apresenta as informações a respeito do anúncio, além das propostas de troca ou solicitações de empréstimo de ouros usuários.|
|2|O usuário seleciona uma das propostas de troca ou solicitações de empréstimo|O sistema apresenta as informações a respeito da solicitação, e opções Aceitar e Recuar|
|3|O usuário escolhe a opção Aceitar solicitação|O sistema exibe as informações de contato do outro usuário para que possam entrar em contato, e atualiza o anúncio como concluído|
|||[O Caso de Uso é encerrado]|

### Fluxos Alternativos
#### Fluxo Alternativo 1: FA1
No Passo 3 do fluxo Principal, o usuário escolhe a opção Recusar solicitação.

|Passo|Ação do Usuário|Resposta do Sistema|
|---|---|---|
|1|O usuário seleciona uma das propostas de troca ou solicitações de empréstimo|O sistema apresenta as informações a respeito da solitação, e opções Aceitar e Recuar|
|2|O usuário escolhe a opção Recusar solicitação|O sistema remove a solicitação da lista de solicitações do anúncio|
|||[O Caso de Uso é encerrado]|

#### Fluxo Alternativo 2: FA2
No Passo 1 do fluxo Principal, o sistema retorna informações a respeito da transação corrente, caso alguma solicitação já tenha sido aceita.

|Passo|Ação do Usuário|Resposta do Sistema|
|---|---|---|
|1|O usuário seleciona um anúncio de sua lista|O sistema apresenta as informações a respeito da transação (troca ou empréstimo)|
|||[O Caso de Uso é encerrado]|

#### Fluxo Alternativo 3: FA3
No Passo 1 do fluxo Alternativo 2, o sistema exibe que o outro usuário modificou a transação.

|Passo|Ação do Usuário|Resposta do Sistema|
|---|---|---|
|1|O usuário seleciona um anúncio de sua lista|O sistema apresenta as informações a respeito da transação (troca ou empréstimo), notificando que as informações foram alteradas|
|2|O usuário seleciona a opção aprovar modificações|O sistema exibe as informações modificadas, e solicita que o usuário edite o que for necessário|
|3|O usuário aprova as modificações|O sistema atualiza o registro da transação|
|||[O Caso de Uso é encerrado]|


### Fluxos de Exceção
#### Fluxo de Exceção 1: FE1
No Passo 1 do fluxo Principal, o sistema não retorna nenhuma solicitação de empréstimo ou proposta de troca.

|Passo|Ação do Usuário|Resposta do Sistema|
|---|---|---|
|1|O usuário seleciona um anúncio de sua lista|O sistema apresenta as informações a respeito do anúncio, mas não retorna nenhuma solicitação de empréstimo ou proposta de troca.|
|||[O Caso de Uso é encerrado]|

## Requisitos Especiais
Este caso de uso não apresenta requisitos especiais.

## Condições Prévias
3## Condição Prévia 1: Acesso ao sistema
Para executar a operação, o usuário deve ter acessado o sistema com um registro válido.

## Condições Posteriores
### Condição Posterior 1: Persistência
Após a execução do caso de uso, o anúncio deve ser atualizado como concluído.

## Pontos de Extensão
### Caso de Uso Atualizar Informações da Transação
No Passo 2 do fluxo principal, o Jogador pode ativar o Caso de Uso Atualizar Informações da Transação.

### Caso de Uso Editar Anúncio
No Passo 2 do fluxo principal, o Jogador pode ativar o Caso de Uso Editar Anúncio.

### Caso de Uso Enviar Mensagem a Jogador
No Passo 1 do fluxo principal, o Jogador pode ativar o Caso de Uso Enviar Mensagem a Jogador.