# Personagem de jogador, com classe e nível

Um personagem não se escreve campo a campo: peça-o em `"criador"`, dentro da ficha. O programa faz as mesmas contas da janela de criação e do subir de nível, entrega tudo o que a classe dá e recusa o que a regra não permite. É **tudo ou nada**: com um erro, nada muda, e a resposta diz o que havia para escolher.

- Pela conexão: `opcoes_personagem` mostra as escolhas; `criar` faz o personagem; `mudar` com `campos: {"criador": {"nivel": 6}}` o sobe de nível.
- Pela pasta: escreva `"criador"` no arquivo da ficha, novo ou já existente. O programa troca o pedido pela ficha pronta. O erro, se houver, sai na CONFERENCIA.md.
- O que estiver ao lado (`name`, `img`, `system.notas`, itens a mais) fica na ficha.
- `"sugerir": true` faz o programa escolher **o que você não disse**. Ele conta o que escolheu: leia e troque o que não combina com a história. São as primeiras opções que servem, não as melhores.
- A ficha já feita só aceita `nivel`, `escolhas` e `sugerir` (e `arvore`, no Nauren).
- Não ponha a classe em `items`: assim ela entra sem nada do que dá.

Antes, pergunte ao jogador o que é dele decidir: quem é o personagem, a classe e o jeito de lutar. Se ele quiser rolar os dados dos atributos, isso se faz na janela do programa, à vista da mesa. Depois do personagem pronto, siga "ficha-completa" do passo 4 em diante: imagem, token, efeitos e a nota com a história.

## No Nauren

```json ficha
{
  "name": "Lisel", "type": "personagem", "img": "",
  "system": {"notas": "<p>Aprendiz fugida da Torre. Queimou a biblioteca do mestre, e não foi sem querer.</p>"},
  "criador": {
    "classe": "Mago",
    "atributos": {"inteligencia": 5, "estamina": 4, "destino": 3, "agilidade": 3, "forca": 2},
    "peculiaridades": ["Sábio", "Fraco"],
    "pigmentos": ["Pigmento Vermelho (Poder de Magia)", "Azul"],
    "equipamento": ["Catalisador", "Robe Simples"],
    "nivel": 6,
    "escolhas": {"1": ["Mísseis Arcanos"], "2": ["Escudo de Mana"], "3": ["Salto Etéreo"], "4": ["Levitar"], "6": ["Invisibilidade"]},
    "arvore": ["Combustão", "Combustão", "Páginas em Chamas", "Piromancia", "Espinho Gélido", "Flor Congelante"]
  }
}
```

| Campo | O que é |
|---|---|
| `classe` | uma das nove. A Subclasse vem junto |
| `atributos` | os cinco, com 5, 4, 3, 3 e 2, cada valor uma vez |
| `peculiaridades` | até 6. Uma boa para cada fardo. O mesmo nome duas vezes soma |
| `pigmentos` | as duas cores favoritas |
| `equipamento` | metade do Destino, para cima. Já vem equipado, e a munição também |
| `nivel` | aonde ela chega. Sem ele, fica no 1 |
| `escolhas` | por nível, onde a Classe manda escolher (as magias do Mago, as invenções do Inventor) |
| `arvore` | os pontos da Subclasse, **na ordem**: repetir o nome é pôr mais um ponto. Um nó só abre depois do anterior |

- A árvore começa no nível 5, com 5 pontos, e ganha 1 por nível. Sobrou ponto: a resposta diz quantos e onde dá para pôr.
- As Classes, o que dão por nível, as listas e as árvores com o texto de cada nó estão em `opcoes_personagem` ou no arquivo `classes.md`. Leia a árvore inteira antes de gastar pontos: três vias dividem a mesma árvore.
- Armas e itens que ela ganhou em jogo vão depois, por `mudar` com `itens`, copiados do compêndio. O nó "Onisciência" do Mago também: a magia nova se põe assim.
- Item que pede uma escolha ao ser recebido (Benção da Lua Prata) pergunta ao jogador na ficha.
- Uma arma com nome e história é a do compêndio com outro nome: mude `name` e `descricao`, e deixe os números.

Subir um nível, pela conexão: `mudar` com `{"onde": "fichas", "nome": "Lisel", "campos": {"criador": {"nivel": 7, "escolhas": {"7": ["Portal"]}, "arvore": ["Flor Congelante"]}}}`.
