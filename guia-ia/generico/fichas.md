# Fichas do sistema genérico

Um arquivo por ficha. A mesa escolhe os atributos, os recursos, as perícias e o dado dos testes; o programa só soma e rola.

```json ficha
{"name": "Lia da Ponte", "type": "pj", "system": {
  "linha": "Ladra das docas", "nivel": 3, "vida": {"value": 18, "max": 18}, "defesa": 14, "movimento": 9, "dado": "1d20", "treino": 2, "iniciativa": "Destreza",
  "atributos": [{"id": "forca", "nome": "Força", "valor": 1}, {"id": "destreza", "nome": "Destreza", "valor": 3}],
  "recursos": [{"id": "folego", "nome": "Fôlego", "value": 4, "max": 4, "cor": "verde", "volta": "descanso"}],
  "pericias": [{"id": "furtividade", "nome": "Furtividade", "atributo": "destreza", "treino": 1}]},
 "items": [{"name": "Adaga", "type": "ataque", "system": {"descricao": "<p>Leve e fácil de esconder.</p>", "acoes": [{"teste": "Destreza + 2", "dano": "1d4 + Destreza", "tipo_dano": "Perfuração", "alcance": 1.5}]}},
  {"name": "Bomba de fumaça", "type": "poder", "system": {"acoes": [{"resiste": "Vigor 12", "dano": "2d6", "alcance": 9, "area": ["esfera", 3], "custo": "2 Fôlego"}]}}]}
```

- `type` da ficha: `pj` ou `npc`. `type` dos itens: `ataque`, `poder`, `traco`, `objeto` (com `quantidade`, e `"gasta": true` se usar consome um).
- Cada item tem `acoes`, uma lista. `teste`, `dano` e `cura` são contas que aceitam dados, números e os nomes da ficha: `1d8 + Força`. `teste` vazio não rola nada.
- `area`: `esfera`, `cone`, `linha`, `cubo` ou `emanacao`, e o tamanho em metros. `alcance` em metros. `alvos`: quantos por uso. `critico`: a partir de quanto no d20.
- `custo`: quantidade e nome de um recurso da ficha. `usos` do item: `{"value": 3, "max": 3, "volta": "descanso"}`.
- `volta`: `""` (não recupera), `"rodada"` ou `"descanso"`. `cor`: `azul`, `dourado`, `verde`, `roxo` ou `vermelho`.
- `treino` da perícia: 0, 1 (soma o bônus de treino) ou 2 (soma em dobro).
- O sistema não tem compêndio. Cada ficha traz os próprios itens.
- A grade dos mapas é de 1,5 m, a não ser que o mundo use outra.
- Para trazer as regras de um RPG inteiro, leia antes "outro-sistema".
