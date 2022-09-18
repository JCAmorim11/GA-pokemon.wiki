Aqui vão ter links para coisas do meu tcc vulgo algoritmos genéticos aplicados a pokemon

Esse projeto é baseado na edição do jogo lançada em 2002 ([[Pokemon Ruby, Sapphire, Emerald](https://pokemon.fandom.com/wiki/Pok%C3%A9mon_Ruby_and_Sapphire_Version)](https://pokemon.fandom.com/wiki/Pok%C3%A9mon_Ruby_and_Sapphire_Version)) , conhecida como a terceira geração de pokemon.

#TCC# 

## PROJETO:

      **GitHub**:  [https://github.com/JCAmorim11/GA-pokemon](https://github.com/JCAmorim11/GA-pokemon)                     

      **API UTILIZADA:** [https://pokeapi.co/docs/v2](https://pokeapi.co/docs/v2)

      **Biblioteca de suporte**: [https://pokeapi.github.io/pokepy/](https://pokeapi.github.io/pokepy/)                    

      **Linguagem escolhida:** Python 3.9

[[Desafio Proposto](https://www.notion.so/Desafio-Proposto-ee033ed525604c5ca4985d855fdd2131)](https://www.notion.so/Desafio-Proposto-ee033ed525604c5ca4985d855fdd2131)

[[Cromossomo ](https://www.notion.so/Cromossomo-fcb5dc6c47d440e19ed0b5aca92119cf) ](https://www.notion.so/Cromossomo-fcb5dc6c47d440e19ed0b5aca92119cf)

[[Tipos pokemon ](https://www.notion.so/Tipos-pokemon-90cc6afac12349c9bab60c53fe73dd81)](https://www.notion.so/Tipos-pokemon-90cc6afac12349c9bab60c53fe73dd81)

[[Moves](https://www.notion.so/Moves-4f0e7fd0c3644c59920425ef250480ac)](https://www.notion.so/Moves-4f0e7fd0c3644c59920425ef250480ac)

[[Monografia até o momento](https://www.notion.so/Monografia-at-o-momento-02d6a669a49e45f680e93e8feeaa0cb7)](https://www.notion.so/Monografia-at-o-momento-02d6a669a49e45f680e93e8feeaa0cb7)

[[PokeAPI](https://www.notion.so/PokeAPI-0034b727fb784815bf1591080e85f529)](https://www.notion.so/PokeAPI-0034b727fb784815bf1591080e85f529)

[[Livros Referências](https://www.notion.so/Livros-Refer-ncias-8ec717bad8f543da8c5aa58018bfa096)](https://www.notion.so/Livros-Refer-ncias-8ec717bad8f543da8c5aa58018bfa096)

[[SCRUM](https://www.notion.so/SCRUM-cc2941d8aa424cff80f77aff11b66b64)](https://www.notion.so/SCRUM-cc2941d8aa424cff80f77aff11b66b64)

[[Fitness](https://www.notion.so/Fitness-b993eed0c4f24ec8bbe2d343fa408e31)](https://www.notion.so/Fitness-b993eed0c4f24ec8bbe2d343fa408e31)

### O que tem que ser programado?

Camada 1:

- Pegar um pokemon da API (na real 6 aleatorios)
- Selecionar 4 ataques da movelist,hm,dm deles. (24 moves no total)
- Status vai ser contando num nível fixo (talvez maximo do pokemon (100))
- Setar 4 moves para ambos (podendo ser movelist ou HM)
- Setar HP, PP, e atributos

Camada 1.1:

- Tornar batalhas possiveis
- Significa conseguir pegar dois pokemons aleatorios da API
- Programar quanto dano cada ataque vai fazer(parte dificil kkkkk)
- Fazer que os moves de controle funcionem corretamente(inferno parte 2)
    - CC: SLEEP,POISON,DIMINUIR VELOCIDADE,
- Colocar em cheque vantagens de tipo ver tabela: [https://pokemondb.net/type/old](https://pokemondb.net/type/old)
- Fazer que o hp siga a regra 0%≤HP≤100%
- Deve levar em contas atributos, (poder,defesa,velocidade,spattack,spdef)

Camada 2:

- Gerar os lideres de ginasio com os atributos e movesets iguais ao do jogo.
- Time pego pela API consiga lutar os times, segundo as regras do jogo.

Camada 3: 

- O AG deve pegar as infos dos pokemons usados na batalha
- *(Ainda para decidir como ele vai selecionar categorizar as infos)*
- Novo request de time para API deve ser feito, seguindo a instruçao do AG

Em termos de AG:

- **Individuo**: Time de 6 pokechatos
- **População:** Todos os pokemons disponiveis na pokedex do RUBY/SAPHIRE/EMERALD
- Chromossomo: Pokechato individual com seus atributos e moveset.
- Espaço de solução: time de pokechatos
- Prole: Time de pokechatos vindo derivado do time anterior, tendo aributos, moveset, e tipo parecidos com o do time anterior.
- Nível de Adaptabilidade:  Quantas batalhas cada pokemon conseguiu vencer, media geral do time.
- O problema é, que o time é um individuo, mas um existe variabilidade dentro do proprio pokemon. Os status estão travados, por todos serem contados como nível 100, mas os ataques ainda podem variar

### Fazer no momento:

- [ ]  Iniciar a programação

- A pokepy é uma "interface python" da pokeAPI
- A pokeAPI usa JSON
- apartir de comandos a biblioteca pokepy permite manipular o JSON de forma mais simples

[Troca de Emails](https://www.notion.so/Troca-de-Emails-cd42eaa050044d95b72d47b41d19f0c4)](https://www.notion.so/Troca-de-Emails-cd42eaa050044d95b72d47b41d19f0c4)