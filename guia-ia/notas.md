# Notas

Uma nota é um arquivo `.md` com um cabeçalho e o texto. O nome do arquivo é o título; não repita títulos.

```markdown
---
tipo: personagem
lado: inimigo
faccao: "[[Irmandade do Corvo]]"
local: "[[Vila Cinzenta]]"
---

## Quer

Vingança contra [[Barão Aldo]].

> [!segredo] A verdade
> É filha do barão.
```

- Ligação: `[[Título]]` ou `[[Título|como aparece]]`. Num campo, entre aspas; vários separados por vírgula: `"[[A]], [[B]]"`.
- Só o mestre vê os blocos `> [!segredo]`.
- Missões se encadeiam com `requer`, `libera` e `falha`; `status: oculta` esconde a missão até a hora.
- Um relógio enche de `cheios: 0` até `segmentos`.

## Tipos

`tipo` | pasta | campos
---|---|---
`campanha` | Campanhas/ | `estado` (planejada, andamento, pausada, concluida), `principal` (sim), `jogadores`, `inicio`, `regiao` → [[nota]]s, `envolvidos` → [[nota]]s
`missao` | Missões/ | `status` (oculta, aberta, andamento, concluida, falhou, abandonada), `peso` (principal, secundaria), `campanha` → [[nota]], `arco`, `prioridade` (alta, media, baixa), `contratante` → [[nota]], `local` → [[nota]]s, `envolvidos` → [[nota]]s, `itens` → [[nota]]s, `criaturas` → [[nota]]s, `recompensa`, `requer` → [[nota]]s, `libera` → [[nota]]s, `falha` → [[nota]]s, `sessoes` → [[nota]]s, `data`
`personagem` | Personagens/ | `quem` (jogador), `lado` (aliado, neutro, inimigo), `raca`, `papel`, `faccao` → [[nota]], `local` → [[nota]], `situacao` (vivo, morto, desaparecido, desconhecido), `nivel`, `cores`, `classe`, `vida`, `sincronia`, `travado` (sim), `data`
`criatura` | Criaturas/ | `perigo` (baixo, medio, alto, mortal), `faccao` → [[nota]], `habitat` → [[nota]]s, `nivel`, `cores`, `categoria`, `funcao` (atacante, defensor, suporte), `chefe` (sim), `vida`, `xp`, `data`
`local` | Locais/ | `categoria` (regiao, cidade, vila, masmorra, ponto, outro), `mapa`, `populacao`, `governante` → [[nota]], `cultura`, `regiao` → [[nota]], `data`
`faccao` | Facções/ | `lider` → [[nota]], `sede` → [[nota]], `aliados` → [[nota]]s, `inimigos` → [[nota]]s, `data`
`item` | Itens/ | `dono` → [[nota]], `onde` → [[nota]], `data`
`sessao` | Sessões/ | `data`, `jogadores`, `lugares` → [[nota]]s
`relogio` | Relógios/ | `segmentos`, `cheios`, `dono` → [[nota]], `estado` (andamento, cheio, parado), `campanha` → [[nota]]
`pista` | Pistas/ | `revela` → [[nota]], `nivel` (1, 2, 3, 4, 5), `status` (guardada, entregue, perdida), `onde` → [[nota]], `sessao` → [[nota]], `quem` → [[nota]]
`escrito` | Documentos/ | `formato` (nota, carta, pergaminho, livro, diario, mensagens, terminal, cartaz), `era` (classico, moderno, cyberpunk), `papel`, `letra`, `entregue` → [[nota]]
`livre` | qualquer | `data`

Em todos valem `aliases` (outros nomes, separados por vírgula), `grupo` e `imagem`.

## Seções de cada tipo

- **campanha:** Resumo, Arcos, Ganchos para os jogadores
- **missao:** Trilha, Objetivo, Se der certo / se der errado
- **personagem:** Quer, Esconde, Como fala, Se os jogadores…, Aparência
- **criatura:** Aparência, Como luta, O que deixa para trás
- **local:** Ao chegar, Quem está aqui, O que dá para descobrir, Se…, Missões que passam aqui
- **faccao:** Objetivo, Membros, Recursos, Inimigos e aliados
- **item:** Descrição, Efeito, História
- **sessao:** Onde paramos, Lugares prováveis, NPCs em jogo, Não esquecer, Anotações
- **relogio:** O que enche, Etapas, Quando enche
- **pista:** A pista, Como encontram
