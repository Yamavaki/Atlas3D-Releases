# masmorra
Uma masmorra no subsolo, com a descida; pode sair do porão de uma construção
- tamanho (Tamanho): "curto", "medio", "grande", "enorme" (Muito grande)
- tema (Tema): "pedra" (Somente pedra), "congelada", "plantas" (Tomada pelas plantas), "lava", "infernal", "cristal", "estelar" (Entre mundos), "ossos" (Ossário), "fungos", "alagada", "deserto" (Enterrada na areia), "sagrada", "aranhas" (Ninho de aranhas), "ana" (Dos anões), "doce" (Casa de doces), "metro_fechado" (Metrô abandonado), "esgoto_moderno" (Esgoto e galerias), "bunker" (Bunker militar), "laboratorio_secreto" (Laboratório secreto), "garagem" (Garagens e porões de serviço), "cidade_de_baixo" (Cidade de baixo). De que é feita e o que mora lá
- fundo (Profundidade): de 5 a 24. Metros do chão da superfície até o piso dela
- chegada (Entrada): "escada" (Escadaria com portal), "caverna" (Boca de caverna), "casa" (Casa com porão), "ruina" (Templo, cripta ou torre). Acesso a partir da superfície
- conteudo (Conteúdo): "Automático pelo tamanho" (o normal), "masmorra" (Somente masmorra), "misto" (Masmorra e cavernas), "tudo" (Masmorra, cavernas e construções), "caverna" (Principalmente cavernas), "vila" (Vila subterrânea). Inclui cavernas na masmorra
- andares (Andares): "Gera" (o normal), 1 (Um), 2 (Dois), 3 (Três), 4 (Quatro). Andares sobrepostos, ligados por escadas e túneis
- quem (Ocupação): "Aleatório" (o normal), "vazia" (Ninguém (abandonada)), "criaturas" (Criaturas do escuro), "parte" (Um grupo em parte dela), "gente" (Humanoides (guardas, culto, bandidos)). Define as tochas acesas
- tema_caverna (Caverna): "Automático pelo tema" (o normal), "natural", "cogumelos", "cristais", "vulcanica", "gelo", "ana" (Anões), "aquatica", "aranhas", "covil", "raizes". Rocha, vegetação e luz das cavernas
- tracado (Traçado): "Aleatório" (o normal), "livre" (Orgânica), "classica", "blocos", "cripta", "labirinto", "templo" (Templo em anel). Organização de salas e corredores
- estilo (Estilo): "Aleatório" (o normal), "classica" (Pedra clara), "cripta", "catedral", "esgoto", "templo" (Templo do deserto), "fortaleza", "forja" (Forja de lava), "antiga" (Ruína alagada). Arcos, pilares, abóbadas e pedra
- cantos (Quinas): "Aleatório" (o normal), "reto" (Retos), "chanfro" (Cortados), "curva" (Curvos). Cantos dos corredores
- pilares (Pilares): "Aleatório" (o normal), "estilo" (Do estilo), "desenhado" (Desenhados (um para cada dungeon)). Do estilo ou personalizado
- passo_andar (Entre andares): 6 (Perto (6 m)), "Normal (7 m)" (o normal), 9 (Longe (9 m)). Distância vertical entre andares
- riqueza (Economia): 0 (Pobre), "Comum" (o normal), 2 (Nobre), 3 (Real). Define os móveis
- trancas (Sala do chefe): "Trancada, com chave" (o normal), false (Aberta). A chave fica em outra sala
- cheio (Quantidade de salas): de 0 a 1. Quantidade de salas por área
- tamanho_salas (Tamanho das salas): de 0 a 1. Tamanho médio das salas
- formas (Formas diferentes): de 0 a 1. Proporção de salas não retangulares
- organico (Formas tortas e curvas): de 0 a 1. Irregularidade das paredes
- giradas (Salas em ângulo): de 0 a 1. Proporção de salas rotacionadas
- cavernas (Quanto de caverna): de 0 a 1. Proporção de salas em caverna
- obras (Construções lá dentro): de 0 a 1. Templos, criptas e locais de ritual na rocha
- voltas (Caminhos alternativos): de 0 a 1. Rotas alternativas entre salas
- portas (Portas): de 0 a 1. Proporção de portas em relação a arcos
- segredos (Segredos): de 0 a 1. Portas e passagens secretas
- desniveis (Desníveis): de 0 a 1. Salas mais altas ou mais baixas, com degraus
- fossos (Fossos e poços): de 0 a 1. Fossos, poços e valas
- ruina (Ruína): de 0 a 1. Paredes e tetos desabados
- unicos (Detalhes únicos): de 0 a 1. Ponte sobre fosso, ilha, pirâmide, cúpula aberta...
- moveis (Mobília): de 0 a 1. Quantidade de móveis
- variedade (Variação dos móveis): de 0 a 1. Diferenças entre móveis do mesmo tipo
- armadilhas (Armadilhas): de 0 a 1. Armadilhas nos corredores e salas
- tecidos (Tapetes e bandeiras): de 0 a 1. Tapetes, toalhas e estandartes com brasão
- luz (Luz): de 0 a 1. Tochas e braseiros acesos
- semente (Semente): de 1 a 99999. Outro número, outro desenho com as mesmas escolhas; sem ela, é sorteada
- nome (Nome): texto. Como ele se chama no mapa

Vão em `opcoes`, no `gerar`. O valor entre aspas é o que se escreve; entre parênteses, o nome na tela. O que faltar é sorteado ou fica no normal.
