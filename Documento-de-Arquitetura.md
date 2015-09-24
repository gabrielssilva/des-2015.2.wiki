## Histórico de versão

|Data|Versão|Descrição|Autor|
|----|------|---------|-----|
|13/09/2015|1.0|Versão Inicial| Cristiano Costa|

#Coop
#Documento de Arquitetura de Software

#1 Introdução
##1.1 Finalidade
A finalidade desse documento é definir um modelo arquitetural para ser aplicado no projeto Coop. Esse documento oferece uma visão abrangente da arquitura projetada para o sistema, para isso são utilizadas diversas visões arquiteturais, a fim de representar os aspectos particulares do sistema. A documentação acerca da arquitetura possibilita uma maior facilidade na compreensão do sistema, beneficiando os desenvolvedores e a condução do projeto.

##1.2 Escopo
Através desse documento, serão detalhadas as principais características da arquitetura proposta para o desenvolvimento do software Coop. A principal função desse documento é facilitar a construção do sistema, ao fornecer uma visão geral do sistema e de sua arquitetura. Para a análise arquitetural, é necessário um conjunto de visões do sistema, cada uma delas representa características específicas do software a ser desenvolvido. Também é papel desse documento, orientar todo o pessoal técnico envolvido no desenvolvimento do projeto.

##1.3 Referências
Template rup Documento de Arquitetura

##1.4 Visão Geral
A organização do documento de arquitetura foi feito da seguinte maneira: Iniciamente, será exposta a Representação Arquitetural a ser adotada no projeto. Posteriormente, serão abordadas as Metas e Restrições da Arquitetura, seguida de visões arquiteturais consideradas importantes para o entendimento do sistema: Visão de casos de usos, Visão Lógica, Visão de processos,Visão de implementação, Visão de implantação e Qualidade.

#2 Representação da Arquitetura
O modelo arquitetural escolhido para o desenvolvimento do sistema foi o MVC, em nosso caso como será utilizado o framework Django, é chamado de MTV. Esse modelo é bastante utilizado quando o sistema a ser desenvolvido possui uma interface com o usuário. Nesse modelo, a arquitetura é dividida em camadas que interagem entre si, apesar de cada uma realizar o seu papel específico. As camadas do MTV são a Model, Templates, View. A camada Model consiste nos dados da aplicação, regras de negócios, lógica e funções. As Templates é a camada com a qual o usuário comum interage, ela é a camada de apresentação, o layout. A View está relacionada ao fluxo da aplicação, ela é um intermediário entre a Model e a Template. A arquitetura MTV é interessante pela reusabilidade de código, facilita o desenvolvimento em paralelo, reduz o esforço na manutenção, pois as alterações efetuadas não afetam as outras camadas do sistema.

#3 Metas e Restrições da Arquitetura
O projeto Coop tem como proposta e objetivo ser um sistema que possa ser utilizado como ferramenta para realização de troca e empréstimo de jogos digitais, independente de consoles, entre jogadores de uma mesma região.
* Arquitetura de software no Modelo-Template-View(MTV), padrão fundamental para separação entre dados (Model) e o layout (Template). Desta forma, as alteraçoes feitas no layout não afetam a manipulação dos dados, e estes podem ser reorganizados sem alterar o layout.
* Por ser uma aplicação web, o usuário terá acesso a mesma somente quando estiver na rede.
* Será desenvolvido na linguagem de programação Python e com o framework Django, Python 2.7 e Django 1.8.4;
* A aplicação deve utilizar um Banco de Dados do tipo relacional, MySQL;
* O sistema deve ser capaz de realizar tratamento de exceções

#4 Visão de Casos de Uso
A Visualização de Caso de Uso é uma entrada importante para a seleção do conjunto de cenários e/ou casos de uso que são o foco de uma iteração. Ela descreve o conjunto de cenários e/ou os casos de uso que representam alguma funcionalidade central e significativa. Também descreve o conjunto de cenários e/ou casos de uso que possuem cobertura arquitetural substancial (que exercita vários elementos de arquitetura) ou que enfatizam ou ilustram um determinado ponto complicado da arquitetura.
O caso de uso é iniciado pelo ator representado pelo Jogador.
O Coop tem como Caso de Uso base:

![Diagrama de Caso de Uso](https://github.com/gabrielssilva/des-2015.2/blob/master/dsw/imagens/Basic%20Use%20Case%20Diagram%20-%20Use%20Case.png)


##4.1 Realizações de Caso de Uso
O caso de uso ocorre quando um jogador deseja realizar um empréstimo ou troca de um jogo, para isso é necessário alguns passos para realização da transação, estes passos estão definidos nas Especificações de Caso de Uso.


#5 Visão Lógica
A descrição da visão lógica da arquitetura descreve as classes mais importantes, sua organização em pacotes e subsistemas de serviço, e a organização desses subsistemas em camadas. Descreve também as realizações de caso de uso mais importantes como, por exemplo, os aspectos dinâmicos da arquitetura. Os diagramas de classe podem ser incluídos para ilustrar os relacionamentos entre as classes, os subsistemas, os pacotes e as camadas arquiteturalmente significativas.
O sistema Coop será feito na estrutura MTV, e terá acesso por qualquer usuário com internet.

A visão lógica do Coop é composta por 3 pacotes principais:
* Model: representa a parte de sua aplicação que implementa a lógica do negócio. É responsável por obter os dados convertendo-os em conceitos significativos para sua aplicação, assim como, processar, validar, associar e qualquer outra tarefa relativa ao tratamento dos dados.
* Template : exibe uma representação dos dados modelados. Sendo separada do objeto Model, é responsável por usar as informações disponibilizadas para produzir qualquer interface de apresentação que o sistema possa necessitar.
* View: lida com as requisições dos usuários. É responsável por retornar uma resposta com a ajuda das camadas Model e Template

Também composto pela camada de Banco de Dados, onde irão persistir os dados cadastrados no sistema Coop.

![Visão Lógica da Arquitetura](https://github.com/gabrielssilva/des-2015.2/blob/master/dsw/imagens/mtv.png)