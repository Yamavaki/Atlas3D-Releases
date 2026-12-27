# Fichas de D&D

Um arquivo por ficha, no JSON do Foundry (sistema dnd5e). O jeito mais seguro é partir do compêndio e mudar o que for diferente:

```json ficha
{"compendio": "Bandit", "name": "Bandido da Ponte", "system": {"attributes": {"hp": {"value": 16, "max": 16, "formula": "3d8 + 3"}}}}
```

- `type` da ficha: `"npc"` ou `"character"`. `type` dos itens: `weapon`, `equipment`, `consumable`, `tool`, `loot`, `spell`, `feat`, `race`, `background`, `class`, `subclass`, `container`.
- Para juntar itens a uma criatura do compêndio na conexão direta, use a ferramenta `mudar` com `itens`. Num arquivo, `"items"` troca a lista inteira.
- Atributos: `system.abilities.str.value` (str, dex, con, int, wis, cha). Vida: `system.attributes.hp`. Desafio: `system.details.cr`.
- Os nomes do compêndio estão em inglês, como nas regras livres (SRD). Troque o `name` pelo nome em português.
- A grade dos mapas é de 1,5 m (`"grade_m": 1.5`): uma sala de 30 por 40 pés tem 9 por 12 m.
