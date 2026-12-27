# Trazer qualquer RPG para a mesa

O mestre traz as regras (PDF, texto, link ou só o nome) e joga no sistema **Genérico**, em que atributos, recursos, perícias e dado são livres. Serve a Tormenta, Ordem Paranormal, sistemas caseiros e o que mais aparecer. O sistema é escolhido ao criar o mundo (Novo mundo > Genérico); se o mundo aberto for de outro sistema, diga isso ao mestre antes de criar fichas.

## Em que ordem

1. **Leia as regras que o mestre deu.** Se faltar um pedaço, pergunte. Não complete de memória um livro que você não leu: diga o que é do livro e o que é palpite seu.
2. **Faça a tabela de tradução** (abaixo) e grave numa nota `Escritos/Regras da mesa.md`. Ela é o combinado: toda ficha seguinte usa os mesmos nomes de atributos, recursos e perícias, letra por letra. Nas próximas conversas, comece lendo essa nota.
3. **Crie uma ficha de cada tipo**, uma de jogador e uma de monstro, e mostre ao mestre os números calculados. Só depois faça o resto em lote.
4. **Escreva as regras que a mesa não faz** na mesma nota, em frases curtas, para o mestre consultar durante o jogo.
5. **Guarde os poderes repetidos em `Itens`** (Atlas3D/Itens), já que este sistema não tem compêndio. A ficha leva uma cópia.

## Tabela de tradução

| No livro | Aqui |
|---|---|
| Atributos | `atributos`: grave o **modificador**, que é o número que se soma. Se o livro usa valores de 3 a 18, guarde o valor numa linha de `notas` |
| Pontos de vida | `vida` |
| Mana, sanidade, esforço, munição, sorte | `recursos`, um para cada, com `volta`: `""`, `"rodada"` ou `"descanso"` |
| Defesa, armadura, esquiva | `defesa`, já somada |
| Perícias | `pericias`, com `atributo` (o id dele) e `treino` 0, 1 ou 2. `treino` da ficha é quanto vale um degrau |
| Dado dos testes | `dado`: `"1d20"`, `"2d6"`, `"3d6"`, `"1d100"`... |
| Arma | item `ataque` |
| Magia, ritual, manobra, poder que se usa | item `poder`, com `custo` |
| Talento, raça, classe, vantagem passiva | item `traco`, com o texto; some o bônus dele direto nos números da ficha |
| Equipamento e consumível | item `objeto` |
| Teste de resistência | `resiste`: `"Vigor 15"`, que aparece no cartão |
| Nível de desafio, tesouro, tática | `notas` da ficha |

## O que o Genérico não faz

- **Sucesso com dado baixo** (rolar embaixo do valor) e **contar sucessos** em vários dados: o cartão mostra os dados, e o mestre compara.
- **Dado que explode e tabelas de crítico:** o crítico dobra os dados do dano, a partir do número em `critico`, contado no d20.
- **Condições, reações e efeitos por turno:** as condições marcam o token e informam; quem aplica é o mestre.
- **Contas que mudam a ficha sozinhas** (subir de nível, vestir armadura): você refaz os números com `mudar`.

Diga isso ao mestre quando o sistema dele depender de um destes pontos. Se ele quiser regras automáticas de verdade para aquele sistema, isso é trabalho no programa, não na campanha.

## Exemplo: um sistema de 2d6 com Sanidade

```json ficha
{"name": "Dra. Helena Prado", "type": "pj", "system": {
  "linha": "Investigadora · Médica", "nivel": 1, "vida": {"value": 12, "max": 12}, "defesa": 8, "movimento": 9, "dado": "2d6", "treino": 1, "iniciativa": "Reflexo",
  "atributos": [{"id": "corpo", "nome": "Corpo", "valor": 0}, {"id": "mente", "nome": "Mente", "valor": 2}, {"id": "reflexo", "nome": "Reflexo", "valor": 1}],
  "recursos": [{"id": "sanidade", "nome": "Sanidade", "value": 7, "max": 7, "cor": "roxo", "volta": ""}],
  "pericias": [{"id": "medicina", "nome": "Medicina", "atributo": "mente", "treino": 2}],
  "notas": "<p>Perdeu o irmão na expedição de 1921.</p>"},
 "items": [
  {"name": "Revólver .32", "type": "ataque", "system": {"descricao": "<p>Seis tiros.</p>", "usos": {"value": 6, "max": 6, "volta": ""}, "acoes": [{"nome": "Atirar", "teste": "Reflexo", "dano": "1d6 + 2", "tipo_dano": "Balístico", "alcance": 15}]}},
  {"name": "Encarar o Impossível", "type": "poder", "system": {"descricao": "<p>Entende o que viu, e paga por isso.</p>", "acoes": [{"teste": "Mente", "custo": "1 Sanidade"}]}},
  {"name": "Mãos firmes", "type": "traco", "system": {"descricao": "<p>Nunca treme ao operar.</p>"}}]}
```
