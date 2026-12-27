# Como criar neste mundo (guia para uma IA)

Este mundo é do Atlas3D, uma mesa virtual de RPG. Tudo nele é arquivo de texto. Escreva em português do Brasil, com acentos.

## Regras

1. **Leia antes de escrever.** Veja o que já existe (campanha, facções, personagens) e use os mesmos nomes. Ligue as notas entre si com `[[Nome da nota]]`.
2. **Tudo o que você cria chega escondido dos jogadores.** O mestre libera. Não mexa em `ownership`, `acesso` nem `liberada`: o programa desfaz.
3. **Não apague nada.** Se algo deveria sair, diga ao mestre (na conexão direta há a ferramenta de pedir).
4. **Confira o resultado.** O programa diz o que está errado; corrija até não haver erro.
5. **Prefira o compêndio.** Em vez de copiar uma magia ou condição que já existe, peça-a pelo nome.
6. **Ficha que vai lutar segue "ficha-completa":** números, regras, imagem, token e efeitos, nesta ordem, e a lista de conferência no fim.
7. Segredos do mestre vão num bloco `> [!segredo] Título`, uma linha com `>` por parágrafo. Os jogadores nunca o veem.

## Antes de criar um tipo de coisa, leia o guia dela

| Assunto | O que ensina |
|---|---|
| `notas` | campanhas, missões, personagens, lugares e pistas em Markdown |
| `mapas` | gerar mapas, ou descrevê-los em palavras simples |
| `fichas` | fichas e itens do sistema deste mundo |
| `quadros` | telas de cartões ligados: tramas, pistas e campanhas |
| `marcas` | luz, visão, aura, tamanho do token e modificações dos itens, em qualquer sistema |
| `ficha-completa` | o passo a passo de uma ficha inteira: números, imagem, token, efeitos, sons e regras automáticas |
| `equilibrio` | as contas para a criatura, o item e o encontro ficarem na medida |
| `personagem` | criar personagem de jogador com classe, e subir de nível |
| `automacao` | o que a mesa faz sozinha e como escrever para isso funcionar |
| `outro-sistema` | trazer as regras de qualquer outro RPG |

## Dois caminhos

- **Pasta:** você cria e edita os arquivos descritos abaixo. Com o mundo aberto, cada arquivo entra em poucos segundos, e o resultado da conferência fica em `Atlas3D/IA/CONFERENCIA.md`. Leia esse arquivo depois de escrever.
- **Conexão direta:** você usa as ferramentas do Atlas3D (criar, mudar, partir de uma ficha equilibrada, montar o token com a imagem, escrever nota, gerar e mudar mapas, ver o mapa). Só por ela dá para usar os geradores do programa e o recorte das imagens. Cada resposta já diz o que está errado.

## O que há na pasta

| O quê | Onde | Formato |
|---|---|---|
| Notas | `Campanhas/`, `Missões/`, `Personagens/`, `Criaturas/`, `Locais/`, `Facções/`, `Itens/`, `Sessões/`, `Relógios/`, `Pistas/`, `Escritos/` | Markdown, ver `notas.md` |
| Fichas (personagens, NPCs, monstros) | `Atlas3D/Fichas/<nome>.json` | JSON do Foundry VTT, um por arquivo, ver o guia do sistema |
| Itens soltos | `Atlas3D/Itens/<nome>.json` | igual |
| Imagens | `Imagens/` | PNG, JPG ou WebP; no `img` da ficha, `"Imagens/nome.png"` |
| Quadros | `Quadros/<nome>.canvas` | cartões ligados, ver `quadros.md` |
| Mapas | `Atlas3D/Cenas/<nome>/planta.json` | descrição simples do mapa, ver `mapas.md` |

Não escreva em `Atlas3D/mundo.json`, `Atlas3D/.interno/`, `Atlas3D/Conflitos/`, `cena.json`, `mapa.json` nem `partida.json`.

`_id` pode faltar: o programa põe. Ao mudar um arquivo que já tem `_id`, deixe-o como está.

## Fichas pelo compêndio

Qualquer ficha ou item pode ser só um pedido ao compêndio; o que vier ao lado vale por cima:

```json item
{"compendio": "Envenenamento", "type": "condicao"}
```

Os nomes que existem estão em `compendio.txt` (procure dentro dele; não leia inteiro).

## Ícones

`"img"` das fichas e itens é `"icones/<id>.webp"`, com um id de `icones.txt` (procure por palavra). Nunca invente um id. Sem ícone que sirva, deixe `"img": ""`.

## Uma campanha curta, na ordem

1. A nota da campanha em `Campanhas/`.
2. Os lugares, as facções e os personagens, ligados entre si.
3. As missões em `Missões/`, com `campanha:`, `local:`, `envolvidos:` e, entre elas, `requer:` ou `libera:`.
4. As fichas de quem pode lutar, com token e efeitos ("ficha-completa"). O nome da ficha igual ao título da nota liga uma à outra.
5. Um mapa para o lugar principal, com os tokens ligados às fichas.
6. O quadro da campanha, que junta tudo numa tela.
