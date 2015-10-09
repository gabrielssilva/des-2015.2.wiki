## Histórico de versão

|Data|Versão|Descrição|Autor|
|----|------|---------|-----|
|13/09/2015|1.0|Versão Inicial| Cristiano Costa|
|07/10/2015|1.1|Refinamento do Documento|Gabriel Silva|
|07/10/2015|1.2|Adicionando Visão Lógica|Gabriel Silva|
|08/10/2015|2.0|Adicionando diagramas|Gabriel Silva|

#Coop
#Documento de Arquitetura de Software

#1 Introdução
##1.1 Finalidade

A finalidade desse documento é definir um modelo arquitetural para ser aplicado no projeto Coop. Esse documento define a arquitetura do sistema fazendo uso de diversas visões arquiteturais, representado os seus aspectos particulares. 

O conteúdo do presente documento facilita a compreensão da estrutura do sistema, orientando os desenvolvedores durante o processo de construção.

##1.2 Escopo

Neste documento serão apresentadas e detalhadas as principais características da arquitetura proposta para o desenvolvimento do software Coop, fornecendo uma visão geral do sistema e de sua arquitetura. A análise arquitetural será realizada através de um conjunto de visões do sistema. Cada uma destas representa características específicas do software a ser desenvolvido. 

Além de uma visão geral da arquitetura, serão apresentadas suas metas, restrições, e visões intermediárias, que abordam diferentes pontos da estrutura proposta. 

##1.3 Referências
Template rup Documento de Arquitetura

##1.4 Visão Geral

Inicialmente, será exposta a Representação Arquitetural adotada. Posteriormente, serão abordadas as Metas e Restrições da Arquitetura, seguida de visões arquiteturais consideradas importantes para o entendimento do sistema: Visão de casos de usos, Visão Lógica, Visão de implantação, e Visão de implementação.


#2 Representação da Arquitetura

O sistema faz uso do Framework Django, que faz uso do padrão MVC. No entanto, tal plataforma possui uma interpretação singular em relação à organização de camadas. O indicado [ref] é considerar que a própria plataforma faz o papel da camada de controle, enquanto a camada de Modelo e de Visão devem ser adaptadas e reinterpretadas conforme o necessário. Por este motivo, ainda que o Django implemente o MVC, considera-se que o padrão de camadas externalizado pela plataforma é o MTV (_Model_, _Template_ e _View_).

A função da camada de modelo é equivalente à tradicional, consistindo na representação do modelo e regras de negócio. As camadas Visão e _Template_ juntas cumprem o papel da Visão tradicional, respondendo às questões "O que será visto?" e "O que será Visto", respectivamente.

A utilização de uma arquitetura em camadas é interessante por proporcionar uma clara separação de responsabilidades no código, proporcionando reusabilidade, e reduzindo o esforço de manutenção.


#3 Metas e Restrições da Arquitetura

O projeto Coop tem como objetivo proporcionar a realização de trocas e empréstimos de jogos digitais de quaisquer plataformas entre jogadores de uma mesma região.

* Utilização do padrão em camadas MTV.
* Utilização do Framework Django, versão 1.8.4.
* Utilização de um Banco de Dados do tipo relacional (SQLite);
* Realização de tratamento de exceções


#4 Visão de Casos de Uso

A Visão de Caso de Uso descreve o conjunto de casos de uso que representam alguma funcionalidade central ou significativa, do ponto de vista da arquitetura. Tais casos de uso cobrem pontos fundamentais da arquitetura do projeto, e devem ser bem compreendidos para benefício do processo de desenho.

![Diagrama de Caso de Uso](https://github.com/gabrielssilva/des-2015.2/blob/master/dsw/imagens/coop1.png)

##4.1 Realizações de Caso de Uso
##4.1.1 Criar Anúncio

Este caso de uso representa o conjunto de funcionalidades que envolve criação ou modificação de elementos. Há uma expressiva relação com todas as camadas apresentadas na Representação da Arquitetura: exibição de informações, manipulação de classes do domínio, e utilização do arcabouço providenciado pelo Django. Além disto, existe a dependência de um mecanismo de dependência, que deve aparecer funcionando em conjunto à camada de Modelo.

###4.1.2 Fazer Login

Este caso de uso envolve uma utilização bastante específica do framework Django, e de seus módulos de autenticação. Apesar de existir certa dependência com a camada de modelo na obtenção dos jogadores registrados, o ponto de interesse é a integração das camadas de Visão e Template, com a funcionalidade proveniente da Controle.


#5 Visão Lógica

Devem ser definidos pacotes para cada uma das camadas do padrão MTV, além camadas adicionais para garantir a modularidade do código. O Diagrama de Classes representa todas os módulos definidos, e os relacionamentos utilizados até então.

![Diagrama de Classes](https://github.com/gabrielssilva/des-2015.2/blob/master/dsw/imagens/classes/classes.png)

##5.1 Model

A camada de Modelo, por representar as entidades do domínio, será referenciada por mais de uma camada. Uma consideração adicional é que, desde que o Django como _framework_ representa a camada de Controle, é de esperar que a Modelo do MTV contenha um pouco de lógica (questões como validação, por exemplo), o que não acontece na visão tradicional do MVC.

Parte de tal código existente na Modelo será na aplicação dos padrões GRASP Criador e Especialista, que ocorrerá em todos os casos de Agregação e Composição. Nestes casos, o "todo" será responsável por criar e recuperar as instâncias das "partes".

![Diagrama de Classes](https://github.com/gabrielssilva/des-2015.2/blob/master/dsw/imagens/classes/model.png)
##5.2 View

A Camada de Visão, que além de definir "O que será visto?" (trabalhando em conjunto com a camada de Template), define as ações para cada uma das rotas da aplicação. Pode ser considerada como um ponto de entrada de toda interação com o sistema, e fará comunicação com a camada _Manager_, acessando indiretamente a camada de Modelo.

![Diagrama de Classes](https://github.com/gabrielssilva/des-2015.2/blob/master/dsw/imagens/classes/view.png)

##5.3 Forms

A camada de Forms não faz parte do MTV, mas é uma forma de agrupar todas as classes usadas para descrever os formulários utilizados na aplicação. Se comunica diretamente com a modelo, de forma a mapear os atributos das entidades, e com a View, para refletir o mesmo mapeamento na camada de Template.

![Diagrama de Classes](https://github.com/gabrielssilva/des-2015.2/blob/master/dsw/imagens/classes/forms.png)

##5.4 Manager

A camada de Manager será constituída pelas classes que sobrescrevem os _managers_ padrão para cada uma das entidades da modelo que será manipulada diretamente. Tais _managers_ são responsáveis, em suma, pela comunicação com a camada de persistência, permitindo a personalização dos métodos de criação e recuperação.

A camada inteira será um mecanismo de Indireção na comunicação da camada _View_ com a camada _Model_. Evitando a comunicação direta, esta camada pode se posicionar como intermediária entre a Controle a Modelo, fazendo um paralelo com o MVC tradicional.

![Diagrama de Classes](https://github.com/gabrielssilva/des-2015.2/blob/master/dsw/imagens/classes/manager.png)

##5.5 Template

Apesar do Template ser uma das camadas propostas pelo padrão MTV, tal módulo é constituído apenas pelas páginas HTML que serão pré-processadas pelo servidor e exibidas ao usuário. Visto que é uma camada de exibição que responde apenas à questão "Como será visto?", deve entrar em contato direto apenas com a camada _View_


#6 Visão de Implantação

O Coop é uma aplicação web, portanto depende de uma instância válida de um servidor web, e do SQLite. Não existem restrições fortes em relação ao ambiente, desde que as demais dependências estejam instaladas e configuradas corretamente.

#7 Visão de Implementação

Como dito, deverá ser utilizada um padrão de arquitetura em camadas, especificamente o MTV.

![Visão Lógica da Arquitetura](https://github.com/gabrielssilva/des-2015.2/blob/master/dsw/imagens/mtv.png)

##7.1 Modelo

Se trata da camada da aplicação que representa as entidades do domínio e as regras de negócio. Especificamente no Django, é a camada que tem comunicação direta com os mecanismos de persistência.

##7.2 Template

Define como as informações provenientes da camada de modelo serão representadas. É o ponto mais externo da aplicação, representando a interface do usuário.

##7.3 Visão

Define quais serão as informações da camada de Modelo que serão exibidas na camada de Template. Juntamente com esta última, representa a camada de Visão tradicional do modelo MVC. Neste caso, é apenas um intermediário entre a representação do domínio, e a definição do modelo de apresentação.