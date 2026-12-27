# Mapas

Há dois jeitos, e eles se somam:

- **Gerar** (só na conexão direta): os geradores do programa fazem o mapa inteiro, vilas, bairros, castelos, casas com móveis, masmorras, cavernas, muralhas, barcos, efeitos, clima e luz. É o melhor para quase tudo.
- **Descrever** (planta.json ou `montar_mapa`): você diz sala por sala. Serve para um lugar com planta exata, e com `"juntar": true` para pôr objetos, luzes e tokens num mapa gerado.

## Gerar, na conexão direta

1. `opcoes_mapa` diz o que cada gerador aceita. Leia o do que vai usar; `filtro` encurta as listas.
2. `gerar` com `"o_que": "mapa"` faz o terreno com povoado. Depois some o resto **em cima**, uma coisa de cada vez: cada `gerar` só acrescenta.
3. O lugar vai em `onde`: `x` e `y` são o **meio** da coisa; ou `perto_de` com `lado`. Sem nada, acha um lugar livre.
4. `o_que_ha` lista o que existe, com ids; com `nome`, as salas e as escolhas de uma coisa.
5. `mudar_no_mapa` refaz só aquela coisa com outros parâmetros, move, gira ou batiza. Refazer troca o que há dentro dela.
6. Não ficou bom? `voltar_geracao` e tente outra `semente`. Para tirar o que já estava no mapa, `pedir_para_apagar` com `"onde": "mapa"`.
7. Demorou? A resposta traz o número do trabalho: chame `andamento`.

Exemplos:

```json gerar
{"cena": "Vale Cinzento", "o_que": "mapa", "opcoes": {"relevo": "vale", "povoado": "vila"}}
{"cena": "Vale Cinzento", "o_que": "masmorra", "opcoes": {"tamanho": "medio", "nome": "Cripta"}, "onde": {"embaixo_de": "igreja"}}
{"cena": "Vale Cinzento", "o_que": "casa", "opcoes": {"tipo": "taverna", "nome": "Javali Manco"}, "onde": {"perto_de": "igreja", "lado": "leste"}}
{"cena": "Vale Cinzento", "o_que": "muralha", "opcoes": {"estilo": "palicada"}, "onde": {"em_volta_de": "Javali Manco"}}
{"cena": "Vale Cinzento", "o_que": "clima", "opcoes": {"clima": "chuva", "forca": 40}}
```

Confira com `ver_mapa`: `perto_de` aproxima, e `andar` -1 mostra porões e masmorras. Tokens, fichas e objetos escolhidos a dedo entram com `montar_mapa` e `"juntar": true`: em `objetos`, `luzes` e `tokens`, `"em"` é a construção e `"sala"` e `"andar"` o cômodo dela (sem `x` e `y`, vai no meio).

# Mapas em palavras simples (planta.json)

Você descreve salas, portas e objetos; o Atlas3D monta paredes, pisos, telhado e escadas. O arquivo é
`Atlas3D/Cenas/<nome>/planta.json`. Mudar esse arquivo monta o mapa de novo (o anterior fica guardado).

**Eixos:** `x` cresce para o leste (direita), `y` para o sul (baixo). Tudo em metros; com `"unidade": "casas"`, posições e tamanhos de salas contam casas da grade.
**Grade:** `grade_m` é 1 no Nauren e 1.5 no D&D. Use múltiplos da grade nas salas.

```json planta
{
  "nome": "Taverna do Javali",
  "grade_m": 1,
  "parede": "reboco claro",
  "parede_fora": "pedra cinza",
  "piso": "assoalho",
  "andares": [
    {
      "salas": [
        {"nome": "Salão", "x": 0, "y": 0, "largura": 10, "fundo": 8},
        {"nome": "Cozinha", "x": 10, "y": 0, "largura": 5, "fundo": 5, "piso": "lajota"}
      ],
      "portas": [
        {"sala": "Salão", "lado": "sul", "tipo": "porta dupla"},
        {"entre": ["Salão", "Cozinha"]}
      ],
      "janelas": [{"sala": "Salão", "lado": "norte", "em": 2.5}],
      "escadas": [{"de": [1, 7], "ate": [1, 2]}]
    },
    {"salas": [{"nome": "Quartos", "x": 0, "y": 0, "largura": 10, "fundo": 8}]}
  ],
  "telhado": true,
  "objetos": [
    {"asset": "mesa_taverna", "x": 5, "y": 4, "giro": 15},
    {"asset": "cama", "x": 8, "y": 2, "sala": "Quartos"}
  ],
  "luzes": [{"x": 5, "y": 1, "alcance": 9, "cor": "#ffad5c"}],
  "tokens": [{"nome": "Taverneiro", "ficha": "Taverneiro", "x": 7.5, "y": 1.5}]
}
```

## Campos

- **salas:** `nome`, `x`, `y` (canto noroeste), `largura` (leste-oeste), `fundo` (norte-sul). Sala redonda: `x`, `y` do centro e `raio`. Opcionais: `piso`, `parede`, `parede_fora`, `espessura`, `mureta: true` (guarda-corpo).
  Salas vizinhas dividem a parede quando a borda é exatamente a mesma (uma termina em x = 10, a outra começa em x = 10). Não sobreponha salas.
- **paredes** soltas: `{"pontos": [[0, 0], [5, 0], [5, 3]]}`.
- **portas, janelas, vaos:** o lugar é `"entre": ["Sala A", "Sala B"]`, ou `"sala"` e `"lado"` (norte, sul, leste, oeste), ou `"x"` e `"y"` em cima de uma parede. `"em"` = metros desde a ponta oeste ou norte da parede (sem ele, o meio). `"tipo"`: porta, porta dupla, portão, janela, vão, vão largo. `"aberta": true` começa aberta. Toda sala precisa de uma porta ou vão, senão ninguém entra.
- **escadas:** `de` (o pé) e `ate` (a chegada) no andar de baixo; ou caracol com `x`, `y`, `raio`. Conte uns 4 a 5 m de comprimento para subir 3 m. Precisa haver andar em cima, com uma sala por cima dela.
- **pilares:** `x`, `y`, `tamanho`, `redondo`.
- **altura** do andar: 3 m se não disser. **telhado:** `true` ou o nome de um material.
- **casas:** várias construções: `"casas": [{"nome": "Ferraria", "x": 20, "y": 5, "salas": [...], "portas": [...], "telhado": true}]`. Dentro de cada casa as posições contam a partir do canto dela.
- **terreno:** `{"x": -20, "y": -20, "largura": 60, "fundo": 60, "tipo": "plano" ou "acidentado", "relevo": 3, "chao": "grama", "terra" ou "pedra", "lagos": [{"x", "y", "largura", "fundo", "profundidade"}], "rios": [{"pontos": [[0, 0], [20, 5]], "largura": 4}]}`. Deixe plano onde houver casas.
- **objetos:** `asset` (um id de `objetos.txt`; nunca invente), `x`, `y` (o meio do objeto), `giro` em graus, `escala`, `altura` acima do chão, `sala` (para os andares de cima). Não ponha objeto na frente de porta.
- **luzes:** `x`, `y`, `altura` (2), `alcance` (9), `cor`, `forca` (2.2), `sala`. Uma a cada 6 a 9 m basta; muitas pesam em computador fraco.
- **tokens:** `nome`, `ficha` (o nome da ficha), `x`, `y`, `tamanho` em casas (sem ele, o da ficha), `sala`. Um por casa, longe das paredes.
- **juntar:** `true` soma ao mapa que já existe em vez de começar de novo (só na conexão direta).

## Materiais

`reboco claro`, `reboco ocre`, `reboco gasto`, `pedra clara`, `pedra cinza`, `pedra escura`, `pedra dourada`, `pedra com musgo`, `tijolo vermelho`, `tábua escura`, `tábua clara`, `tábua gasta`, `mogno`, `mármore`, `lajota`, `calçamento`, `assoalho`, `assoalho nobre`, `terra batida`, `telha de barro`, `telha de ardósia`, `telha com musgo`, `palha`

## Para ficar bom

- Salas de jogo pedem espaço: 6 por 6 m para uma luta pequena, 10 por 10 m ou mais para uma grande. Corredores de 2 m.
- Dê a cada sala um motivo e dois ou três objetos que contem isso.
- Ofereça mais de um caminho até o ponto principal, e lugares para se proteger.
- Depois de montar, olhe a planta desenhada (conexão direta: `ver_mapa`) e corrija.
