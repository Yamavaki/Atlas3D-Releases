# Luz, visão, aura e tamanho (qualquer sistema)

Estes campos valem igual em todos os sistemas. Quase todos ficam em `flags.atlas3d`, ao lado de `system`.

## Luz e visão que um item dá

Uma tocha, um lampião ou uma magia de luz ilumina o mapa em volta de quem a leva. Fica em `system.luzVisao` do item:

```json item
{"name":"Tocha do Vigia","type":"arma","system":{"luzVisao":{"luz":{"ativa":true,"quando":"equipado","acesa":true,"bright":4,"dim":8,"color":"#ff9c3a","animation":{"type":"torch"}},"visao":{"ativa":true,"quando":"equipado","sentidos":[{"id":"escuro","alcance_m":9}]}}}}
```

- `bright` é a luz clara e `dim` é até onde vai a penumbra, em metros a partir do meio do token. `color` em `#rrggbb`. `angle` menor que 360 faz um facho.
- `quando`: `"equipado"`, `"ativo"` ou `"sempre"` (basta estar na ficha). `acesa`: a chama. `"negative": true` espalha escuridão.
- `animation.type`: `""` (Nenhuma), `"torch"` (Tocha), `"vela"` (Vela), `"chama"` (Fogo forte), `"falhando"` (Falhando), `"pulse"` (Pulsar), `"ghost"` (Fantasma).
- Medidas prontas (clara / penumbra): Tocha 4 / 8, Tocha forte 6 / 12, Vela 1.5 / 3, Lampião 4.5 / 13.5, Lanterna 9 / 18, Lanterna de foco 18 / 36, Luz mágica 6 / 12, Luz do dia 18 / 36, Escuridão 4.5 / 4.5.
- `visao.sentidos`: lista de `{"id", "alcance_m"}`. Os ids: `"escuro"` (Visão no escuro), `"cegas"` (Percepção às cegas), `"sismico"` (Sentido sísmico), `"verdadeira"` (Visão verdadeira), `"invisivel"` (Ver invisível).

## Aura de um item

```json item
{"name": "Presença Gélida", "type": "habilidade", "flags": {"atlas3d": {"aura": {"ligada": true, "metros": 3, "cor": "#7fc8ff"}}}}
```

É só o desenho em volta do token, para todos verem quem está dentro. Ela não aplica nada.

## Tamanho do token

`"flags": {"atlas3d": {"tamanho": 3}}` na ficha: os tokens novos dela ocupam 3 por 3 casas (de 1 a 20). Sem isso, vale o que o sistema diz.

A imagem, a moldura e a altura do token, os efeitos das Ações e a arma que aparece no golpe estão em "ficha-completa".

## Modificações de um item

Botões que a pessoa liga e desliga antes de usar o item ("Golpe pesado", "Bala de prata"):

```json item
{"name": "Machado", "type": "arma", "flags": {"atlas3d": {"modificacoes": {"pesado": {"nome": "Golpe pesado", "ligada": false, "vale": "", "muda": [{"campo": "dano", "valor": "+1d6"}, {"campo": "ataque", "valor": "-2"}]}}}}}
```

- `vale`: `""` (Somente este item), `"armas"` (Todas as armas), `"magias"` (Todas as magias), `"habilidades"` (Todas as habilidades), `"tudo"` (Tudo).
- `campo`: `"dano"` (Dano, ex.: +1d6), `"ataque"` (Ataque, ex.: +2), `"modo"` (Facilidade, ex.: +1), `"critico"` (Crítico a partir de, ex.: -1), `"cura"` (Cura, ex.: +1d4), `"alcance"` (Alcance (m), ex.: +2), `"area"` (Área (m), ex.: +1), `"alvos"` (Alvos, ex.: +1), `"estamina"` (Gasto de Estamina, ex.: -1), `"mana"` (Gasto de Mana, ex.: -1), `"condicao"` (Condição no alvo).
- `valor`: `"+1d6"`, `"-1"` ou `"=3"` (troca o número).
