# Quadros

Um quadro é uma tela de cartões ligados por linhas: a trama, as pistas de um mistério, quem conhece quem. Só o mestre vê.

## Quadro da campanha

Na conexão direta, `escrever_quadro` com `"campanha": "Nome da campanha"` monta sozinho o quadro a partir das propriedades das notas (missões, `requer`, `libera`, locais, envolvidos). Chamar de novo só acrescenta o que falta, sem mover o que o mestre arrumou. É o melhor começo: escreva bem as notas e o quadro sai pronto.

## Um quadro do seu jeito, na conexão direta

```json quadro
{"nome": "Quem matou o faroleiro", "cartoes": [
  {"id": "crime", "texto": "## O crime\nO faroleiro sumiu na noite da tempestade.", "x": 0, "y": 0, "cor": "vermelho"},
  {"id": "viuva", "nota": "Marta", "x": -320, "y": 260},
  {"id": "socio", "nota": "Ulisses", "x": 320, "y": 260},
  {"id": "grupo", "moldura": "Suspeitos", "x": -360, "y": 190, "largura": 960, "altura": 300, "cor": "azul"}],
 "linhas": [{"de": "crime", "para": "viuva", "texto": "herdou o farol"}, {"de": "crime", "para": "socio", "texto": "devia dinheiro", "estilo": "tracejada"}]}
```

- Cada cartão é um de três: `texto` (Markdown), `nota` (o título de uma nota do mundo) ou `moldura` (um título em volta de outros cartões).
- `x`, `y` são o canto de cima à esquerda; x cresce para a direita, y para baixo. `largura` e `altura` podem faltar (260 por 160). Deixe uns 60 de vão entre cartões. Sem `x` e `y`, o programa os põe em fileiras.
- `cor`: `vermelho`, `laranja`, `amarelo`, `verde`, `azul`, `roxo` ou `#rrggbb`. `estilo` da linha: `tracejada` ou `pontilhada`; `"grossa": true` destaca.
- Quadro que já existe: os cartões com o mesmo `id` mudam e os outros ficam. Para tirar um cartão, peça ao mestre.

## Pela pasta

Um arquivo `Quadros/<nome>.canvas`, no formato JSON Canvas, o mesmo do Obsidian:

```json canvas
{"nodes": [
  {"id": "a1", "type": "text", "text": "## O crime", "x": 0, "y": 0, "width": 260, "height": 160, "color": "1"},
  {"id": "a2", "type": "file", "file": "Marta.md", "x": -320, "y": 260, "width": 260, "height": 160},
  {"id": "a3", "type": "group", "label": "Suspeitos", "x": -360, "y": 190, "width": 340, "height": 300, "color": "5"}],
 "edges": [{"id": "l1", "fromNode": "a1", "toNode": "a2", "label": "herdou o farol", "atlas": {"estilo": "tracejada"}}]}
```

`color` vai de `"1"` a `"6"` (vermelho, laranja, amarelo, verde, azul, roxo) ou `#rrggbb`. Molduras vêm antes dos outros na lista, para ficarem atrás.
