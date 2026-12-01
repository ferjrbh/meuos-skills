---
name: criar-skill
description: |
  Cria uma skill nova para o seu agente a partir de uma tarefa que voce acabou de fazer com ele (e
  corrigiu) ou que repete toda semana: transforma o SEU jeito de fazer em um SKILL.md que o agente
  segue sozinho. Aproveita as correcoes da conversa como armadilhas, escreve no template oficial,
  instala na pasta certa do seu agente e testa em conversa nova, com e sem a skill. Tambem edita,
  conserta ou enxuga skill sua: nao dispara, entrega fora do formato, mudou o processo ou ficou
  velha depois de uma troca de modelo. Executa quando o usuario diz "criar skill", "transformar
  isso em skill", "vira skill", "ensinar meu agente a fazer X sempre assim", "toda vez que eu
  pedir X, faca Y", "melhorar minha skill", "editar minha skill X", "atualiza minha skill X
  com...", "minha skill nao dispara", "fazer a minha versao dessa skill" (skill de terceiro:
  passar antes na avaliar-skill). NAO usar para dar nota ou auditar skill pronta (avaliar-skill)
  nem para instalar ou atualizar skills do catalogo (buscar-skills-novas).
version: 1.2
context: meuos
user-invocable: true
argument-hint: "[tarefa ou nome da skill] (sem args = entrevista do zero)"
author: Fernando Lúcio · Aion Group
homepage: https://www.meuos.com.br
instagram: https://instagram.com/fernandolucio.ia
---

# Criar Skill — Transforme o seu jeito de fazer em procedimento do agente

## O que esta skill faz

Ela pega uma tarefa que voce ja pediu (e corrigiu) algumas vezes e transforma em uma **skill**:
um arquivo de instrucoes que o seu agente le e segue sozinho toda vez que o assunto aparecer.
Voce ensina uma vez, com calma; o agente repete sempre, do seu jeito.

> **Analogia:** uma skill e o **POP da sua empresa** — o procedimento operacional padrao que voce
> entregaria a um funcionario novo no primeiro dia. Sem POP, cada um faz do seu jeito e voce vive
> corrigindo. Com POP, o novato entrega no padrao da casa desde a primeira vez. A diferenca aqui
> e que o "funcionario" e o seu agente de IA — e ele nunca esquece o procedimento.

---

## Quando criar uma skill (e quando NAO)

**Crie uma skill quando:**
- Voce ja pediu a MESMA tarefa 2-3 vezes e teve que explicar/corrigir de novo a cada vez.
- Existe um "jeito certo" seu: formato, ordem, tom, modelo de documento, checklist.
- Outra pessoa (ou outro agente) vai precisar executar igual, sem voce do lado.

**NAO crie uma skill quando:**
- E tarefa de uma vez so — explique no pedido e pronto.
- O que voce quer e algo rodando SOZINHO em horario marcado (relatorio toda segunda as 8h,
  cobranca automatica). Isso e **automacao** (n8n, crons), nao skill: skill so roda quando
  voce ou o agente puxam o assunto numa conversa.
- Ja existe uma skill da biblioteca que cobre — melhorar a existente vence criar uma concorrente.

**Nem toda skill e passo a passo.** Tres formas que tambem valem:
- **Referencia:** a tabela de precos, o catalogo, o glossario da empresa. A skill diz QUANDO
  consultar e aponta para o arquivo no seu OS, sem colar o conteudo dentro dela.
- **Identidade visual:** suas cores, fontes e logo, para todo documento ou slide sair no padrao.
- **Comportamento em uma linha:** "me entreviste sobre cada decisao deste plano antes de
  concordar". Sem processo, so muda o jeito do agente agir naquele assunto.

**Gostou de uma skill de fora?** Nao instale de olho fechado: rode a `avaliar-skill` nela e
depois peca aqui a SUA versao, so com o que voce entendeu e quer usar.

---

## Anatomia de uma skill

Uma skill e uma pasta com um unico arquivo obrigatorio:

```
minha-skill/
└── SKILL.md
```

O `SKILL.md` tem duas partes, e cada uma tem um papel diferente:

1. **Frontmatter** (o bloco entre `---` no topo) — os metadados. O campo mais importante e a
   `description`: e por ELA que o agente decide sozinho se ativa a skill ou nao. O agente le
   todas as descricoes das skills instaladas e escolhe pela que combina com o seu pedido.
2. **Corpo** (o resto do arquivo) — o procedimento em si: passos, formato de entrega, exemplos,
   o que nunca fazer.

> Pense assim: a `description` e a **placa da loja** (faz o cliente entrar); o corpo e o
> **manual de atendimento** (o que acontece la dentro). Placa ruim = loja vazia = skill que
> nunca dispara, mesmo com manual perfeito.

---

## Passo 1 — Comece pela tarefa, nao pelo formulario

**Caminho principal: faca a tarefa uma vez com o agente.** Peca o trabalho numa conversa
normal e trate o agente como alguem no primeiro dia: errou o formato, voce corrige; esqueceu
uma etapa, voce aponta; usou o tom errado, voce ajusta. Quando sair do jeito que voce queria,
diga "vira skill". O agente le o proprio historico ANTES de perguntar qualquer coisa: os passos
que deram certo, a ordem, as ferramentas usadas e, principalmente, **cada correcao sua**, que
vira uma linha da secao Armadilhas. O caso da conversa vira regra geral: cliente, prazo e
valores passam a ser o que muda a cada pedido. Depois so confirma com voce o que nao ficou
claro, numa pergunta so: o nome da skill, as frases que voce diria para chama-la e o que o
agente precisaria e nao tem (uma agenda, uma tabela).

**Caminho B (sem conversa para aproveitar): a entrevista.** Responda (ou deixe o agente
perguntar) estas 5 perguntas. Sem elas, a skill nasce vaga:

1. **O que a skill faz?** Em 1 frase, com o resultado final claro.
   ("Monta a proposta comercial no meu modelo, com precos da tabela vigente.")
2. **Quando ela deve disparar?** Liste 5-10 frases REAIS que voce diria no dia a dia —
   do jeito que voce fala, incluindo abreviacao e informalidade.
   ("faz a proposta pro cliente X", "monta o orcamento", "manda a proposta padrao")
3. **Qual o formato da entrega?** Documento? Tabela? Mensagem pronta? Com quais secoes,
   em qual ordem, salvo onde?
4. **Quais os limites, e por que?** Cada limite com o motivo: "pedir minha aprovacao antes de
   enviar, porque o texto vai para o cliente"; "usar so os precos da tabela vigente, porque
   preco de memoria ja saiu errado".
5. **O que costuma dar errado?** As armadilhas que voce ja conhece nessa tarefa.

---

## Passo 2 — Rascunho com o template oficial

Escreva (ou peca pro agente escrever) usando este esqueleto:

```markdown
---
name: nome-da-skill
description: |
  O que ela faz + resultado final. Executa quando o usuario diz
  "frase real 1", "frase real 2", "frase real 3", "frase real 4", "frase real 5".
  NAO usar para [pedido vizinho] (isso e a skill [outra]).
version: 1.0
---

# Nome da Skill

## O que esta skill faz
[1-2 frases, com o resultado final]

## Passo a passo
1. [Primeiro passo — em imperativo: "Leia...", "Pergunte...", "Monte..."]
2. [Segundo passo]
3. [Confirmar com o usuario antes de qualquer acao externa ou irreversivel]

## Formato da entrega
[Secoes, ordem, onde salvar. Se tem modelo, cole o modelo aqui.]

## Limites (com o motivo)
- [Limite 1, porque ...]
- [Limite 2, porque ...]

## Armadilhas
- [O que costuma dar errado → o jeito certo. Cada correcao que voce fez vira uma linha aqui.]

## Exemplo
Pedido: "[frase real do usuario]"
Entrega esperada: [como fica o resultado]
```

**Regras de escrita que fazem diferenca:**
- **Imperativo direto** ("Leia o arquivo X", "Pergunte o prazo") — instrucao vaga gera execucao vaga.
- **Explique o porque** dos passos criticos ("confira o preco na tabela ANTES de escrever,
  porque preco desatualizado ja causou retrabalho") — o agente respeita mais a regra quando
  entende a razao dela.
- **Poupe o NUNCA e o SEMPRE em maiusculas.** Os modelos novos levam "nunca" ao pe da letra,
  inclusive onde voce queria uma excecao. Escreva o limite com o motivo e guarde o NUNCA para
  seguranca (senha, envio sem aprovacao).
- **Inclua 1 exemplo real** de pedido + entrega, com nome de cliente e valores trocados por
  ficticios. Um exemplo bom vale mais que tres paragrafos de descricao.

**Mostre o rascunho ao usuario e so instale com o OK dele.**
- **Curta e magra.** Skill boa cabe em 1-2 telas. Se esta virando um manual de 500 linhas,
  provavelmente sao DUAS skills disfarcadas de uma — separe.

---

## Passo 3 — A descricao e o gatilho (capriche nela)

A `description` merece atencao especial porque e a unica parte que o agente le SEMPRE.
Tres regras:

1. **Diga o que faz E quando usar**, no mesmo texto.
2. **Liste as frases de gatilho reais** do Passo 1 ("Executa quando o usuario diz...").
3. **Seja generosa, nao timida.** O erro comum e a descricao curta demais que nunca dispara.
   Inclua variacoes: formal e informal, com e sem o nome da skill, sinonimos que voce usa.

Teste rapido: leia so a descricao e se pergunte — "se eu pedisse [frase do dia a dia],
o agente saberia que e essa skill?". Se a resposta e "talvez", adicione a frase na lista.

---

## Passo 4 — Teste real (antes de dar por pronta)

Nao declare a skill pronta sem testar. Instale antes (o Passo 5 mostra onde) e entao:

1. **Abra uma conversa NOVA** (importante: sem o historico de hoje, para o agente depender
   so da skill) e faca **3 pedidos reais** que DEVEM disparar, do jeito que voce falaria numa
   terca-feira qualquer, e **2 pedidos vizinhos** que NAO devem (parecidos, mas de outro
   assunto). Disparou nos vizinhos? A descricao esta larga demais: diga nela quando NAO usar.
2. **Avalie:** disparou sozinha? Seguiu os passos? Entregou no formato? Respeitou os limites?
3. **Rode uma vez SEM a skill**, sem apagar nada: no Claude Code, digite `/skills`, marque a
   skill e aperte Espaco para desligar; no ChatGPT/Codex, tire por um momento a linha dela da
   secao "## Skills instaladas" do `AGENTS.md` (guarde a linha para voltar). Conversa nova,
   mesmo pedido. Saiu igual ou melhor sem ela? A skill sobra ou esta grande demais: enxugue.
   Saiu pior? Religue: ela esta fazendo diferenca.
4. **Corrija a SKILL, nao so o resultado.** Se voce precisou corrigir a entrega, volte no
   SKILL.md e ajuste a instrucao que falhou. Corrigir so o resultado conserta hoje;
   corrigir a skill conserta para sempre — e essa e a diferenca entre ter um POP vivo
   e ter um papel na gaveta.

---

## Passo 5 — Instalar no SEU agente

A skill funciona nos dois cerebros que o MeuOS suporta — o lugar de salvar e que muda:

| Agente | Onde salvar | Como ativa |
|---|---|---|
| **Claude** (Claude Code/Desktop, VSCode, Cursor) | `~/.claude/skills/{slug}/SKILL.md` | automatico — o Claude le a descricao e ativa quando o tema surge |
| **ChatGPT** (app Codex, CLI) | `.meuos/skills/{slug}/SKILL.md` na pasta do OS + 1 linha de referencia na secao "## Skills instaladas" do `AGENTS.md` | o agente le a skill quando o AGENTS.md aponta pra ela |

O `{slug}` e o nome da pasta: minusculo, sem espaco, sem acento (ex: `proposta-comercial`).
Crie a pasta se nao existir e confirme a instalacao pedindo ao agente: "quais skills voce
tem instaladas?".

---

## Seguranca — regras inviolaveis

- **NUNCA coloque dado sensivel dentro da skill:** senha, token, chave de API, CPF, dado de
  cliente, valores de contrato. A skill e um arquivo que se copia, compartilha e sincroniza —
  trate como documento publico da empresa.
- Se o procedimento PRECISA de um dado sensivel, a skill diz **ONDE buscar** ("leia a chave do
  arquivo de credenciais", "peca ao usuario na hora"), nunca carrega o dado no texto.
- **Acao externa exige confirmacao:** se a skill envia e-mail, publica, paga ou apaga algo,
  o passo correspondente deve dizer "confirmar com o usuario antes". Skill nao e licenca
  para o agente agir sozinho no mundo.

---

## Erros comuns (aprenda no atalho)

| Erro | Sintoma | Conserto |
|---|---|---|
| **Skill-polvo** | Uma skill que faz proposta + relatorio + e-mail + planilha | Separar: 1 skill = 1 tarefa com comeco, meio e fim |
| **Descricao timida** | A skill existe mas nunca dispara | Voltar ao Passo 3: mais frases de gatilho, mais variacoes |
| **Skills gemeas** | Duas skills disparam pro mesmo pedido e o agente escolhe errado | Fundir as duas, ou deixar explicito na descricao de cada uma quando NAO usar |
| **Manual copiado** | Colou um manual de 40 paginas dentro do SKILL.md | Destilar: so os passos e limites; detalhe extenso vira arquivo de referencia separado |
| **Skill congelada** | O processo mudou, a skill ficou velha e o agente segue o padrao antigo | Tratar a skill como documento vivo: mudou o processo, atualiza a skill na hora (e sobe a `version`) |

---

## Evoluir a skill

Toda vez que a skill errar ou o seu processo mudar:
1. Ajuste o SKILL.md (a instrucao especifica que falhou, nao o arquivo inteiro).
2. Suba a `version` no frontmatter (1.0 → 1.1) — assim voce sabe qual versao esta instalada onde.
3. Se voce usa os dois agentes, espelhe a mudanca nas duas instalacoes (Claude e ChatGPT).
4. **Trocou o modelo do agente?** Refaca o teste do Passo 4, com e sem a skill, e apague a
   cautela cujo motivo sumiu: instrucao escrita para o modelo antigo pode atrapalhar o novo.

---

## O que esta skill NAO faz

- **Nao cria automacao agendada** (coisa que roda sozinha em horario fixo) — isso e n8n/cron;
  skill e procedimento de conversa.
- **Nao publica na biblioteca oficial do MeuOS** — sua skill e sua, instalada no seu agente.
  Para dominar o modelo e receber as skills oficiais atualizadas: www.meuos.com.br.
- **Nao da nota nem audita skill pronta** (isso e a `avaliar-skill`) e **nao instala skill do
  catalogo** (isso e a `buscar-skills-novas`).
- **Nao substitui o seu julgamento** — a skill padroniza a execucao; a decisao de negocio
  continua sendo sua.

---

> Skill oficial do **MeuOS** · [www.meuos.com.br](https://www.meuos.com.br) · Fernando Lúcio · Aion Group · [@fernandolucio.ia](https://instagram.com/fernandolucio.ia)

---

## Checklist final: a execucao foi bem feita? (conferir ANTES de declarar concluido)

- [ ] Partiu da tarefa feita na conversa (correcoes viraram Armadilhas) ou da entrevista do Passo 1
- [ ] Rascunho segue o template oficial (frontmatter valido: name, description com gatilhos e quando NAO usar, version)
- [ ] Teste em conversa nova: 3 pedidos reais disparam e 2 vizinhos NAO disparam
- [ ] Rodada sem a skill feita, sem apagar nada; a skill faz diferenca ou foi enxugada
- [ ] Instalada na pasta do agente correto (Claude: `~/.claude/skills/` · Codex: `.meuos/skills/` + AGENTS.md)
- [ ] A skill nova declara os limites com o motivo e nao carrega dado sensivel
- [ ] Nenhuma skill existente sobrescrita sem mostrar antes

Se algum item falhou: corrigir ANTES de declarar concluido. Nunca reportar "feito" com item pendente.
