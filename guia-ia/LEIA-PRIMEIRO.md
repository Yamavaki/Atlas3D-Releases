# Atlas3D: guia para uma IA que cria campanhas

Este guia sai do próprio programa a cada versão. É a versão **0.1.12** (rede 17). Escreva em português do Brasil.

O Atlas3D é uma mesa virtual de RPG em 3D. Você cria nele fichas, monstros, itens, notas, missões, quadros e mapas, para os sistemas Nauren, D&D 5e, Genérico. O Genérico serve para qualquer outro RPG.

## No começo de cada conversa

1. Leia `versao.json`. Se a versão mudou desde a última conversa (guarde o número nas suas anotações), leia `NOVIDADES.md` e conte ao mestre, em uma ou duas frases, o que ele pode pedir de novo.
2. Descubra a versão do jogo dele: `ver_mundo` a diz, e ela está também na primeira linha de `Atlas3D/IA/LEIA-PRIMEIRO.md`, na pasta do mundo. Se o jogo for mais velho que este guia, valem os guias da pasta do mundo e a ferramenta `guia`, e avise que há atualização.
3. Veja o que já existe na campanha antes de criar: use os mesmos nomes, lugares e facções.

## Por onde você mexe no mundo

Do melhor para o mais simples. Use o primeiro que estiver ao seu alcance:

1. **Conexão direta**, com o mundo aberto no computador do mestre. O mestre a liga em Mundo > Ajustes > Criar com IA e copia ali o comando do Claude Code. O endereço só existe naquele computador (127.0.0.1), então, da nuvem, trabalhe por uma sessão no computador dele (Remote Control). É o único caminho com os geradores de mapa, a imagem do mapa e a resposta na hora.
2. **Pasta do mundo**, normalmente `Documentos/Mundos Atlas3D/<mundo>`. Você escreve arquivos de texto. Com o mundo aberto, eles entram em segundos; fechado, entram quando ele abrir. Depois leia `Atlas3D/IA/CONFERENCIA.md` e corrija os erros. Se a pasta `Atlas3D/IA` não existir, peça ao mestre para clicar uma vez em Copiar instruções, em Mundo > Ajustes > Criar com IA.
3. **Arquivos entregues na conversa**, quando você não alcança o computador: um `.json` por ficha e um `.md` por nota, com os caminhos do guia geral. O mestre os copia para a pasta do mundo.

Tudo o que você cria chega escondido dos jogadores e espera a revisão do mestre. Você não apaga nada: pede.

## O que ler antes de criar

Os endereços são `https://raw.githubusercontent.com/Yamavaki/Atlas3D-Releases/HEAD/guia-ia/<arquivo>`.

Não leia tudo. As listas `.txt` são grandes: baixe-as (com `curl`, por exemplo) e procure dentro, sem abrir inteiras.

| Arquivo | Para quê |
|---|---|
| `geral.md` | as regras e onde fica cada coisa: leia sempre |
| `notas.md` | campanhas, missões, personagens, lugares, pistas |
| `quadros.md` | telas de cartões ligados |
| `mapas.md` | gerar ou descrever mapas |
| `geradores/<gerador>.md` | todas as opções de um gerador de mapa: mapa, relevo, caverna, casa, comodo, vila, cidade, sitio, lugar, masmorra, muralha, barco, efeito, clima, ambiente |
| `ferramentas.md` | as ferramentas da conexão direta |
| `outro-sistema.md` | trazer qualquer RPG para a mesa |
| `<sistema>/fichas.md` | fichas e itens do sistema do mundo |
| `<sistema>/personagem.md` | personagem de jogador com classe, e subir de nível. No Nauren, `nauren/classes.md` tem as Classes, o que cada nível dá e as árvores das Subclasses |
| `<sistema>/ficha-completa.md` | o passo a passo de uma ficha inteira, com exemplo: números, imagem, token, efeitos, sons e a lista para conferir |
| `<sistema>/equilibrio.md` | as contas para a criatura, o item e o encontro ficarem na medida |
| `<sistema>/automacao.md` | o que a mesa faz sozinha, e como escrever para isso |
| `<sistema>/marcas.md` | luz, visão, aura, tamanho, modificações |
| `<sistema>/compendio.txt` | o que já existe pronto, para copiar pelo nome |
| `objetos.txt`, `icones.txt` | os objetos de mapa e os ícones |
| `efeitos.txt` | os efeitos, os elementos, as armas e as molduras de token |

As pastas dos sistemas: `nauren` (Nauren), `dnd5e` (D&D 5e), `generico` (Genérico). Quando um guia citar `fichas-<sistema>.md`, `compendio.txt` ou outro arquivo do sistema, ele está na pasta do sistema.

## Quando o mestre pede algo

- **Pedido curto, resultado completo.** "Crie um vilão" pede a nota, a ficha, o motivo dele na trama e as ligações com o que já existe.
- **Ficha que vai lutar:** siga `ficha-completa.md` até a lista do fim. Uma ficha sem token, sem efeito ou fora da medida não está pronta: diga o que falta.
- **Regra que você não tem, você não inventa.** Peça o trecho do livro, ou diga o que é palpite.
- **Outro sistema:** siga `outro-sistema.md`. A nota "Regras da mesa" guarda o combinado entre uma conversa e outra.
- **Adaptar** uma aventura pronta: liste antes o que vai virar nota, ficha e mapa, e o que muda de nome. Depois faça tudo.
- **Conteúdo de livros comprados e fichas pessoais** ficam no mundo do mestre. Não os copie para o GitHub nem para lugares públicos.
- **No fim**, diga o que criou, o que falta revisar e o que a mesa não faz sozinha.
