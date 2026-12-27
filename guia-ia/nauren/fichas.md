# Fichas do Nauren

Um arquivo por ficha, no JSON do Foundry. O programa faz todas as contas (totais, máximos, bônus); escreva só o que define a criatura. Se `vida`, `mana` e os outros recursos faltarem, a ficha nasce cheia.

- `type` da ficha: `"npc"` (monstros e NPCs) ou `"personagem"` (jogadores).
- `type` dos itens: `arma`, `magia`, `habilidade`, `armadura`, `consumivel`, `condicao`, `efeito`, `cor` (Pigmento), `peculiaridade`, `classe`, `subclasse`.
- A lista completa de campos, com o valor de fábrica, está em `campos-nauren.json`. Um campo que falta vale o de fábrica, então **não escreva campos vazios**.

```json ficha
{
  "name": "Bandido da Estrada",
  "type": "npc",
  "img": "",
  "system": {
    "nivel": 1,
    "categoriaMonstro": 1,
    "atributos": {"forca": {"value": 4}, "agilidade": {"value": 5}, "estamina": {"value": 4}, "inteligencia": {"value": 3}, "destino": {"value": 1}},
    "defesa": 13,
    "movimento": 6,
    "calculoVida": "customizado",
    "vidaFormula": "@categoria * (@vitalidade * (@nivel + 2) + 25)",
    "notas": "<h2>Descrição</h2><p>Magro, capuz remendado.</p><h2>Como luta</h2><p>Ataca quem está sozinho e foge ferido.</p>"
  },
  "items": [
    {"name": "Espada Curta", "type": "arma", "img": "", "system": {
      "equipado": true,
      "descricao": "<p>Um golpe rápido.</p>",
      "acoes": [{
        "nome": "Golpe", "custoEstamina": 1, "alcance": "1m", "tipoAlcance": "corpoACorpo",
        "ehAtaque": true, "atributoAtaque": "poderAtaque", "modoAlvo": "selecionado",
        "danos": [{"formula": "@danoCat+@poderAtaque", "aplicarNoAlvo": true}]
      }]
    }},
    {"name": "Faca de Arremesso", "type": "arma", "img": "", "system": {
      "equipado": true,
      "descricao": "<p>Para quem tenta fugir.</p>",
      "acoes": [{
        "nome": "Arremessar", "custoEstamina": 1, "alcance": "6m", "tipoAlcance": "distancia",
        "ehAtaque": true, "atributoAtaque": "poderAtaque", "modoAlvo": "selecionado",
        "danos": [{"formula": "1d4+@poderAtaque", "aplicarNoAlvo": true}]
      }]
    }},
    {"compendio": "Dor que Alimenta", "type": "habilidade"},
    {"name": "Categoria 1", "type": "habilidade", "system": {"ativo": true, "modificadores": [{"campo": "estresse", "valor": "1"}]}},
    {"compendio": "Pigmento Vermelho (Poder de Ataque)", "type": "cor"},
    {"compendio": "Pigmento Preto", "type": "cor"}
  ]
}
```

## Uma arma, magia ou habilidade em poucos campos

Cada coisa que se usa é uma **Ação** dentro de `system.acoes`:

| Campo | O que é |
|---|---|
| `nome` | o nome da Ação |
| `ehAtaque`, `atributoAtaque` | rola para acertar com `"poderAtaque"` ou `"poderMagia"` |
| `danos` | lista de `{"formula": "2d6+@poderMagia", "aplicarNoAlvo": true}` |
| `curas` | igual, para cura |
| `alcance` | `"1m"`, `"18m"` ou `"pessoal"`; `tipoAlcance`: `corpoACorpo` ou `distancia` |
| `custoEstamina`, `custoMana` | números |
| `modoAlvo` | `"selecionado"` (um alvo) ou `"nenhum"` (em si mesmo) |
| `condicoesAplicadas` | lista de `{"uuid": "self:Sangramento", "acumulos": 2, "ativo": true, "soSeAcertar": true}` |

- `self:Nome` aponta para uma condição que está em `items` da **mesma ficha**: ponha-a lá, de preferência pelo compêndio: `{"compendio": "Sangramento", "type": "condicao"}`.
- Uma habilidade que só dá bônus não tem Ação: usa `"ativo": true` e `"modificadores": [{"campo": "defesa", "valor": "1"}]`.
- Nas fórmulas valem `@poderAtaque`, `@poderMagia`, `@nivel`, `@rank`, `@vitalidade`, `@espirito`, `@forca`, `@agilidade`, `@estamina`, `@inteligencia`, `@destino`, `@categoria`.
- `descricao` e `notas` são HTML simples (`<p>`, `<b>`, `<ul><li>`, `<h2>`).

- O dano que cresce com a criatura é `@danoCat` (golpe principal) ou `@meioCat` (área e golpe leve).
- O **Estresse máximo** não se escreve em `stress`: é o item "Categoria N" do exemplo, com o valor N.

## Personagem de jogador

Classe, atributos, magias e árvore da Subclasse se pedem em `"criador"`, não se escrevem à mão: guia "personagem".

## Equilíbrio

Comece por `ficha_base` e leia "equilibrio": lá estão as tabelas de nível, função e Categoria, o preço de cada golpe e a medida de armas, magias e itens. `criar` e `mudar` conferem a ficha por essas contas. O passo a passo até o token e os efeitos está em "ficha-completa".

## Quer ir mais fundo?

O que a mesa faz sozinha (gatilhos, auras, áreas, reações) está em "automacao". O guia completo do sistema é o do próprio Nauren, na versão 0.128.0, a mesma deste programa:
https://raw.githubusercontent.com/Yamavaki/Nauren-RPG/v0.128.0/docs/criacao-ia/guia-criacao-ia.md

O que muda aqui em relação àquele guia:

- As animações do Foundry (`animacao`, `motion...`, JB2A) não são usadas: não as escreva. Efeito e som saem sozinhos do nome, do elemento e da arma, ou do texto de "ficha-completa".
- Os ícones são os de `icones.txt`, não os `icons/...` do Foundry.
- Em vez de deixar `uuid` vazio, use `self:Nome` ou o compêndio.
- `_id`, `flags` do Foundry e `prototypeToken` podem faltar.
