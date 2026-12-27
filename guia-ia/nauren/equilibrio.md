# Equilíbrio

Uma ficha equilibrada cansa o grupo sem ser injusta. O caminho é o mesmo em qualquer sistema:

1. **Defina o lugar dela na luta antes dos números:** nível, função, quantos são, contra que grupo.
2. **Parta dos números prontos.** Na conexão, `ficha_base` devolve o JSON com tudo no lugar, nos sistemas que têm contas no programa. Nos outros, copie do compêndio uma criatura do mesmo desafio e mude.
3. **Crie e leia a resposta.** `criar` e `mudar` dizem os números calculados, o que se espera deles e o que saiu da medida. Pela pasta, a mesma conta sai em `Atlas3D/IA/CONFERENCIA.md`, em "Equilíbrio do que é novo".
4. **Corrija até sobrar só o que é de propósito**, e diga ao mestre o que deixou fora da medida e por quê.

Três perguntas que valem mais que a conta:

- **Quantas rodadas dura?** Divida a Vida pelo dano que o grupo faz por rodada. De 3 a 5 é bom; mais de 7 cansa.
- **Quantos golpes derrubam um personagem?** Se um só derruba quem está com a Vida cheia, é demais. Golpe assim precisa ser anunciado e dar para evitar.
- **O jogador tem resposta?** Toda ameaça forte tem um jeito de escapar, quebrar ou atrapalhar, e a narração dá a pista.

## No Nauren

São as contas do Criador de Monstros do Nauren, versão 0.128.0. O programa as faz por você: use `ficha_base` e confira a resposta. As tabelas servem para entender e para trabalhar pela pasta.

### Criatura

| Nível | Valor Base | Estamina máxima | Teto do Poder | Teto da Defesa | Bônus da função |
|---|---|---|---|---|---|
| 1 a 5 | 3 | 7 | 6 | 13 | +1 |
| 6 a 10 | 4 | 9 | 8 | 14 | +2 |
| 11 a 15 | 5 | 12 | 10 | 15 | +2 |
| 16 a 18 | 6 | 14 | 12 | 16 | +3 |
| 19 a 20 | 10 | 16 | 13 | 20 | +3 |
| 21 a 25 | 11 a 12 | 17 | 14 | 20 | +4 |
| 26 a 30 | 12 a 14 | 18 | 15 | 20 | +4 |


- **Nível** vai de 1 a 30. Uma criatura faz luta parelha com um grupo de metade do nível dela: contra um grupo de nível 5, criaturas de nível 10. É a conta para o encontro inteiro: várias criaturas pedem nível menor. **XP** = metade do Nível × 100.
- **Pontos de atributo** = Valor Base × 5 + Nível. Nenhum atributo passa de Valor Base + Nível nem fica abaixo de 1. Depois a função ganha o bônus da tabela, que pode passar do teto.
- **Função** diz onde pôr os pontos: Atacante (Agilidade, Estamina, Força; bônus em Agilidade), Defensor (Força, Estamina, Agilidade; bônus em Força e Estamina), Suporte (Inteligência, Estamina, Destino; bônus em Inteligência e Destino).
- **Poder de Ataque** = (maior entre Força e Agilidade + Estamina) ÷ 2. **Poder de Magia** = (Inteligência + Estamina) ÷ 2. O teto da tabela ganha +1 no Poder da função. Se a conta passar, um item com o modificador negativo desce (é o "Ajustes do Criador" de `ficha_base`).
- **Defesa** = 10 + Valor Base, até o teto; +1 Defensor, +1 chefe.
- **Vida** = Categoria × (Vitalidade × (Nível + 2) + 25); Vitalidade = (Força + Estamina) ÷ 2. Chefe: × 1,5.
- **Estamina** é o quanto ela age por rodada. Chefe luta sozinho: ganha 1 a mais, e outro por Categoria acima da 1ª.
- **Pigmentos:** 2 ou mais, sempre. Não entram na conta do teto.

Atributos prontos (For/Agi/Est/Int/Des), Vida na Categoria 1:

| Nível | Atacante | Defensor | Suporte |
|---|---|---|---|
| 1 | 4/5/4/3/1, Vida 37, Defesa 13 | 5/4/5/3/1, Vida 40, Defesa 14 | 3/1/4/5/5, Vida 34, Defesa 13 |
| 3 | 4/7/4/3/1, Vida 45, Defesa 13 | 7/4/5/3/1, Vida 55, Defesa 14 | 3/1/4/7/5, Vida 40, Defesa 13 |
| 5 | 4/8/5/3/1, Vida 53, Defesa 13 | 8/4/6/3/1, Vida 74, Defesa 14 | 3/1/5/8/5, Vida 53, Defesa 13 |
| 8 | 5/12/9/3/1, Vida 95, Defesa 14 | 14/4/10/3/1, Vida 145, Defesa 15 | 4/2/7/12/7, Vida 75, Defesa 14 |
| 10 | 6/12/9/3/2, Vida 109, Defesa 14 | 14/4/11/3/2, Vida 169, Defesa 15 | 4/2/7/13/8, Vida 85, Defesa 14 |
| 12 | 7/16/10/3/3, Vida 137, Defesa 15 | 17/5/13/3/3, Vida 235, Defesa 16 | 5/3/9/15/9, Vida 123, Defesa 15 |
| 15 | 8/16/10/4/4, Vida 178, Defesa 15 | 17/6/14/4/3, Vida 280, Defesa 16 | 5/3/10/16/10, Vida 144, Defesa 15 |
| 20 | 14/21/16/9/8, Vida 355, Defesa 20 | 24/11/19/8/9, Vida 487, Defesa 21 | 10/9/14/22/19, Vida 289, Defesa 20 |
| 25 | 14/24/17/9/9, Vida 430, Defesa 20 | 26/12/21/9/9, Vida 646, Defesa 21 | 11/9/15/24/21, Vida 376, Defesa 20 |
| 30 | 15/25/18/10/9, Vida 537, Defesa 20 | 27/13/22/9/10, Vida 793, Defesa 21 | 12/10/16/26/22, Vida 473, Defesa 20 |


### Categoria, o tamanho da criatura

| Categoria | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Golpe principal, `@danoCat` | 1d6 | 2d8 | 3d10 | 4d12 |
| Área e golpe leve, `@meioCat` | 1d6 | 1d8 | 2d10 | 2d12 |
| Estamina a mais em cada ataque | 0 | 1 | 2 | 3 |
| Vida | × 1 | × 2 | × 3 | × 4 |
| Estresse máximo | 3 | 4 | 5 | 6 |
| Token | 1 x 1 | 2 x 2 | 3 x 3 | 4 x 4 |

A partir do nível 6, `@danoCat` ganha um dado a cada 5 níveis. Escreva `"custoEstaminaPorCategoria": true` na Ação e o custo a mais entra sozinho.

O **Estresse máximo** não se escreve em `stress`: é um item, como `ficha_base` faz. O jogo ignora `"stress": {"max": ...}`.

```json item
{"name": "Categoria 2", "type": "habilidade", "system": {"ativo": true, "descricao": "<p>Estresse máximo de 2 + Categoria.</p>", "modificadores": [{"campo": "estresse", "valor": "2"}]}}
```

### Custo de cada golpe

| Golpe | Dano | Custo |
|---|---|---|
| Principal | `@danoCat+@poderAtaque` | 1 Estamina |
| Mágico de perto | `@meioCat+@poderMagia` | 1 Estamina e 1 Mana |
| Área pequena (cone de 4 m, raio de 2 m) | `@meioCat+@poderMagia` | 2 Estamina e 2 Mana |
| Área grande, com usos | `@danoCat+@poderMagia` | 3 Estamina e 4 Mana, 1 ou 2 por cena |

Dano por rodada ≈ (média dos dados + Poder) × (Estamina ÷ custo). Condição junto do dano: baixe o dado para `@meioCat` ou limite os usos.

### Quantas habilidades

| Nível | 1-5 | 6-10 | 11-15 | 16-20 | 21-25 | 26-30 |
|---|---|---|---|---|---|---|
| Armas, magias e habilidades | 4 | 5 | 6 | 7 | 8 | 9 |
| Peculiaridades | 1 | 2 | 3 | 3 | 4 | 4 |

Chefe: mais uma, com **algo que age fora do turno dele** (aura ou reação) e **uma resposta às Condições do grupo** (nunca imunidade total). "Dar Prioridade", o item da Categoria e os ajustes não contam.

O compêndio tem mais de 500 habilidades de monstro prontas, com os dados já ligados à Categoria: `habilidades-de-monstro.txt` diz a família, a função e o nível mínimo de cada uma. Exemplos: "Bafo de Tinta" (área barata, nível 1), "Ira Contida" (reação de Atacante, 4), "Contragolpe de Casco" (reação de Defensor, 4), "Dor que Alimenta" (resposta a Condições, 3), "Abraço Ardente" (aura, 3). Peça pelo nome: `{"compendio": "Ira Contida", "type": "habilidade"}`.

### Bando

Vários lacaios que agem como um só: `ficha_base` com `bando: 4`. Cada um tem a Vida da conta dividida pelo número, sem os 25, e o golpe já vem com a fórmula que soma quem está perto. Bom para 3 a 6 lacaios fracos em volta de um chefe.

### Armas

| Arma | Dano, mais o Poder de Ataque | Estamina |
|---|---|---|
| Leve | 1d4 | 1 |
| Média; de Alcance (2 m); arco, besta e arma de fogo (9 m) | 1d6 | 1 |
| Pesada | 1d10 | 2 |
| Catalisador (6 m) | 1d4, com o Poder de Magia | 1 |

Ataque Pesado: 1 de Estamina a mais, e dobra os dados e o Poder. A arma mais forte do jogo, Prismática, tem 2d6 por 1 de Estamina: nada passa disso.

### Magias de personagem

| Do compêndio | Dano | Mana |
|---|---|---|
| Mísseis Mágicos | 1d4 + Poder | 1 |
| Espinho Gélido | 2d6 + Poder | 2 |
| Raio Dourado | 4d8 + Poder | 2 |
| Impacto Arcano | 4d10 | 4 |
| Estouro de Magma | 5d12 + Poder | 4 |
| Bola de Fogo, raio de 3 m | 8d8 | 6 |
| Explosão Púrpura, raio de 8 m | 10d10 | 8 |

De 2,5 a 9 de média por ponto de Mana. Quanto maior a área ou pior a condição, mais perto do começo da faixa.

### Itens especiais

Do mais fraco ao mais forte: Bronze, Prata, Ouro, Diamante, Prismático. Cabem 1 Pigmento no Bronze, 2 no Prata e 3 dos outros em diante. Compare com os do compêndio antes de criar: Amuleto de Bronze e Presa do Lobo (Bronze), Espada do Oceano e Amuleto de Jade (Prata), Amuleto de Ouro Puro (Ouro). Um poder que se liga ao golpe, por 1 de Estamina e 1 vez por cena, soma 1d6 no Bronze, 3d6 no Ouro e 5d6 no Prismático. Poções de Vida: 2d4+2, 4d4+4, 6d4+6, 8d4+8; de Mana: 1d4+1, 2d4+2, 3d4+3.

### Personagem de jogador

Nível 1: os valores 5, 4, 3, 3 e 2 nos cinco atributos, 2 Pigmentos e uma peculiaridade boa para cada fardo (até 3 pares). A **Classe** e a subida de nível se pedem em `"criador"`, que faz as contas todas: guia "personagem".
