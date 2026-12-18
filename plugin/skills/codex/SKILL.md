---
name: codex
description: Use esta skill quando o usuário invocar "/codex", ou pedir para "encerrar a sessão", "fechar", "salvar handoff", "atualizar memória do projeto", "compactar memória", "escrever resumo de sessão", "limpar memory", ou qualquer frase indicando que a sessão deve ser encerrada. Faz faxina completa do memory/ do projeto, sintetiza conteúdo (regras → mestre, lições → aprendizados, notas granulares → changelog), sobrescreve handoff e atualiza documento_mestre cirurgicamente. Escreve apenas após aprovação.
version: 1.4.0
---

# Codex — Faxineiro de Sessão + Rolling Digest

Encerra uma sessão de trabalho fazendo **faxina completa** do `memory/` do projeto e mantendo os arquivos de boot como **roteadores, não acervo**. Tudo que foi criado durante a sessão é triado, promovido para o lugar certo na camada permanente (raiz do projeto) ou descartado. O `changelog.md` é o backup final — nada se perde.

## Filosofia

Memória que só cresce vira ruído — e boot afogado em acervo faz o agente parar de seguir as regras que importam. Esta skill aplica **replace + prune por sessão**:

1. **Boot é roteador** — `documento_mestre.md`, `aprendizados.md`, `handoff.md` são índices curtos com cap em **PALAVRAS** (`wc -w` / `Measure-Object -Word`), não em linhas. Conteúdo profundo vive em satélite `<tema>_mestre.md` carregado por trigger.
2. **Substituir, nunca empilhar** — status do mestre é substituído a cada fechamento ("Estado anterior" é proibido); pendência resolvida sai; lição absorvida sai (GC).
3. **Histórico preservado** — `changelog.md` é append-only, nunca apaga, capta tudo que sai dos outros arquivos ANTES do corte.
4. **memory/ vira espaço de rascunho** — agente cria livre durante a sessão; /codex faxina no fim.
5. **Promoção para a camada certa** — regras (1 linha) pro mestre, lições vivas pro aprendizados, notas granulares pro changelog, tema com >~150 palavras pra `<tema>_mestre.md` na raiz com ponteiro de 1 linha no mestre.

## Estrutura de duas camadas

`<memória>` é a **base resolvida no Passo 1** — a raiz do repo num projeto do Matheus, uma pasta em `~/.claude/orgs/` num repo de org compartilhada. Toda referência a arquivo de memória abaixo e no workflow inteiro é relativa a `<memória>`.

```
<memória>/
├── CLAUDE.md                # 0. institucional + arquitetura
├── documento_mestre.md      # 1. PERMANENTE: ÍNDICE — status + pendências vivas + regras + mapa de satélites (BOOTSTRAP, ~600 palavras)
├── aprendizados.md          # 2. PERMANENTE: lições que ainda mudam comportamento (BOOTSTRAP, ~800 palavras)
├── changelog.md             # 3. PERMANENTE: histórico append-only (NÃO bootstrap, sem cap)
├── inbox.md                 # PERMANENTE: caixa de correio do projeto
├── <tema>_mestre.md         # PERMANENTE: satélites de tema (lidos por trigger via mapa do mestre)
└── memory/
    ├── handoff.md           # TRANSIENTE: estado última sessão (BOOTSTRAP, ~250 palavras)
    └── *.md                 # TRANSIENTE: rascunhos da sessão (alvo da faxina)
```

## Workflow

### Passo 1 — Confirmar projeto e resolver `<memória>`

Identificar o projeto ativo a partir do diretório de trabalho. Se ambíguo, pedir confirmação.

**Resolver onde a memória mora — pelo remote do git, nunca por frontmatter:**

1. `git -C <repo> remote get-url origin` → extrair `owner/repo`.
2. Se `owner/repo` casa com uma **linha** de `~/.claude/orgs/registry.md` (colunas `org` + `repo`) → **repo de org compartilhada**: `<memória>` = `~/.claude/orgs/<org>/<repo>/`. O repo em si é **read-only pra memória** — nada de `documento_mestre.md`, `aprendizados.md`, `changelog.md`, `inbox.md`, `memory/` ou frontmatter nosso entra lá. Motivo: o dono do repo não mantém os nossos documentos, então um canônico guardado lá envelhece afirmando status vencido; e um ponteiro no `CLAUDE.md` dele carregaria o nosso estado como contexto de abertura da sessão dele.
3. Qualquer outro repo, ou sem remote → **repo do Matheus**: `<memória>` = raiz do repo. Comportamento de sempre. Inclui repo de org compartilhada **sem linha no registry** que declara `empresa:` + `org:` no próprio `CLAUDE.md` (hoje só o `lontano`): a memória mora na raiz dele, e quem é da org lê tudo — sem termo de deal, fee ou valuation.

Se `<memória>/documento_mestre.md` não existir, parar e sugerir bootstrap via templates em `~/.claude/shared/memory-template/raiz/` (num repo de org compartilhada, criar a pasta em `~/.claude/orgs/<org>/<repo>/`, nunca no repo).

### Passo 2 — Ler camada permanente

Ler em ordem (todos em `<memória>`, resolvido no Passo 1):
- `<memória>/documento_mestre.md`
- `<memória>/aprendizados.md`
- `<memória>/memory/handoff.md`

`<memória>/changelog.md` **não** é lido automaticamente — só se a sessão pediu busca histórica.
`<memória>/<tema>_mestre.md` **não** são lidos automaticamente — só os relevantes ao trabalho da sessão.

### Passo 3 — Escanear memory/

Listar todos os arquivos em `<memória>/memory/` (exceto `handoff.md`). Para cada um, identificar:
- **Origem temporal:** criado/modificado nesta sessão? Em sessão anterior?
- **Tipo de conteúdo:** rascunho, decisão, gotcha técnico, status update, registro de ação
- **Relevância atual:** ainda válido? Já obsoleto?

### Passo 4 — Ler conversa da sessão

Escanear a conversa em busca de:
- O que foi entregue (estados finais, testes passando, mudanças deployadas).
- Decisões tomadas (pequenas e grandes).
- Lições não-óbvias aprendidas.
- Regras permanentes descobertas ou ratificadas.
- Pendências resolvidas (do mestre) e novas.
- Notas granulares do tipo "tentamos X, voltamos pra Y porque Z".

### Passo 5 — Triagem do memory/

Para cada arquivo em memory/ (exceto handoff.md), classificar e propor destino:

| Conteúdo | Destino | Operação |
|---|---|---|
| Regra permanente "sempre/nunca" | `documento_mestre.md` (seção "Regras permanentes") | Promover + apagar satélite |
| Lição genérica reutilizável | `aprendizados.md` (categoria correspondente) | Consolidar + apagar satélite |
| Fonte de verdade de tema (>~150 palavras, persistente) | Promover para `<tema>_mestre.md` na **raiz** do projeto, com header `> Documento pai: documento_mestre.md` + 1 linha de ponteiro no Mapa de satélites do mestre | Mover + apagar satélite |
| Nota granular histórica ("decidimos X em Y porque Z") | Registrar no `changelog.md` | Append + apagar satélite |
| Lixo (rascunho, redundância, decisão revertida) | `memory/arquivo/` (retenção 90d) ou apagar direto | Mover ou apagar |

**Regra crítica:** antes de apagar qualquer arquivo, garantir que o conteúdo foi capturado em pelo menos um destino acima. Lixo só é deletado direto se for verificadamente redundante (ex: rascunho de algo que já está no mestre).

### Passo 6 — Compor entrada do changelog.md

`changelog.md` é **append-only** — adicionar entrada no final do arquivo, NUNCA editar entradas anteriores.

Estrutura da entrada:

```markdown
## YYYY-MM-DD — <título da sessão>

### Handoff anterior (substituído)
<conteúdo integral do handoff.md que vai ser sobrescrito>

### Decisões / mudanças
- <decisão tomada nesta sessão>
- <mudança implementada com link para PR/commit>

### Notas granulares
- <conteúdo dos satélites apagados>
- <decisões intermediárias do tipo "tentamos X, voltamos pra Y">
- <contexto de relacionamento, status atualizado de cliente, etc>

### Lições promovidas
- Para `documento_mestre.md`: <regras que subiram>
- Para `aprendizados.md`: <lições que viraram parte do digest>
- Para `<tema>_mestre.md`: <se algum satélite na raiz foi criado/atualizado>

### Podas (replace + prune + GC)
- Status do mestre substituído: <texto antigo integral, se ainda não estiver em entrada anterior do changelog>
- Pendências removidas (resolvidas): <lista>
- Lições removidas do aprendizados por GC: <lição + onde foi absorvida (regra do mestre / satélite / skill / convenção)>
- Temas roteados pra satélite: <tema → arquivo>
```

### Passo 7 — Compor novo handoff.md

Sobrescrever `memory/handoff.md` com sessão atual. Cap **~250 palavras**. Estrutura:

```markdown
# Sessão YYYY-MM-DD — <nome-do-projeto>

## Handoff
- <1 linha: o que foi feito, estado final>

## Próximos passos
- <bullets acionáveis, priorizados>

## Bloqueios
- <só se houver — omitir seção senão>
```

### Passo 8 — Atualizar aprendizados.md (replace + GC)

`aprendizados.md` (raiz) guarda **só lição que ainda muda comportamento futuro**. Cap **~800 palavras**.

Operações:
- **Adicionar** lições novas na categoria correspondente (Segurança / Infra / Negócio / Process / etc).
- **GC obrigatório a cada fechamento:** varrer as lições existentes perguntando "isso ainda muda como o agente agiria, ou já está codificado em outro lugar?". Lição absorvida — virou regra permanente no mestre, virou satélite, foi codificada em skill/convenção/template — é **removida**, com rastro na seção "Podas" do changelog (Passo 6).
- **Atualizar sumário** de "Áreas cobertas" no topo se houve mudança de categoria.
- **Não inflar com nuance granular** — isso vai pro changelog.

Se passar de ~800 palavras após edição, **podar na mesma execução** (GC mais agressivo ou rotear lição longa pra satélite) — não adiar pra `/otimizar-projeto`.

### Passo 9 — Atualizar documento_mestre.md (replace + prune)

O mestre é um **ÍNDICE** — dá o recado e roteia. Cap **~600 palavras**. Não sobrescrever o arquivo inteiro — aplicar mudanças cirúrgicas, mas com verbo de **substituição**:

- **Header:** atualizar "Última atualização" para hoje.
- **Status:** ≤3 frases do estado ATUAL, **substituindo** o texto anterior por completo. "Estado anterior: ..." é proibido — o status que sai já foi preservado (handoff anterior + entradas do changelog); se houver trecho sem rastro, registrar na seção "Podas" antes de cortar.
- **Pendências:** resolvida **SAI da lista** (rastro no changelog) — não vira riscado acumulado. Nova entra com `[ ]`.
- **Regras permanentes:** adicionar regras promovidas nesta sessão, 1 linha cada. Regra que precisa de contexto longo → satélite + ponteiro.
- **Mapa de satélites:** se algum `<tema>_mestre.md` foi criado/atualizado, atualizar a linha de ponteiro.
- **Seção "Decisões-chave" NÃO existe.** Decisão estrutural vai pro changelog; tema vivo vai pro satélite do tema. Se o mestre do projeto ainda tem essa seção (legado pré-reforma), propor a migração integral pro changelog nesta execução.
- **Roteamento:** qualquer tema que acumule >~150 palavras no mestre vira `<tema>_mestre.md` na raiz (header `> Documento pai: documento_mestre.md`) com 1 linha de ponteiro no Mapa de satélites.

**Health check (em PALAVRAS — `wc -w` / `(Get-Content <arquivo> -Raw | Measure-Object -Word).Words`):**

| Arquivo | Cap | Estourou → |
|---|---|---|
| `documento_mestre.md` | ~600 | **podar na mesma execução**: status substitui, tema → satélite, resolvido sai |
| `aprendizados.md` | ~800 | **GC na mesma execução** |
| `handoff.md` | ~250 | cortar pro essencial |

Nunca "sugerir `/otimizar-projeto` pra depois" como resposta a cap estourado — a contenção é deste fechamento. `/otimizar-projeto` fica pra higiene macro (splits grandes, arquivamento por idade).

### Passo 9.5 — Verificação de integridade antes de gravar

Dois checks **obrigatórios** sobre os drafts dos Passos 6/8/9, rodados antes de exibir no Passo 10. Ambos nascem de falhas reais pegas em auditoria pós-poda: pointer-rot que compõe a cada run, e claims de poda afirmando destino não-verificado. A skill deve pegá-los sozinha — não depender de auditoria humana posterior.

**A. Integridade de pointer.** Para cada referência a arquivo (`<tema>_mestre.md`, `memory/*.md`, `.agents/*`, `index.md`, qualquer `<nome>.md`) que apareça nos arquivos de roteamento a gravar (mestre, aprendizados, satélites), checar existência no disco (`test -e` / `Test-Path`). Referência dangling (aponta pra arquivo que não existe) = **flag obrigatório no resumo do Passo 10**. Resolver antes de gravar: limpar a referência morta ou criar o arquivo. Pointer-rot **compõe a cada run** — cada /codex herda os dangling do mestre anterior e os carrega adiante (inclusive pra satélites novos) se não detectar. Não deixar passar silencioso.

**B. Verificação de claim de poda.** Todo item da seção "Podas" (Passo 6) que afirme um destino deve ser **confirmado no destino ANTES de escrever o changelog** — nunca asserir destino não-verificado:
- Formato "lição/regra X → virou regra no mestre / satélite / skill Y": `grep` por X no destino Y. Se não confirmar, ou **corrige o gap** (escreve a regra no destino) ou **reescreve o claim** como "removido (rastro só no git/changelog)".
- Formato "seção digest / Decisões-chave deletada → tudo já no changelog": caso **mais perigoso** (parece redundante, mas pode ser a única cópia). Teste barato e decisivo: **extrair os code-spans (`` `...` ``) dos arquivos pré-poda e grepar cada um no corpus pós-poda** (changelog + mestre + aprendizados + satélites). Code-span que sumiu = conteúdo digest-only perdido → resgatar pro changelog antes do delete.

Falha em qualquer um dos dois = não gravar até resolver; o resultado dos checks entra no resumo do Passo 10.

### Passo 10 — Mostrar drafts e pedir aprovação

Antes de gravar **qualquer coisa**, exibir ao usuário:

1. **Lista de operações no memory/** — para cada arquivo: ação proposta (promover/consolidar/registrar/apagar) + destino + 1 linha de justificativa
2. **Entrada do changelog.md** completa (incluindo seção "Podas")
3. **Novo handoff.md** completo
4. **Diff do aprendizados.md** (lições adicionadas E removidas por GC)
5. **Diff do documento_mestre.md** (mudanças cirúrgicas, incluindo status substituído e pendências removidas)
6. **Resumo numérico:** "Triados N satélites: K promovidos, L consolidados, M registrados no changelog, P apagados. GC removeu Q lições absorvidas. Mestre: X palavras / aprendizados: Y palavras / handoff: Z palavras (caps 600/800/250)."
7. **Resultado da verificação de integridade (Passo 9.5):** pointers dangling encontrados (e ação tomada) + claims de poda confirmados / corrigidos / reescritos. "Nenhum" explícito se passou limpo.
8. **Plano de commit (Passo 12):** rodar antes a detecção de escopo e o branch enforcement do Passo 12 e mostrar, por repo, `git status --short` resumido + a mensagem de commit composta. Repos bloqueados (branch ≠ `dev`, cross-empresa, congelado, org compartilhada) aparecem aqui como fora, com o motivo.

Perguntar uma vez só: **"Aprova gravar e commitar?"** — cobre drafts e plano de commit. Respostas parciais valem ("grava, mas não commita"; "aprovo 1, 3").

### Passo 11 — Gravar apenas após aprovação

- **Aprovação total:** gravar todos os arquivos. Apagar satélites de memory/ na ordem após registrar no changelog.
- **Aprovação parcial:** ("aprovo 1, 3, 5 mas não 2"): só executar aprovados. Mostrar plano restante.
- **Redirecionamento:** revisar conforme feedback, mostrar de novo. Não gravar até aprovação explícita.
- **Rejeição:** parar. Não gravar parcialmente.

Cap estourado não chega vivo aqui — a poda aconteceu nos Passos 8/9 e está embutida nos drafts aprovados.

### Passo 12 — Commit + push em dev

Após gravação aprovada (Passo 11), fechar a sessão no Git. Resolve o empilhamento de mudanças locais não pushadas entre sessões.

#### Detecção de escopo

Antes de qualquer commit, **detectar quantos repos estão dirty** e classificar:

1. **Repo do projeto ativo** — sempre o primeiro candidato. `git status` lá.
2. **Outros repos da mesma empresa** — descobrir via frontmatter `empresa: <slug>` no `<projeto>/CLAUDE.md` (convenção em `~/.claude/shared/memory-convention.md`). Escanear `~/projetos-claude/*/CLAUDE.md`, filtrar pelo slug da empresa ativa, rodar `git status` em cada. **Exclusões estruturais:**
   - **Projeto de workspace** (frontmatter `workspace: <slug>` — `solum-itto`, `pessoal` — em vez de `empresa:`): **não tem escopo multi-repo**. Cada projeto de workspace é uma ilha; o modo multi-repo não se aplica e o /codex sai pelo fluxo single-repo. Não escanear irmãos por `workspace:` — o balde não é empresa e não compartilha infra/cliente.
   - **Repo listado em `~/.claude/orgs/registry.md`** (mora em org GitHub compartilhada, ex. `blackwall-consult`): fica **fora** do commit multi-repo, dirty ou não. Outra pessoa commita ali — varrer o dirty dela seria commitar trabalho alheio em nome dele. A detecção é pelo **remote** (`owner/repo` do origin casando com uma linha do registry), não por frontmatter: repo de org não carrega frontmatter nosso. Não rodar `git status` nesses repos; apenas **reportar** ("`<repo>` é da org `<org>` — fora do escopo multi-repo; commit lá é da sessão dedicada, no fluxo que o CLAUDE.md do repo declara") e seguir. **A memória dele não está lá** — está em `~/.claude/orgs/<org>/<repo>/`, que é escrita pelo fluxo normal deste passo (o repo ativo pra memória é o `~/.claude`).
   - **Repo com `org: <slug>` no frontmatter** (org compartilhada com a memória na raiz, hoje só o `lontano`): mesma exclusão quando aparece como **irmão** — não rodar `git status`, só reportar. Quando ele é o repo **ativo**, sai pelo fluxo single-repo, com o branch e o fluxo que o `CLAUDE.md` dele declara.
   - **Repo com `congelado: true`**: fica **fora** do commit multi-repo mesmo se dirty. Congelar existe justamente pra parar de tocar nele. Se aparecer dirty, apenas **reportar** ("`<repo>` está congelado e dirty — fora do escopo; resolver em sessão dedicada") e seguir.
3. **Cross-empresa** — se `git status` revelar dirty em repo de outra empresa, **bloquear**: "Detectei dirty em `<repo>` que pertence a `<outra-empresa>`. /codex não cruza empresas. Resolva manualmente."
4. **Meta-projeto (`~/.claude/`)** — caso especial. Se sessão é modo claude-identity, ele é o repo "ativo" e sai pelo fluxo padrão (sem multi-repo). Se sessão é de projeto e `~/.claude/` aparece dirty, isso é cross-escopo (não cross-empresa) — pausar e pedir orientação ao usuário.

#### Branch enforcement

Para **cada** repo a tocar (projeto ativo + repos da mesma empresa):
- `git branch --show-current` em cada
- Se NÃO for `dev`, **bloquear** apenas aquele repo: "Repo `<nome>` está em `<branch>`. /codex commita apenas em `dev`. Esse repo fica fora — resolva manualmente. Sigo com os outros?"
- Nunca trocar branch automaticamente. Nunca commitar em `main`.

#### Modo single-repo (escopo padrão)

Apenas o repo do projeto ativo está dirty. Fluxo simples:

1. **Mostrar diff resumido.** `git status` + lista de arquivos. Diff completo só se usuário pedir.

2. **Compor mensagem de commit** a partir do handoff e do changelog desta sessão:
   - **Título:** `chore(memory): <título da sessão do handoff>` — mesmo título usado no changelog (Passo 6).
   - **Body:** os 5 primeiros bullets da seção "Decisões / mudanças" da entrada do changelog. Se houver menos, listar todos. Se houver mais, truncar a 5 e omitir o resto.

3. **Aprovação:** já veio no Passo 10, junto com os drafts. Não perguntar de novo — exceto se o `git status` pós-gravação trouxer arquivo fora do plano mostrado; aí mostrar a diferença e pedir aprovação só dela.

   Default seguro: sem "sim" explícito no Passo 10, **não commita**.

4. **Após aprovação:**
   - `git add -A`
   - `git commit -m "<título>" -m "<body>"`
   - `git push` — se branch sem upstream, `git push -u origin dev`

5. **Confirmar resultado:** SHA curto + branch remoto.

#### Modo multi-repo (mesma empresa)

Múltiplos repos da mesma empresa estão dirty (ex: sessão tocou `projeto-alfa` E `alfa-institucional`). Fluxo expandido:

1. **Listar todos os repos dirty da empresa**, com `git status --short` resumido em cada.

2. **Classificar cada repo por origem do dirty:**
   - **Editado nesta sessão** — recebe commit normal com mensagem do changelog/handoff.
   - **Dirty drift pré-existente** — recebe commit de saneamento com mensagem clara ("chore(saneamento): commit de dirty drift detectado em `/codex` da sessão YYYY-MM-DD" + lista dos arquivos). Cobertura da exceção cirúrgica do CLAUDE.md global.

3. **Compor mensagem por repo:**
   - Repos editados na sessão: mesmo formato do single-repo (título + 5 bullets), mas **filtrar bullets relevantes àquele repo** quando possível (se a entrada do changelog tem decisões que tocam só um repo, a mensagem dele só leva esses bullets).
   - Repos com dirty drift: título "chore(saneamento): dirty drift detectado em bootstrap" + body listando os arquivos commitados.

4. **Plano consolidado** (mostrado no item 8 do Passo 10 e aprovado lá; mesma regra de exceção do single-repo):
   > "Vou commitar **N repos** da empresa `<slug>` em sequência:
   >
   > **Repo 1: `<nome>`** (editado nesta sessão)
   > Mensagem: `<título>`
   > <body>
   >
   > **Repo 2: `<nome>`** (dirty drift, saneamento)
   > Mensagem: `<título saneamento>`
   > <body>
   >
   > Aprova todos? (ou diga quais aprovar — `aprovo 1, 3` / `só 1` / `cancela tudo`)"

5. **Após aprovação:** loop sequencial, um repo por vez:
   - `cd <repo>`
   - `git add -A`
   - `git commit -m "<título>" -m "<body>"`
   - `git push` (ou `push -u origin dev` se sem upstream)
   - Reportar SHA curto + nome do repo
   - Se algum push falhar: parar o loop, reportar qual repo, perguntar se segue ou pausa. Nunca force push.

6. **Confirmar resultado consolidado:** lista final de SHAs por repo.

#### Aprovação parcial / rejeição

- **Aprovação parcial:** ("aprovo 1, 3 mas não 2") → executar só os aprovados, reportar os pulados como pendentes pra próxima sessão.
- **Rejeição total:** parar. Working tree fica como está. Reportar como pendência no próximo bootstrap.

## Regras invioláveis

0. **Nunca escrever memória num repo de org compartilhada.** Se o remote do repo ativo casa com uma linha de `~/.claude/orgs/registry.md`, a cadeia inteira (mestre, aprendizados, changelog, inbox, handoff, satélites) mora em `~/.claude/orgs/<org>/<repo>/` e o repo do parceiro não recebe nem arquivo, nem frontmatter, nem ponteiro. Um canônico que só um lado mantém passa a afirmar status vencido com cara de autoridade, e um ponteiro no `CLAUDE.md` de lá carrega o nosso estado pra dentro da sessão dele.

1. **Um projeto ativo por invocação para edição de memória.** Triagem de `memory/`, edição de mestre/aprendizados/handoff/changelog acontecem **apenas no projeto ativo da sessão**. Nunca gravar em memória de outro projeto. (Exceção do Passo 12 é apenas commit/push de dirty pré-existente, sem editar conteúdo.)
2. **`changelog.md` é append-only.** NUNCA editar entradas antigas. NUNCA apagar.
3. **`<tema>_mestre.md` na raiz nunca são apagados.** /codex pode **criá-los** (roteamento de tema >~150 palavras saindo do mestre) e atualizar o ponteiro no mestre; compactação interna e sub-split são de `/otimizar-projeto` ou humano.
4. **Apagar satélite só depois de capturar em changelog ou outro destino.** Lixo verificadamente redundante pode ir direto.
5. **Triagem sempre passa por aprovação.** Sem aprovação, não apaga, não grava.
6. **Anti-fragmentação na criação de `<tema>_mestre.md`.** Promover pra raiz só quando o conteúdo é fonte de verdade de um tema único e persistente com >~150 palavras. Não promover por impulso.
7. **Recados cross-project / cross-sessão** vão para o **inbox do destino**: `<memória-destino>/inbox.md` (raiz do projeto-destino; `~/.claude/orgs/<org>/<repo>/inbox.md` se o destino é repo de org compartilhada; `~/.claude/inbox.md` se o destino é o meta-projeto). Append de um bloco `## <data> · [ação|aprendizado]`, nunca tocar outros arquivos do repo de outro projeto. Cada projeto tem sua própria caixa, isolada por repo — não há inbox global compartilhado entre destinos. Inversamente, ao processar o projeto ativo, drenar o `<projeto-ativo>/inbox.md`: aplicar cada bloco, registrar no changelog, remover o bloco. (Modelo de duas caixas desde 2026-06-05; `incoming-learnings.md` por-projeto e o inbox global único foram ambos aposentados — não criar nem escrever neles.)
8. **Idioma:** todos os arquivos de memória em PT-BR. Comunicação técnica com Claude Code/SDK/MCP/docs Anthropic em EN naturalmente.
9. **Commit final em `dev`, sempre com aprovação explícita** — a do Passo 10, que cobre drafts e plano de commit numa pergunta só. /codex nunca commita em `main`. Nunca commita sem ter mostrado `git status` e a mensagem. Sem flag de auto-commit. Sem force push. **Multi-repo da mesma empresa permitido** (Passo 12 modo multi-repo) — cross-empresa **bloqueia**; projeto de `workspace:` é ilha (só single-repo), e repo `congelado: true`, com `org:` no frontmatter ou listado em `~/.claude/orgs/registry.md` fica fora.
10. **Nunca afirmar destino não-verificado nem carregar pointer dangling** (Passo 9.5). Claim de poda ("X → virou regra em Y" / "seção deletada → tudo no changelog") só vai pro changelog depois de confirmado no destino por `grep`; senão corrige o gap ou reescreve como "removido (rastro só no git/changelog)". Referência a arquivo nos roteadores só fica se o arquivo existe no disco.

## Exemplo de saída

### Entrada appendada ao changelog.md

```markdown
## 2026-04-29 — Refactor para nova convenção de memória

### Handoff anterior (substituído)
# Sessão 2026-04-27 — projeto-exemplo
## Handoff
- PR #32 mergeado (v1.2.3): system metrics dashboard...
[...]

### Decisões / mudanças
- Migrado mestre + aprendizados para a raiz do projeto
- Criado changelog.md (este arquivo) — append-only
- Triados 39 satélites legacy do memory/ (ver "Notas granulares" abaixo)

### Notas granulares
- project_app_jsx_refactor_pending.md → conteúdo já refletido na pendência "App.jsx routing refactor" do mestre, satélite apagado
- feedback_no_auto_git.md → regra já promovida no mestre seção "Regras permanentes > Operacional", satélite apagado
[...39 entradas similares...]

### Lições promovidas
- Para documento_mestre.md: nenhuma (todas já estavam)
- Para aprendizados.md: "memory/ é working space transiente, nunca persistir info crítica lá"
```

### Novo handoff.md

```markdown
# Sessão 2026-04-29 — projeto-exemplo

## Handoff
- Refactor concluído: convenção de duas camadas aplicada (raiz permanente + memory/ transiente). 39 satélites legacy triados.

## Próximos passos
- ZIP download de documentos
- Histórico do cliente na proposta
- Validar checkbox 4×4 da landing page
```

### Diff cirúrgico do documento_mestre.md

```diff
 # projeto-exemplo — Documento Mestre
-> Última atualização: 27/04/2026
+> Última atualização: 29/04/2026
 > Status: produção (v1.2.3)

 ## Status atual
-v1.2.3 em produção. Mason audit cycle ativo. LP rewrite concluído.
+v1.2.3 em produção. Refactor de memória concluído (29/04). Mason audit cycle ativo.

 ## Mapa de satélites
+- (nenhum criado nesta sessão)
```
