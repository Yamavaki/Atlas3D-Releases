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
    "stress": {"max": 3},
    "notas": "<h2>Descrição</h2><p>Magro, capuz remendado.</p><h2>Como luta</h2><p>Ataca quem está sozinho e foge ferido.</p>"
  },
  "items": [
    {"name": "Espada Curta", "type": "arma", "img": "", "system": {
      "equipado": true,
      "descricao": "<p>Um golpe rápido.</p>",
      "acoes": [{
        "nome": "Golpe", "custoEstamina": 1, "alcance": "1m", "tipoAlcance": "corpoACorpo",
        "ehAtaque": true, "atributoAtaque": "poderAtaque", "modoAlvo": "selecionado",
        "danos": [{"formula": "1d6+@poderAtaque", "aplicarNoAlvo": true}]
      }]
    }},
    {"compendio": "Pigmento Vermelho (Poder de Ataque)", "type": "cor"}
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

## Equilíbrio de monstros

| Nível | 1-5 | 6-10 | 11-15 | 16-18 | 19-20 | 21-23 | 24-26 | 27-29 | 30 |
|---|---|---|---|---|---|---|---|---|---|
| Valor Base | 3 | 4 | 5 | 6 | 10 | 11 | 12 | 13 | 14 |

- **Pontos de atributo** = Valor Base × 5 + Nível. Limite de cada atributo = Valor Base + Nível. Nenhum fica em 0.
- **Função:** Atacante (Agilidade, Estamina, Força), Defensor (Força, Estamina, Agilidade) ou Suporte (Inteligência, Estamina, Destino). Exemplos de atributos For/Agi/Est/Int/Des:
  nível 1: Atacante 4/5/4/3/1, Defensor 5/4/5/3/1, Suporte 3/1/4/5/5; nível 5: 4/8/5/3/1, 8/4/6/3/1, 3/1/5/8/5; nível 10: 6/12/9/3/2, 14/4/11/3/2, 4/2/7/13/8.
- **Defesa** = 10 + Valor Base (teto 13 até o nível 5, 14 até o 10, 15 até o 15), +1 Defensor, +1 chefe.
- **Categoria** 1 a 4: dado do golpe principal 1d6, 2d8, 3d10, 4d12 (um dado a mais a cada 5 níveis a partir do 6); áreas usam metade; vida ×1 a ×4; estresse máximo 2 + Categoria; tamanho do token igual à Categoria.
- **Vida:** a fórmula do exemplo; chefe: ` * 1.5` no fim.
- **Habilidades:** 4 no nível 1-5, 5 no 6-10, 6 no 11-15 (chefe +1). **Pigmentos:** 2 ou mais.
- Um grupo enfrenta bem inimigos de nível até o dobro do seu; com chefe, menos.

## Quer ir mais fundo?

O que a mesa faz sozinha (gatilhos, auras, áreas, reações) está em "automacao". O guia completo do sistema é o do próprio Nauren, na versão 0.128.0, a mesma deste programa:
https://raw.githubusercontent.com/Yamavaki/Nauren-RPG/v0.128.0/docs/criacao-ia/guia-criacao-ia.md
As contas de equilíbrio estão ao lado dele, em `prompt-criacao-criatura.md`.

O que muda aqui em relação àquele guia:

- As animações do Foundry (`animacao`, `motion...`, JB2A) não são usadas: não as escreva. Efeito e som saem sozinhos do nome, do elemento e da arma.
- Os ícones são os de `icones.txt`, não os `icons/...` do Foundry.
- Em vez de deixar `uuid` vazio, use `self:Nome` ou o compêndio.
- `_id`, `flags` do Foundry e `prototypeToken` podem faltar.
