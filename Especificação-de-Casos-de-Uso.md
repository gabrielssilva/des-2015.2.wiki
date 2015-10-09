## Histórico de versão

|Data|Versão|Descrição|Autor|
|----|------|---------|-----|
|13/09/2015|1.0| Criação do documento e Especificação dos casos de uso|Gabriel Silva|
|22/09/2015|1.1| Refinamento do Diagrama de Casos de Uso|Gabriel Silva|
|07/10/2015|1.2|Refinamento do Diagrama de Casos de Uso - inclui login|Ana Carolina|
|08/10/2015|1.3|Refinamento do Diagrama de Casos de Uso|Ana Carolina e Gabriel|

## Diagrama de Casos de Uso

![](https://github.com/gabrielssilva/des-2015.2/blob/master/dsw/imagens/coop1.png)

O Jogador e o Visitante são os dois atores do sistema. O Visitante desempenha atividades que não exigem autenticação, como a listagem dos jogos cadastrados e o registro no sistema. As demais atividades exigem uma sessão válida, portanto ações como a Criação de Anúncios e Proposição de Trocas ou Empréstimos apenas poderão ser executadas pelo Jogador.

Algumas características específicas, como as pré-condições, não podem ser representadas claramente através do Diagrama. As especificações dos casos de Uso, apresentadas em uma seção posterior desta página, ajudam nestes casos.

### Identificação dos Atores

|Código|Ator|Descrição|
|------|----|---------|
|A01|Jogador|Usuário primário do sistema, capaz de criar, alterar, e pesquisar por anúncios, e solicitar trocas e empréstimos|
|A02|Visitante|Usuário secundário, que pode navegar pelo site, fazer a busca por jogos e se registrar no sistema.|

### Identificação dos Casos de Uso

|Código|Caso de Uso|
|------|----|
|UC01|Criar Anúncio|
|UC02|Buscar Game|
|UC03|Propor Troca|
|UC04|Solicitar Empréstimo|
|UC05|Avaliar Jogador|
|UC06|Acompanhar Anúncio|
|UC07|Atualizar Informações da transação|
|UC08|Editar Anúncio|
|UC09|Enviar Mensagem a Jogador|
|UC10|Fazer Cadastro no Sistema|

## Detalhamento dos Casos de Uso

- [[UC01: Criar Anúncio|Especificação-de-Caso-de-Uso-Criar-Anúncio]]
- [[UC02: Buscar Game|Especificação-do-Caso-de-Buscar-Game]]
- [[UC03: Propor Troca|Especificação-do-Caso-de-Propor-Troca]]
- [[UC04: Solicitar Empréstimo|Especificação-de-Caso-do-Solicitar-Empréstimo]]
- [[UC05: Avaliar Jogador|Especificação-do-Caso-de-Uso-Avaliar-Jogador]]
- [[UC06: Acompanhar Anúncio|Especificação-do-Caso-de-Acompanhar-Anúncio]]
- [[UC07: Atualizar Informações da transação|Especificação-do-Caso-de-Uso-Atualizar-Informações-da-Transação]]
- [[UC08: Editar Anúncio|Especificação-do-Caso-de-Uso-Editar-Anúncio]]
- [[UC09: Enviar Mensagem a Jogador|Especificação-do-Caso-de-Uso-Enviar-Mensagem-a-Jogador]]
- [[UC10: Fazer Cadastro no Sistema|Especificação-do-Caso-de-Uso-Fazer-Cadastro-no-Sistema]]