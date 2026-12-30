# cidade
Um bairro de cidade, com ruas e casas
- tema (Povo e estilo): "campones", "vila" (Vila medieval), "nobre", "castelo", "sombrio", "enxaimel" (Enxaimel alemão), "gotico" (Gótico francês), "tudor" (Inglês Tudor), "alsaciano" (Alsaciano colorido), "normando", "cotswold" (Chalé inglês de pedra), "flamengo" (Flamengo de tijolo), "hanseatico" (Hanseático, gótico de tijolo), "alpino", "escoces" (Escocês, casa-torre), "saxao" (Saxão, casa comprida), "fronteira" (Fortim de troncos), "toscano" (Italiano, cidade de torres), "veneziano", "iberico", "romanico", "pescadores" (Vila de pescadores), "burgues" (Burguês rico), "brejo" (Vila de brejo, sobre barro), "elfico", "anao", "orc", "goblin", "halfling" (Pequenino), "gnomo", "drow", "infernal" (Tiefling e infernal), "draconato", "feerico" (Feérico e firbolg), "tritao" (Tritão e povo do mar), "celestial" (Aasimar e celestial), "golias" (Golias e gigantes), "gith" (Gith e astral), "reptiliano" (Povo lagarto e yuan-ti), "mortovivo" (Mortos-vivos e vampiros), "orc_torre" (Orc, torres de toras), "orc_couro" (Orc, tendas de couro), "orc_cidadela" (Orc, cidadela de rocha), "anao_montanha" (Anão, salão da montanha), "anao_ouro" (Anão, capital dourada), "anao_aldeia" (Anão, aldeia da encosta), "elfo_alto" (Alto elfo, cidade branca), "elfo_aguas" (Elfo das cascatas, cúpulas), "elfo_floresta" (Elfo da floresta), "elfo_ruina" (Elfo antigo, coberto de mato), "miconideo" (Povo cogumelo), "aarakocra" (Aarakocra, povo pássaro), "kobold", "minotauro", "gnoll", "tabaxi", "centauro", "forjado", "genasi", "duergar" (Duergar, anão cinzento), "tortle" (Tortle, povo tartaruga), "canais" (Cidade dos canais), "reino_branco" (Reino branco), "imperio_ferro" (Império de ferro), "porto_pirata" (Porto pirata), "gente_miuda" (Povo pequeno), "norte_gelado" (Norte gelado), "ilhas_nevoa" (Ilhas da névoa), "jardins_vento" (Jardins do vento), "montanha_estrelas" (Montanha das estrelas), "cid_gotica" (Cidade gótica), "cid_vampirica" (Cidade vampírica), "cid_progresso" (Cidade do progresso), "cid_baixo" (Cidade de baixo), "cid_deco" (Cidade art déco), "moderna" (Cidade moderna), "cid_seul" (Seul), "cid_toquio" (Tóquio), "cid_china" (Xangai e Chongqing), "cid_sao_paulo" (São Paulo), "cid_rio" (Rio de Janeiro), "cid_vegas" (Las Vegas), "cid_miami" (Miami), "cid_cyber" (Metrópole de neon), "cid_corporativa" (Bairro das corporações), "cid_poluida" (Cidade das chaminés), "cid_sucata" (Cidade de sucata), "oriental", "nordico", "deserto", "japones", "chines", "arabe" (Árabe e mourisco), "egipcio", "indiano", "russo" (Russo e eslavo), "celta", "maia" (Maia e asteca), "romano", "grego", "mediterraneo", "espanhol" (Colonial espanhol), "bizantino", "vitoriano", "gelo" (Palácio de gelo), "cristal" (Palácio de cristal), "doces" (Casa de doces), "ossos" (Fortaleza de ossos), "astral" (Astral, fora do mundo), "queimado". Define casas, móveis e ruas
- riqueza (Economia): "Do local" (o normal), 0 (Pobre), 1 (Comum), 2 (Nobre), 3 (Real). Define construções, calçamento e interiores
- rio_largo (Rio largo): "Não" (o normal), 30 (30 m), 40 (40 m), 50 (50 m), 60 (60 m), 80 (80 m). Divide a cidade em dois bairros, ligados por uma ponte
- capricho (Detalhe): 0 (Simples), "Normal" (o normal), 2 (Rico). Nível de ornamentação das construções
- detalhes (Objetos soltos): de 0 a 1, normal 0.6. Pratos, livros, velas e outros itens sobre os móveis
- variedade (Variação): de 0 a 1, normal 0.6. Diferenças entre móveis do mesmo tipo
- bagunca (Bagunça): de 0 a 1, normal 0.2. De organizada a revirada
- luz (Luzes acesas): de 0 a 2×, normal 1. Velas, lampiões e lareiras
- estado (Estado): "Definido por casa" (o normal), 0 (Inteiras), 1 (Gastas), 2 (Em ruínas). Estado de conservação das casas
- casas (Máximo de casas): de 0 a 40, normal 0. 0: sem limite
- interiores (Nível de detalhe): "equilibrado" (Variado), "leve" (Poucas com interior), "fora" (Somente exterior), "vazia" (Todas sem móveis), "porcento" (Escolher a porcentagem), "casas" (Escolher quantas casas). Menos interiores melhoram o desempenho. Pode ser alterado em cada casa
- alturas (Altura do mapa): "Do bairro" (o normal), "plano", "algum" (Algum desnível), "vertical", "sorteado". Acerta de uma vez desnível, passarelas, sacadas, donos em cima e escadas nos telhados
- tracado (Traçado): "Do bairro" (o normal), "organico" (Seguindo o terreno), "reto" (Ruas retas, plano), "torto" (Ruas tortas, plano), "anel" (Em anel), "quadras" (Quadras fechadas). Traçado das ruas
- praca (Centro): "Do bairro" (o normal), "" (Sem praça), "praca" (Praça com fonte), "praca_jardim" (Praça ajardinada), "feira", "cemiterio", "poco_coberto" (Poço coberto), "coreto", "campo_treino" (Campo de treino), "mercado_mezanino" (Mercado com mezanino), "taverna_aberta" (Taverna ao ar livre). Espaço central do bairro
- desnivel (Desnível): de 0 a 4 m. Quanto uma rua fica acima da outra: muros de arrimo, rampas, escadarias e ladeiras
- penhasco (Cidade alta): de 0 a 12 m. Um penhasco separa a cidade baixa da alta, com ladeira para as carroças e escadaria
- canal (Canal): de 0 a 1. Um canal com cais e pontes no meio de uma das ruas
- becos (Becos): de 0 a 2. Quantas vielas e escadarias cortam os quarteirões
- ondas (Curvas): de 0 a 1.6. Ruas retas ou bem sinuosas
- rua_m (Largura da rua): de 2.6 a 9 m. A rua principal; as outras acompanham
- sobre_rua (Casas sobre a rua): de 0 a 4. Casas sobre arcos de pedra, com passagem por baixo
- portal (Portal na entrada): de 0 a 1. Chance de portal em cada entrada do bairro
- frente (Calçada): de 0.6 a 4 m. O passeio entre a rua e as casas
- colado (Casas juntas): de 0 a 1. Distância entre as casas
- fileira (Casas em fileira): de 0 a 1. Casas com parede em comum: 0 não usa, 1 forma ruas contínuas
- torre_portao (Torre-portão): de 0 a 2. Torre com relógio por cima da rua, ligada às casas dos dois lados: só com casas em fileira
- passagens (Túneis e passarelas): de 0 a 1. Túneis no térreo das casas em fileira e passarelas entre uma casa e a da frente: 0 não usa
- donos_cima (Donos em cima): de 0 a 1. Quantas casas têm outra morada, quartos de aluguel ou loja no andar de cima, com escada de fora e porta própria: 0 não usa
- comercio_alto (Comércio no alto): de 0 a 1. Quantos dos donos de cima têm taverna ou loja: 0 são só moradas
- sacadas (Sacadas corridas): de 0 a 1. Passeio de madeira no alto, na frente de várias casas, com uma porta em cada uma: só com casas em fileira
- niveis (Centro em dois andares): de 0 a 1. Chance de o centro do bairro ser um mercado com mezanino ou uma taverna ao ar livre em dois andares
- telhados (Escadas nos telhados): de 0 a 1. Quantos telhados têm escada de mão até o beiral, para andar em cima deles: 0 não usa
- jardins (Jardins): de 0 a 1. Quantas casas têm murinho, portão e jardim na frente
- verde (Verde): de 0 a 1. Árvores, hortas e quintais
- movimento (Movimento): de 0 a 1. Carroças, bancas e cargas nas ruas
- gasto_chao (Chão gasto): de 0 a 1. Terra, falhas e lama no calçamento
- semente (Semente): de 1 a 99999. Outro número, outro desenho com as mesmas escolhas; sem ela, é sorteada
- nome (Nome): texto. Como ele se chama no mapa

Vão em `opcoes`, no `gerar`. O valor entre aspas é o que se escreve; entre parênteses, o nome na tela. O que faltar é sorteado ou fica no normal.

## Só com certas escolhas

- com interiores = porcento: int_alto (Alto): de 0 a 100%, normal 0. Tudo: móveis, objetos soltos, quadros e tecidos
- com interiores = porcento: int_medio (Médio): de 0 a 100%, normal 0. Maioria dos móveis, com menos decoração
- com interiores = porcento: int_baixo (Baixo): de 0 a 100%, normal 0. Móveis essenciais e luzes
- com interiores = porcento: int_vazia (Sem móveis): de 0 a 100%, normal 0. Paredes, portas e escadas, sem móveis nem luzes
- com interiores = porcento, interiores = casas: int_resto (Demais casas): "Somente exterior" (o normal), "vazia" (Sem móveis), "baixo", "medio", "alto". Nível das demais casas
- com interiores = casas: num_alto (Alto): de 0 a 40, normal 0. Tudo: móveis, objetos soltos, quadros e tecidos
- com interiores = casas: num_medio (Médio): de 0 a 40, normal 0. Maioria dos móveis, com menos decoração
- com interiores = casas: num_baixo (Baixo): de 0 a 40, normal 0. Móveis essenciais e luzes
- com interiores = casas: num_vazia (Sem móveis): de 0 a 40, normal 0. Paredes, portas e escadas, sem móveis nem luzes
- com tracado = quadras: andares_quadra (Andares das quadras): de 2 a 5. Altura dos prédios das quadras fechadas: 4,5 é metade com quatro e metade com cinco
