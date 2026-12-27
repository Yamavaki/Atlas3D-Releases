# O que a mesa faz sozinha

O mundo joga em um de dois modos, em Mundo > Ajustes > Regras:

- **Manual**, em qualquer sistema: a mesa rola, soma, gasta recursos, mira, mostra alcance e área, e escreve o cartão com os botões de aplicar dano e cura. O resto quem decide é o mestre. Reações, gatilhos e condições por turno só aparecem escritos.
- **Automático**, só nos sistemas que têm regras próprias no programa: a Ação acerta ou erra, aplica dano e condições, cobra reações, e conta turnos e rodadas sozinha.

`ver_mundo` diz em que modo o mundo está. Pela pasta, é o campo `automatico` de `Atlas3D/mundo.json` (só leia).

## Como escrever para servir aos dois modos

1. **Primeiro os campos, depois o texto.** Dano, custo, alcance, área e condição vão nos campos da Ação. O que só está na descrição nunca acontece sozinho.
2. **Descreva mesmo assim.** No Manual, o mestre aplica o efeito lendo a descrição: diga gatilho, alvo, número e duração numa frase cada.
3. **Não prometa o que não automatizou.** Se um efeito não cabe em nenhum campo, escreva na descrição "O mestre aplica: ..." e avise isso na sua resposta.
4. **Uma coisa por Ação.** Um item com duas formas de usar tem duas Ações.
5. **Confira os números calculados** que `criar` devolve (Vida, defesa, ataque) contra o que você planejou.
6. Aura, luz e tamanho de token estão em "marcas" e valem em qualquer sistema e modo.

## No Automático do Nauren

Roda o código do próprio Nauren-RPG, versão 0.128.0: o que o guia dele chama de automático funciona aqui, menos animação e som. Quem hospeda precisa de Windows ou Linux.

Um monstro que usa as peças principais:

```json ficha
{
  "name": "Guardião do Brejo", "type": "npc", "img": "",
  "system": {
    "nivel": 5, "categoriaMonstro": 2,
    "atributos": {"forca": {"value": 8}, "agilidade": {"value": 4}, "estamina": {"value": 6}, "inteligencia": {"value": 3}, "destino": {"value": 1}},
    "defesa": 14, "movimento": 6, "calculoVida": "customizado", "vidaFormula": "@categoria * (@vitalidade * (@nivel + 2) + 25)",
    "notas": "<h2>Plano de luta</h2><p>Enraíza quem chega perto e esmaga quem não consegue sair.</p>"
  },
  "items": [
    {"compendio": "Sangramento", "type": "condicao"},
    {"compendio": "Pigmento Verde", "type": "cor"}, {"compendio": "Pigmento Vermelho (Poder de Ataque)", "type": "cor"},
    {"name": "Categoria 2", "type": "habilidade", "system": {"ativo": true, "modificadores": [{"campo": "estresse", "valor": "2"}]}},
    {"name": "Garras de Raiz", "type": "arma", "system": {"equipado": true, "descricao": "<p>Rasga e deixa sangrando.</p>", "acoes": [
      {"nome": "Rasgar", "custoEstamina": 2, "alcance": "2m", "tipoAlcance": "corpoACorpo", "ehAtaque": true, "atributoAtaque": "poderAtaque", "modoAlvo": "selecionado",
       "danos": [{"formula": "@danoCat+@poderAtaque", "aplicarNoAlvo": true}], "condicoesAplicadas": [{"uuid": "self:Sangramento", "acumulos": 1, "ativo": true, "soSeAcertar": true}]}]}},
    {"name": "Onda de Lodo", "type": "magia", "system": {"descricao": "<p>Um cone de lama fervente.</p>", "acoes": [
      {"nome": "Cuspir Lodo", "custoEstamina": 1, "custoMana": 2, "alcance": "pessoal", "modoAlvo": "area", "usaTemplate": true, "templateTipo": "cone", "templateTamanho": 4, "areaDisposicao": "inimigos",
       "usaUsos": true, "usosAtual": 2, "usosMax": 2, "usosReset": "cena", "danos": [{"formula": "@meioCat+@poderMagia", "aplicarNoAlvo": true}]}]}},
    {"name": "Casca que Revida", "type": "habilidade", "system": {"ativo": true, "descricao": "<p>Quem o fere de perto se corta. 1 vez por rodada.</p>", "usaGatilhos": true, "gatilhos": [
      {"evento": "euSofriDano", "recurso": "danoNoAtacante", "quantidade": "@meioCat", "filtroAlcanceAtaque": "corpoACorpo", "limiteUsos": "1", "limiteEscopo": "rodada"}]}},
    {"name": "Miasma", "type": "habilidade", "system": {"ativo": true, "descricao": "<p>O ar em volta queima.</p>", "usaEmanacao": true, "emanacaoEvento": "inicioTurno", "emanacaoRaio": "2", "emanacaoDisposicao": "inimigos", "emanacaoEfeito": "dano", "emanacaoQuantidade": "1d4"}}
  ]
}
```

| Você quer | Use |
|---|---|
| Acertar e causar dano ou condição | Ação com `ehAtaque`, `modoAlvo: "selecionado"`, `danos`, `condicoesAplicadas` |
| Atingir uma área | `modoAlvo: "area"`, `alcance` (`"pessoal"` sai de quem usa, `"10m"` é onde se mira), `usaTemplate`, `templateTipo` (`circle`, `cone`, `ray`), `templateTamanho` |
| Deixar algo no chão | o mesmo, com `usaTemplatePersistente` e os campos `templatePersistente...` |
| Reagir a algo, ou agir no começo do turno ou da rodada | `usaGatilhos` e `gatilhos` (`evento`, `recurso`, `quantidade`) |
| Afetar quem está perto | `usaEmanacao` e os campos `emanacao...` |
| Limitar usos | `usaUsos`, `usosMax`, `usosReset` (`turno`, `rodada`, `cena`, `dia`) |
| Empurrar, puxar ou mover | `usaEmpurrar`, `usaMoverEscolhendo` |
| Criar uma parede ou invocar alguém | `usaEntidade`, `usaInvocar` |
| Bônus sempre ligado | `ativo: true` e `modificadores` |

Os nomes de eventos, recursos e filtros estão nas seções 6 a 9 e 19 do guia completo (o endereço está no guia de fichas). Chefe de nível 5 ou mais: pelo menos uma peça que age fora do turno e uma resposta às Condições do grupo.

## Como o Automático decide

As nove classes e as condições do Nauren foram conferidas uma a uma na versão 0.1.8. O que vale saber ao criar:

- **Distância** é uma só para tudo: da borda de um token à borda do outro, contando a altura. Encostado é 1 m, e cada casa livre no meio soma 1. Uma criatura de 3 x 3 alcança a partir da borda dela.
- **Bloqueio:** o golpe bloqueado causa o mínimo dos dados. Arma pesada ainda soma o Poder de Ataque; arma leve não causa nada. Crítico não se bloqueia.
- **Condições** somam acúmulos, contam turno e rodada e saem sozinhas. Copie-as do compêndio: uma condição só com nome e texto não faz nada.
- **O alvo escolhe a reação** (esquivar ou bloquear, por exemplo) antes do dano. `danoDiretoSemTeste` pula o teste de acerto, para sopros e áreas.
- **Tamanho do token** sai da Categoria, de 1 x 1 a 4 x 4, e conta para alcance e áreas.
- **Efeito enquanto dura:** aura, postura e condição ativas mostram um efeito no token, escolhido pelo nome. Dê nomes claros.
