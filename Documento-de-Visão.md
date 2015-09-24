#Histórico da Revisão

|Data|Versão|Descrição|Autor|
|----|------|---------|-----|
|24/08/2015|1.0|Adição de Template e conteúdo|Ana Carolina|
|01/09/2015|1.1|Adição de conteúdo|Gabriel Silva| 
|02/09/2015|1.2|Adição de recursos do produto|Ana Carolina|
|02/09/2015|1.3|Adição de recursos do produto|Gabriel Silva|
|23/09/2015|1.4|Refinamento|Ana Carolina|


# Introdução
Este documento visa coletar, analisar e definir necessidades e recursos de nível superior do Site Coop. Ele se concentra nos recursos necessários aos envolvidos e aos usuários-alvo e nas razões que levam a essas necessidades.

## Referências
Template rup Documento de visão

# Posicionamento
## Descrição do Problema
|       |      |
|-------|------|
|O problema de| Ter um jogo já zerado, e talvez não mais desejado, e não ter uma forma de emprestar ou trocar com outra pessoa interessado no mesmo|
|afeta|Pessoas que possuem jogos eletrônicos de modo geral|
|cujo impacto é|a dificuldade em encontrar outros jogadores para efetuar trocas e empréstimos.|
|Uma boa solução seria|Uma aplicação web onde o usuário possa anunciar seus jogos, facilitando a troca, empréstimo, e interação entre jogadores.|

## Sentença de Posição do Produto
|       |      |
|-------|------|
|Para|pessoas que possuem jogos eletrônicos|
|que|não possuem acesso a uma ferramenta que ajude na catalogação, troca ou empréstimo de jogos|
|o sistema de anúncio de jogos|é uma aplicação web|
|que|oferece uma forma fácil de interagir com os interessados em trocar e emprestar jogos.|
|Ao contrário de|emprestar e trocar apenas com pessoas conhecidas e próximas|
|nosso produto|centraliza ofertas de trocas empréstimos, sendo uma forma de interação com outras pessoas de interesses semelhantes.|

# Descrições dos Envolvidos e dos Usuários
## Resumo dos Envolvidos

|Nome|Descrição|Responsabilidades|
|---|---|---|
|Ana Carolina, Cristiano, Gabriel|Equipe que irá desenvolver o projeto, desde de a parte de gestão, requisitos, até o desenvolvimento.|Analista de sistema, desenvolvedores, gerente de projeto.|

## Resumo dos Usuários

|Nome|Descrição|Responsabilidades|
|---|---|---|
|Usuário|O usuário será aquele que entrará no site, para possivelmente pegar emprestado ou trocar um jogo seu com outro usuário, ou criar um novo anúncio|Criar anúncios, Solicitar trocas ou empréstimos|
 
## Principais Necessidades dos Usuários ou dos Envolvidos

|Necessidade|Prioridade|Preocupações|Solução Atual|Soluções Propostas|
|---|---|---|---|---|
|Ter uma rede social onde se possa troca e emprestar jogos.|Alta|É difícil encontrar outros jogadores para realizar trocas e empréstimos|Procurar por empréstimos em outras redes sociais ou sites de anúncio|Criação do site para que intermedeie interessados em trocar e emprestar seus jogos.|
|Acompanhar o estado de jogos emprestados|Alta|Eventualmente, o jogador esquece ou perde o curso dos jogos que emprestou|Usar lembretes e calendários|Oferecer um mecanismo para acompanhar os jogos emprestados, fazendo uso das informações envolvidas na transação|


## Alternativas e Concorrência

Com a ausência de uma plataforma para centralizar oportunidades de troca e empréstimo de jogos, os usuários procuram e criam anúncios em outras redes sociais, ou em sites de vendas. Apesar de conseguir atingir um grande número de usuários, a utilização de sistemas que não foram criados com este propóstio cria um problema de descentralização de anúncios, fazendo com que os usuários percorram diversos sites para encontrar as informações desejadas.

# Visão Geral do Produto

O sistema Coop propõe uma rede social que sirva de intermédio entre jogadores que querem trocar ou emprestar jogos. O sistema envolve a criação e visualização de anúncios, a existência de perfis de usuário, avaliações, e acompanhamento de transações.

## Perspectiva do Produto

O sistema é auto-suficiente, e funcionará independentemente de qualquer outro sistema. Não existe interações externas ou interfaces necessárias para serem indicadas.

# Recursos do Produto
Abaixo estão listadas algumas características , bem alto nível, que o sistema deverá ter e também sua prioridade para ser desenvolvida.

|Funcionalidade|Descrição|Prioridade|
|---|---|---|
|Fazer cadastro no sistema|O sistema deverá permitir cadastro, alteração e exclusão do usuário.|Alta|
|Logar no sistema|O usuário poderá logar no sistema, inserindo seu nome de usuário e senha.|Alta|
|Manter game|O sistema irá permitir que o usuário insira, exclua ou altere um game seu, que ele queira trocar ou emprestar.|Alta|
|Buscar game|O usuário poderá pesquisar por um game, por nome ou gênero.|Alta|
|**Solicitar Empréstimo de game**|O usuário poderá solicitar o empréstimo de um jogo anunciado por outro jogador.|Alta|
|**Solicitar Troca de game**|O usuário poderá solicitar a troca de um jogo anunciado, relacionando com um de seus jogos disponíveis.|Alta|
|**Acompanhar transação**|Os usuários envolvidos em uma transação (troca ou empréstimo) poderão consultar ou alterar as informações, como por exemplo a data de devolução|Alta|
|Enviar mensagens|O sistema deverá possibilitar a comunicação entre usuários através de mensagens.|Média|
|Avaliar Usuário|O sistema deverá permitir que os usuários possam se avaliar, quanto a reputação.|Média|

# Outros Requisitos do Produto

Abaixo estão listados alguns requisitos não funcionais do sistema. Eles serão mais detalhados na Especificação Suplementar.

|Requisito|Recurso|
|---|---|
|RNF01|O sistema será acessado pela internet.|
|RNF02|O sistema deve ser compatíveis com os navegadores Google Chrome (> 45.0.0) e Mozilla Firefox (> 40.0.0)|