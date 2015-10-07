## Histórico de versão

|Data|Versão|Descrição|Autor|
|----|------|---------|-----|
|05/09/2015|1.0|Versão Inicial|Gabriel Silva|
|29/09/2015|1.1|Refinamento|Ana Carolina|

## Introdução
### Finalidade
Este documento tem como finalidade definir a terminologia do domínio do projeto. Sua intenção não é de definir um glossário, mas de descrever os termos usados no contexto de trabalho, esclarecendo como o negócio funciona.

### Escopo
As regras de negócio descritas neste documento dizem respeito ao sistema de troca e empréstimo de jogos.

### Visão Geral
No restante deste documento são definidas as regras de negócio, em ordem alfabética, e organizadas em grupos de regras quando necessário.

## Definições
### **RN01 - Empréstimo de Jogos**
Usuários interessados podem anunciar os próprios jogos para empréstimo. Outros jogadores solicitarão o empréstimo, e uma data de retorno deve ser definida. Ao fim deste período, o jogador deve retornar o jogo ao dono original, ou definir uma nova data de retorno com acordo prévio.

### **RN02 - Troca de Jogos**
A transação de troca de jogos é reflexiva, ou seja, deve ocorrer entre dois usuários interessados em trocar um ou vários dos seus respectivos jogos. Ao realizar a troca, existem duas possibilidades.

* **Troca Permanente:** Os jogadores trocam permanentemente seus jogos, sem a definição de uma data de retorno.

* **Troca Temporária:** Uma data de retorno para os jogos deve ser definida. Ao fim deste período, a troca deve ser desfeita, ou o tempo deve ser expandido com acordo prévio. Esse será o empréstimo de jogo.

### **RN03 - Buscar Game**
O jogador poderá fazer a busca por um game, estando cadastrado ou não. Porém ele só poderá solicitar troca ou empréstimo se estiver cadastrado. Ou seja, o visitante só poderá visualizar as informações sobre o jogo.

### RN04 - Registro do Jogador

O cadastro consistirá no jogador fornecer seus dados, para facilitar a interação com outros jogadores e a troca e empréstimo de games.
Abaixo serão descritos os dados necessários para o cadastro.

|Dado|Descrição|
|----|---------|
|nome|**tipo:** CharField, **tamanho máximo:** 100 caracteres|
|email|**tipo:** EmailField|
|senha|**tipo:** CharField, **tamanho máximo:** 50 caracteres|
|telefone|**tipo:** PhoneNumberField|

### RN05 - Criar Anúncio

Descrição do game que será anunciado. Os dados serão:

|Dado|Descrição|
|----|---------|
|user_id|**tipo:** ForeignKey|
|name|**tipo:** CharField, **tamanho máximo:** 100 caracteres|
|console|**tipo:** CharField, **tamanho máximo:** 20 caracteres|
|gender|**tipo:** CharField, **tamanho máximo:** 10 caracteres|
|language|**tipo:** CharField, **tamanho máximo:** 10 caracteres|
|desc_state|**tipo:** TextField|
