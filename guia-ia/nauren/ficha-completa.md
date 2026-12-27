# Uma ficha completa, do começo ao fim

Faça nesta ordem. Cada passo tem uma ferramenta da conexão e, entre parênteses, o jeito pela pasta.

## 1. Quem é

Procure se já existe (`buscar` em fichas e notas). Decida nível, função, onde luta e qual é o truque que o grupo vai lembrar. Uma ideia só, bem feita, vale mais que dez habilidades.

## 2. Os números

Personagem de jogador, com classe: guia "personagem", e volte aqui no passo 4. Para criaturas e NPCs, `ficha_base` dá a ficha de partida equilibrada; complete e mande em `criar`. Leia o que ela responde e corrija (guia "equilibrio"). Pela pasta: `Atlas3D/Fichas/<nome>.json`.

## 3. As regras que a mesa executa

Tudo o que a criatura faz vai nos **campos** das Ações, gatilhos e auras; a descrição explica o mesmo em palavras. Veja "automacao". O que não couber em campo, escreva na descrição como "O mestre aplica: ...".

## 4. A imagem

A imagem vem do mestre ou de um gerador de imagens que você tenha. Se não houver nenhuma, entregue a ficha sem imagem e diga ao mestre o pedido pronto para ele gerar. Não pegue arte de sites sem licença. O que funciona melhor:

- **PNG ou WebP com fundo transparente**, ou fundo de **uma cor só**, bem diferente da figura.
- **Uma figura só, de corpo inteiro, com os pés aparecendo** e uma folga em volta. Fica de pé no mapa, sem corte.
- Virada um pouco de lado, como quem olha para o adversário. Uns 1024 px de altura; maior que isso é reduzido.
- Só tem o rosto ou o busto? Também serve: use o formato `moldura` ou `medalhao`.

Um pedido que funciona num gerador: "corpo inteiro, de pé, pés visíveis, três quartos, fundo cinza liso, sem sombra no chão, sem texto", mais a descrição da criatura.

## 5. O token

`token_da_ficha` com a ficha e a imagem (`imagem`: o caminho do arquivo; ou `dados`: base64). O recorte automático usa a transparência, tira o fundo liso ou acha o personagem. **Olhe a figura que ela devolve**, em cima do cinza:

- Sobrou fundo: `recorte: "liso"` com `tolerancia` maior (30 a 60).
- Comeu um pedaço da figura: `tolerancia` menor, ou `recorte: "inteira"` com `formato: "moldura"`.
- O retrato, à direita, pegou o lugar errado: o mestre acerta na janela do token.

Depois escolha o que falta, chamando de novo sem repetir a imagem:

| Campo | Como escolher |
|---|---|
| `formato` | `corpo` para figura inteira; `meio` quando a imagem corta as pernas; `moldura` para retrato; `auto` decide sozinho |
| `moldura`, `paleta` | da mesma família para uma facção inteira (`buscar` em "molduras"); ouro só para chefe |
| `base` | `talhada` (padrão), `nobre`, `ruina` (criatura do mato), `arcana` (magia), `pedra`, `vazada` |
| `altura_m` | a altura de verdade; sem ela vale a do porte da criatura |
| `tamanho` | casas de lado. Deixe no automático, a não ser que a criatura ocupe outro espaço |
| `contorno` | 0,5 é o normal; figura escura em masmorra pede 0,8 |

Pela pasta: ponha a imagem **já sem fundo** em `Imagens/` e some isto à ficha. O recorte só existe na conexão e na janela do token.

```json token
{
  "img": "Imagens/vigia.png",
  "flags": {
    "atlas3d": {
      "token_imagem": "Imagens/vigia.png",
      "token": {
        "formato": "corpo",
        "altura_m": 1.9,
        "borda": {
          "modelo": "corda",
          "paleta": "bronze",
          "base": "talhada"
        },
        "figura": {
          "contorno": 0.5
        }
      }
    }
  }
}
```

## 6. Efeitos especiais

**Toda Ação, aura e condição já ganha efeito e som sozinha**, pelo nome, pelo elemento e pela arma. Um nome claro ("Sopro de Gelo", "Machado Flamejante") resolve quase sempre. Escolha só quando quiser outra coisa. Fica em `flags.atlas3d` do **item**, num texto curto que o programa transforma em camadas:

`"acoes": {"Nome exato da Ação": "receita:elemento x1.2 @0.3 #ff8800 >area + outra !"}`

- **receita:** um id de `efeitos.txt` (`buscar` em "efeitos"), por exemplo `bola`, `cone`, `explosao`, `corte`, `centelha`, `raio_reto`, `meteoros`.
- **elemento**, depois dos dois-pontos: `fogo`, `gelo`, `agua`, `acido`, `veneno`, `relampago`, `trovao`, `vento`, `terra`, `natureza`, `luz`, `sombra`, `arcano`, `psiquico`, `sangue`, `vazio`, `tinta`, `ruina`, `prisma`.
- `x1.2` tamanho, `@0.3` atraso em segundos, `#ff8800` cor.
- **onde:** `>eu`, `>alvo` (o normal), `>area` (use em toda Ação de área), `>caminho`, `>aura`.
- `+` soma outra camada, até 3 ficam bonitas; `!` faz a camada começar no impacto da primeira.
- `"nenhum"` tira o efeito.

Além das Ações: `"condicao": {"entrada", "continuo", "saida"}` numa condição (ao receber, enquanto dura, ao sair) e `"aura": {"continuo", "pulso"}` num item com aura ou postura. No `continuo`, só receitas marcadas "pode durar".

A **arma que aparece no golpe** é `arma`: um tipo e um encanto de `efeitos.txt`, uma arma pronta com `=` na frente, ou `"nenhuma"`.

```json item
{"name": "Lâmina de Brasa", "type": "arma", "flags": {"atlas3d": {"arma": "espada_longa/encanto=fogo"}}}
```

## 7. Sons

O som acompanha o efeito, automático ou escolhido em texto: um ao conjurar e outro no impacto. Não escreva nomes de arquivo. Os sons das Ações vêm de um pacote à parte; se o jogo do mestre não o tem, os efeitos saem mudos, e não é erro da ficha.

## 8. A história

A nota com o **mesmo nome da ficha** liga as duas. Diga na ficha como ela luta (o plano, em três frases) e na nota o que ela quer.

## 9. Lista para conferir no fim

1. `criar` ou `mudar` respondeu sem nada em "Confira", ou você sabe explicar o que ficou.
2. Vida, Defesa e golpe principal batem com "O esperado".
3. Cada Ação tem custo, alcance e alvo ou área; cada dano e condição está em campo, não só no texto.
4. Toda condição usada está na ficha, copiada do compêndio.
5. O que o mestre aplica à mão está dito na descrição e na sua resposta.
6. O recorte do token está limpo na imagem que voltou, os pés aparecem e a altura faz sentido.
7. Ação de área com efeito escolhido usa `>area`; os nomes das Ações nos efeitos são os da ficha.
8. A nota existe, com o mesmo nome, e está ligada à campanha.
9. O mestre sabe o que revisar. Peça um teste: abrir o mapa, pôr o token e usar cada Ação uma vez.

## Um exemplo inteiro do Nauren

Um chefe de nível 5, Categoria 2, para um grupo de nível 2 ou 3. Nasceu de `ficha_base` com `{"nivel": 5, "funcao": "Atacante", "categoria": 2, "chefe": true}`; os golpes, a história e os efeitos vieram depois. Ele tem as peças de uma boa ficha: golpe com condição, área com usos, aura, reação e resposta às Condições.

```json ficha
{
  "name": "Cervo das Cinzas", "type": "npc", "img": "",
  "system": {
    "nivel": 5, "categoriaMonstro": 2,
    "atributos": {"forca": {"value": 4}, "agilidade": {"value": 8}, "estamina": {"value": 5}, "inteligencia": {"value": 3}, "destino": {"value": 1}},
    "defesa": 14, "movimento": 8, "calculoVida": "customizado", "vidaFormula": "@categoria * (@vitalidade * (@nivel + 2) + 25) * 1.5",
    "notas": "<h2>Descrição</h2><p>Um cervo do tamanho de uma carroça, de galhada em brasa.</p><h2>Como luta</h2><p>Queima quem está na frente e deixa que venham bater.</p><h2>História</h2><p>Guardava a floresta que os lenhadores queimaram.</p><h2>Dicas</h2><p>Água apaga as brasas: quem molhar a galhada tira a aura por uma rodada (o mestre aplica).</p><h2>Plano de luta</h2><p>1ª rodada: sopro no grupo junto. Depois, chifradas em quem o feriu.</p>"
  },
  "items": [
    {"compendio": "Pigmento Vermelho (Poder de Ataque)", "type": "cor"},
    {"compendio": "Pigmento Preto", "type": "cor"},
    {"compendio": "Queimando", "type": "condicao"},
    {"name": "Categoria 2", "type": "habilidade", "system": {"ativo": true, "descricao": "<p>Estresse máximo de 2 + Categoria.</p>", "modificadores": [{"campo": "estresse", "valor": "2"}]}},
    {"name": "Ajustes do Criador", "type": "habilidade", "system": {"ativo": true, "descricao": "<p>O fôlego a mais de chefe.</p>", "modificadores": [{"campo": "estaminaCombate", "valor": "+2"}]}},
    {"name": "Galhada em Brasa", "type": "arma",
      "system": {"equipado": true, "descricao": "<p>Fere e deixa queimando.</p>", "acoes": [
        {"nome": "Chifrada", "custoEstamina": 1, "custoEstaminaPorCategoria": true, "alcance": "2m", "tipoAlcance": "corpoACorpo", "ehAtaque": true, "atributoAtaque": "poderAtaque", "modoAlvo": "selecionado",
         "danos": [{"formula": "@danoCat+@poderAtaque", "aplicarNoAlvo": true}], "condicoesAplicadas": [{"uuid": "self:Queimando", "acumulos": 1, "ativo": true, "soSeAcertar": true}]}]},
      "flags": {"atlas3d": {"arma": "nenhuma", "efeitos": {"acoes": {"Chifrada": "perfura:fogo x1.3 + centelha:fogo !"}}}}},
    {"name": "Sopro de Cinzas", "type": "habilidade",
      "system": {"ativo": true, "descricao": "<p>Um cone de 4 m de cinza quente, 2 vezes por cena.</p>", "acoes": [
        {"nome": "Sopro de Cinzas", "custoEstamina": 2, "custoEstaminaPorCategoria": true, "custoMana": 2, "alcance": "pessoal", "modoAlvo": "area", "usaTemplate": true, "templateTipo": "cone", "templateTamanho": 4, "areaDisposicao": "inimigos", "areaExcluirEu": true,
         "danoDiretoSemTeste": true, "usaUsos": true, "usosAtual": 2, "usosMax": 2, "usosReset": "cena", "danos": [{"formula": "@meioCat+@poderAtaque", "aplicarNoAlvo": true}]}]},
      "flags": {"atlas3d": {"efeitos": {"acoes": {"Sopro de Cinzas": "cone:fogo x1.1 >area"}}}}},
    {"name": "Manto de Brasas", "type": "habilidade",
      "system": {"ativo": true, "descricao": "<p>Aura: no começo do turno dele, quem está a até 2 m sofre 1d4 de calor.</p>", "usaEmanacao": true, "emanacaoEvento": "inicioTurno", "emanacaoRaio": "2", "emanacaoDisposicao": "inimigos", "emanacaoEfeito": "dano", "emanacaoQuantidade": "1d4"},
      "flags": {"atlas3d": {"efeitos": {"aura": {"continuo": "emanacao:fogo"}}}}},
    {"compendio": "Ira Contida", "type": "habilidade"},
    {"compendio": "Dor que Alimenta", "type": "habilidade"},
    {"name": "Dar Prioridade", "type": "habilidade", "system": {"descricao": "<p>Dá a Prioridade a um aliado à sua escolha.</p>", "acoes": [{"nome": "Dar Prioridade", "custoEstamina": 1, "alcance": "9m", "modoAlvo": "selecionado", "modoAlvoTravado": true, "usaDarPrioridade": true}]}}
  ],
  "flags": {"nauren": {"criadorMonstro": {"funcao": "Atacante", "chefe": true, "versao": 2, "bando": 0}}}
}
```

E o token, com a imagem que o mestre mandou:

`token_da_ficha` com `{"ficha": "Cervo das Cinzas", "imagem": "Imagens/cervo.png", "formato": "corpo", "moldura": "espinhos", "paleta": "cobre", "base": "ruina", "contorno": 0.7}`

O tamanho e a altura saem sozinhos da Categoria: 2 x 2 casas e uns 3 m.

### O que ler nesta ficha

- **Só o que é diferente está escrito.** As condições, os Pigmentos, a reação e a resposta a Condições vêm do compêndio.
- `self:Queimando` aponta para a condição que está na mesma ficha.
- A chifrada não escreve quanto custa a mais pela Categoria: `custoEstaminaPorCategoria` soma.
- Os nomes em `efeitos.acoes` são os das **Ações**, não os dos itens. A aura e as Ações sem escolha teriam efeito mesmo assim.
- O truque da água não cabe num campo: está escrito como "o mestre aplica".
