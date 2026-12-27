# Personagem de jogador, com classe e nível

Um personagem não se escreve campo a campo: peça-o em `"criador"`, dentro da ficha. O programa faz as mesmas contas da janela de criação e do subir de nível, entrega tudo o que a classe dá e recusa o que a regra não permite. É **tudo ou nada**: com um erro, nada muda, e a resposta diz o que havia para escolher.

- Pela conexão: `opcoes_personagem` mostra as escolhas; `criar` faz o personagem; `mudar` com `campos: {"criador": {"nivel": 6}}` o sobe de nível.
- Pela pasta: escreva `"criador"` no arquivo da ficha, novo ou já existente. O programa troca o pedido pela ficha pronta. O erro, se houver, sai na CONFERENCIA.md.
- O que estiver ao lado (`name`, `img`, `system.notas`, itens a mais) fica na ficha.
- `"sugerir": true` faz o programa escolher **o que você não disse**. Ele conta o que escolheu: leia e troque o que não combina com a história. São as primeiras opções que servem, não as melhores.
- A ficha já feita só aceita `nivel`, `escolhas` e `sugerir` (e `arvore`, no Nauren).
- Não ponha a classe em `items`: assim ela entra sem nada do que dá.

Antes, pergunte ao jogador o que é dele decidir: quem é o personagem, a classe e o jeito de lutar. Se ele quiser rolar os dados dos atributos, isso se faz na janela do programa, à vista da mesa. Depois do personagem pronto, siga "ficha-completa" do passo 4 em diante: imagem, token, efeitos e a nota com a história.

## No D&D

```json ficha
{
  "name": "Aldo", "type": "character", "img": "",
  "criador": {
    "regras": "2024", "classe": "Guerreiro", "especie": "Humano", "antecedente": "Soldado",
    "atributos": {"str": 15, "con": 14, "dex": 13, "wis": 12, "cha": 10, "int": 8},
    "nivel": 3,
    "escolhas": {"1": ["Médio", "Força", "Força", "Constituição", "Defense", "Percepção"], "3": ["Champion"]},
    "sugerir": true
  }
}
```

- `regras`: `"2024"` (normal) ou `"2014"`. `atributos`: 15, 14, 13, 12, 10 e 8, cada valor uma vez; os aumentos do antecedente ou da espécie se escolhem em `escolhas`.
- `escolhas`: por nível, os nomes em qualquer ordem. Nome repetido escolhe duas vezes (Força +2). Quando um nome serve a dois grupos, diga qual: `"Perícias · Guerreiro: Percepção"`.
- **Para ver o que há, mande sem `sugerir`:** a resposta lista cada grupo que falta, com todas as opções. Preencha e mande de novo. O que importa (magias, talento, subclasse) escolha você; o resto deixe para `sugerir`.
- Um talento ou uma subclasse abre outros grupos: a resposta seguinte os mostra.
- Vida de cada nível: a média ou `"Rolar 1d10"`, que o programa rola e conta.
- Só há o que está nas regras livres e nos livros que o mestre instalou. Os nomes de magias e talentos são os do livro, em inglês.
