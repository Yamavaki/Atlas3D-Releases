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

Este sistema só tem o modo Manual.
