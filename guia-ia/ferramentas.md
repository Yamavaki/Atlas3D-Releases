# As ferramentas da conexão direta

Só existem com o mundo aberto no computador do mestre e a conexão ligada (Mundo > Ajustes > Criar com IA). Atlas3D: mesa virtual de RPG. Você cria fichas, itens, notas, quadros e mapas direto no mundo aberto. Comece por ver_mundo e guia (assunto "geral"). Mapas: gerar usa os geradores do programa (mapa inteiro, casas, vilas, masmorras, muralhas, barcos, efeitos, clima) em cima do que já existe, e opcoes_mapa diz os parâmetros. Antes de criar algo de um tipo, leia o guia dele (notas, mapas, fichas, quadros). "automacao" diz o que a mesa faz sozinha, "marcas" ensina luz, visão e aura, e "outro-sistema" ensina a trazer qualquer RPG. Escreva em português do Brasil. Tudo chega escondido dos jogadores e o mestre revisa. Cada resposta diz o que ficou errado: corrija antes de seguir.

## `guia`: Ler um guia

Como criar neste mundo. Leia "geral" primeiro e o guia do assunto antes de criar.

- `assunto` (obrigatório): geral: como o mundo é organizado e as regras para criar; notas: campanhas, missões, personagens, lugares e pistas em Markdown; mapas: gerar mapas, ou descrevê-los em palavras simples; fichas: fichas e itens do sistema deste mundo; quadros: telas de cartões ligados: tramas, pistas e campanhas; marcas: luz, visão, aura, tamanho do token e modificações dos itens, em qualquer sistema; automacao: o que a mesa faz sozinha e como escrever para isso funcionar; outro-sistema: trazer as regras de qualquer outro RPG. Um destes: geral, notas, mapas, fichas, quadros, marcas, automacao, outro-sistema

## `ver_mundo`: Ver o mundo

O que já existe: sistema, modo das regras, notas, quadros, fichas, itens, cenas e o que está com problema.

## `buscar`: Buscar

Procura por nome ou palavra. Use antes de criar (o compêndio tem as magias, armas e condições prontas) e para achar ids de ícones e de objetos de mapa.

- `onde` (obrigatório): onde procurar. Um destes: fichas, itens, notas, quadros, cenas, compendio, icones, objetos
- `texto`: palavras; vazio lista tudo
- `tipo`: só deste tipo ou categoria (arma, magia, condicao, npc...)
- `limite`: quantos no máximo (padrão 30)

## `ler`: Ler um documento

Uma ficha, item, nota, quadro, cena ou entrada do compêndio, inteira. Com "campo", só uma parte (ex.: "system.atributos" ou "items.Espada Curta").

- `onde` (obrigatório): onde está. Um destes: fichas, itens, notas, quadros, cenas, compendio
- `nome` (obrigatório): o nome, o título ou o _id
- `campo`: só esta parte

## `criar`: Criar fichas ou itens

Cria uma ou várias fichas (personagens, NPCs, monstros) ou itens soltos. Cada documento segue o guia "fichas"; {"compendio": "Nome"} copia um pronto e o que vier ao lado vale por cima. Responde os números calculados e o que estiver estranho.

- `onde` (obrigatório): fichas ou itens. Um destes: fichas, itens
- `documentos` (obrigatório): os documentos
- `pasta`: nome da pasta onde guardar (criada se não existir)

## `mudar`: Mudar uma ficha ou item

Muda só os campos ditos; o resto fica. "itens" põe itens na ficha (ou muda o que já tem o mesmo nome) e "tirar_itens" tira pelo nome.

- `onde` (obrigatório): fichas ou itens. Um destes: fichas, itens
- `nome` (obrigatório): o nome ou o _id
- `campos`: ex.: {"system": {"nivel": 3}}
- `itens`: itens para pôr ou mudar na ficha
- `tirar_itens`: nomes dos itens que saem da ficha

## `escrever_nota`: Escrever notas

Cria notas em Markdown ou troca o texto das que já existem (pelo título). Várias de uma vez, para poderem se citar. Responde os [[links]] que ainda não levam a lugar nenhum.

- `notas` (obrigatório): as notas

## `escrever_quadro`: Escrever um quadro

Uma tela de cartões ligados por linhas (guia "quadros"). Com "campanha", monta ou completa sozinho o quadro dessa campanha a partir das notas. Com "nome" e "cartoes", cria um do seu jeito ou soma ao que existe; cartão com o mesmo id muda no lugar.

- `campanha`: o título da nota da campanha
- `nome`: nome do quadro
- `cartoes`: {id, texto | nota | moldura, x, y, largura, altura, cor}
- `linhas`: {de, para: ids dos cartões, texto, cor, estilo, grossa}

## `montar_mapa`: Montar um mapa

Faz o mapa 3D de uma cena a partir da descrição do guia "mapas" (salas, portas, móveis, luzes, tokens). Cena que não existe é criada. Sem "juntar", monta do zero. Responde com o desenho da planta: olhe e corrija.

- `cena` (obrigatório): nome da cena
- `planta` (obrigatório): a descrição do mapa

## `ver_mapa`: Ver um mapa

Uma imagem da cena: a planta de um andar, com coordenadas e o número de cada coisa, ou a vista 3D quando a cena está aberta na mesa do mestre.

- `cena` (obrigatório): nome da cena
- `perto_de`: nome ou id de uma coisa: mostra só ela e em volta
- `andar`: 0 = térreo, -1 = porão e masmorra, -2 = abaixo dela
- `vista`: planta ou 3d. Um destes: planta, 3d

## `pedir_para_apagar`: Pedir para apagar

Você não apaga nada: isto deixa o pedido na lista do mestre, que confirma ou não. Para uma peça de um mapa (uma casa, uma muralha), onde = "mapa" e diga a cena.

- `onde` (obrigatório): onde está. Um destes: fichas, itens, notas, quadros, cenas, mapa
- `cena`: a cena, quando onde = mapa
- `nome` (obrigatório): o nome, o título ou o _id
- `motivo` (obrigatório): por que deveria sair

## `opcoes_mapa`: Ver as opções de um gerador

Os parâmetros que cada gerador aceita, com os valores e as faixas. Sem "o_que", diz o que existe. Leia antes de gerar.

- `o_que`: o que gerar. Um destes: mapa, relevo, caverna, casa, comodo, vila, cidade, sitio, lugar, masmorra, muralha, barco, efeito, clima, ambiente
- `filtro`: só as opções e valores com esta palavra (as listas de temas são compridas)
- `tema`: casa: mostra os tipos que existem neste tema

## `o_que_ha`: Ver o que há num mapa

Tudo o que existe no mapa, com nome, id, lugar e tamanho. Com "nome", uma coisa por dentro: as salas, os andares e as escolhas com que nasceu.

- `cena` (obrigatório): nome da cena
- `nome`: nome ou id de uma coisa do mapa

## `gerar`: Gerar no mapa

Usa os geradores do programa numa cena, em cima do que já existe; o resto do mapa fica como está. Cena que não existe é criada. Para um lugar novo comece pelo "mapa"; depois some casas, muralha, masmorra (com onde.embaixo_de = "igreja" ela sai do porão da igreja), efeitos e clima. Sem lugar, acha um livre. Responde com o desenho da parte que mudou.

- `cena` (obrigatório): nome da cena
- `o_que` (obrigatório): o que gerar. Um destes: mapa, relevo, caverna, casa, comodo, vila, cidade, sitio, lugar, masmorra, muralha, barco, efeito, clima, ambiente
- `opcoes`: os parâmetros, de opcoes_mapa. O que faltar é sorteado ou fica no normal. "nome" batiza
- `onde`: o lugar
  - `x`: metros, para leste: o MEIO da coisa
  - `y`: metros, para sul: o MEIO da coisa
  - `largura`: metros leste-oeste
  - `fundo`: metros norte-sul
  - `raio`: no lugar de largura e fundo
  - `giro`: graus
  - `frente`: para onde olha a frente: sul, leste, norte ou oeste
  - `perto_de`: nome ou id de algo do mapa: procura lugar livre ao lado
  - `lado`: com perto_de: norte, sul, leste ou oeste
  - `distancia`: com perto_de ou em_volta_de: metros de folga
  - `embaixo_de`: masmorra: a construção de cujo porão ela sai
  - `em_volta_de`: muralha: o que ela cerca
  - `em`: comodo, efeito, clima, ambiente: a construção
  - `sala`: com em: o nome da sala
  - `andar`: com em: 0 = térreo, -1 = porão
  - `pontos`: muralha: [[x, y], [x, y], ...]
  - `fechada`: muralha: liga o fim ao começo

## `mudar_no_mapa`: Mudar algo do mapa

Muda os parâmetros de uma coisa que já existe (refaz só ela), move, gira, muda o tamanho ou o nome.

- `cena` (obrigatório): nome da cena
- `nome` (obrigatório): nome ou id, de o_que_ha
- `opcoes`: só os parâmetros que mudam
- `mover`: {x, y: o meio novo; giro: graus a mais}
  - `x`
  - `y`
  - `giro`
- `largura`: metros
- `fundo`: metros
- `novo_nome`: outro nome

## `voltar_geracao`: Voltar a última geração

Desfaz a última coisa que você gerou ou mudou nesta cena, se ninguém mexeu no mapa depois. Use quando não ficou bom e tente de outro jeito.

- `cena` (obrigatório): nome da cena

## `andamento`: Ver uma geração

Espera e diz como está uma geração demorada, pelo número que "gerar" devolveu.

- `trabalho` (obrigatório): o número
