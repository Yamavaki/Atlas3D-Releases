# muralha
Uma muralha, muro ou paliçada
- estilo (Estilo): "medieval", "castelo", "fortaleza", "gotica", "elfica", "ana", "deserto" (Do deserto), "italiana", "romana", "deco" (Art déco), "palicada", "ruina" (Em ruínas), "muro" (Muro simples)
- portao (Portão): true (Com), false (Sem). Um portão no trecho mais comprido
- altura (Muro: Altura): de 1.5 a 24 m. Do chão até o passeio de cima
- grossura (Muro: Grossura): de 0.5 a 8 m. A partir de 1,2 m, permite caminhar no topo
- talude (Muro: Pé inclinado): de 0 a 2.5 m. Quanto o pé avança para fora
- feitio (Muro: De troncos): de 0 a 1. Paliçada: troncos em pé com estrado de tábuas por dentro
- contraforte (Muro: Contraforte a cada): de 0 a 20 m. 0 = sem contrafortes
- cordao (Muro: Friso): de 0 a 1. Faixa de pedra que corre embaixo do parapeito
- seteiras (Muro: Seteira a cada): de 0 a 12 m. Frestas para atirar; 0 = sem
- desgaste (Muro: Ruína): de 0 a 1. Pedaços caídos, ameias quebradas e entulho no pé
- ameia (Ameias: Forma das ameias): 0 (Sem), 1 (Retas), 2 (Cauda de andorinha), 3 (Com ponta), 4 (Redondas), 5 (Ogivas), 6 (Em degraus). 0 = sem, 1 = retas, 2 = cauda de andorinha, 3 = com ponta, 4 = redondas, 5 = ogivas, 6 = em degraus
- ameia_alta (Ameias: Altura): de 0.3 a 2 m
- ameia_larg (Ameias: Largura): de 0.3 a 3 m
- ameia_vao (Ameias: Vão entre elas): de 0.2 a 3 m
- parapeito (Ameias: Parapeito): de 0 a 1.6 m. Mureta de fora, embaixo das ameias
- balanco (Ameias: Avanço em mísulas): de 0 a 0.9 m. O parapeito avança para fora em cima de mísulas de pedra
- dentro (Ameias: Borda interna): 0 (Aberta), 1 (Mureta), 2 (Grade de madeira). 0 = aberta, 1 = mureta baixa, 2 = grade de madeira
- torre_cantos (Torres: Nos cantos e pontas): de 0 a 1
- torre_cada (Torres: Uma a cada): de 0 a 80 m. Nos trechos longos; 0 = só nos cantos
- torre_lados (Torres: Lados): 4 (Quadrada), 8 (Oitavada), 12 (Doze lados), 16 (Redonda). 4 = quadrada, 8 = oitavada, 16 = redonda
- torre_larg (Torres: Largura): de 2 a 16 m
- torre_alta (Torres: Acima do passeio): de 0 a 14 m. Menos de 2,3 m: torre baixa, na altura do passeio
- torre_topo (Torres: Topo): 0 (Ameias), 1 (Telhado), 2 (Baixa, na altura do passeio). 0 = terraço com ameias, 1 = telhado, 2 = torre baixa, na altura do passeio
- telhado (Torres: Altura do telhado): de 0.5 a 4 x. Em metades da largura da torre
- portao_larg (Portões: Largura): de 1.2 a 9 m
- portao_alto (Portões: Altura): de 1.9 a 10 m. Fica sempre abaixo do passeio
- portao_ogiva (Portões: Arco pontudo): de 0 a 1
- portao_folha (Portões: Fecho): 0 (Portas de madeira), 1 (Grade que sobe), 2 (Sem porta). 0 = duas folhas de madeira, 1 = grade que sobe, 2 = aberto
- portao_torres (Portões: Entre duas torres): de 0 a 1
- escada_cada (Escadas: Uma a cada): de 0 a 200 m. Por dentro, do chão ao passeio; 0 = sem escadas
- escada_larg (Escadas: Largura): de 0.7 a 4 m
- escada_pau (Escadas: De madeira): de 0 a 1
- nome (Nome): texto. Como ele se chama no mapa

Vão em `opcoes`, no `gerar`. O valor entre aspas é o que se escreve; entre parênteses, o nome na tela. O que faltar é sorteado ou fica no normal.
