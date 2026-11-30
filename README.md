# Horalis: arqueologia de decisões

Este fork entrega a reconstrução das decisões arquiteturais da Horalis entre 2019 e 2025 e o retrato da arquitetura no HEAD. O enunciado original está no README do repositório base, fixado no commit usado como base: [enunciado do desafio](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/blob/683762ff17c93179b597bb06c703a80d82d82d06/README.md).

A base é `683762ff17c93179b597bb06c703a80d82d82d06`, o último commit do upstream, conferido de novo antes da publicação. Todo o meu trabalho está em `docs/adrs/`, `docs/HLD.md`, `docs/c4/` e neste README. Código, configuração, testes e rastros não foram alterados.

## Onde está cada parte e ordem de leitura

1. **[docs/adrs/README.md](docs/adrs/README.md)**: comece por aqui. É o índice com a linha do tempo das 15 ADRs, o grafo Mermaid das relações, o resumo de Needs Input e divergências e os 14 candidatos descartados pela regra dos 3 Es.
2. **ADRs, na ordem do índice**: de [ADR-001](docs/adrs/ADR-001-monolito-laravel-com-blade.md) a [ADR-015](docs/adrs/ADR-015-whatsapp-como-canal-principal-com-fallback-sms.md). Quem tiver pouco tempo pode ler primeiro a [ADR-014](docs/adrs/ADR-014-schema-unico-com-tenant-id.md), que tem a divergência entre fontes sobre o motivo, e a [ADR-010](docs/adrs/ADR-010-migracao-da-infraestrutura-para-aws.md), em que o porquê é Needs Input.
3. **[docs/HLD.md](docs/HLD.md)**: o sistema como está hoje, com links para as ADRs vigentes.
4. **C4**, que deve ser lido junto com o HLD:
   - [C1, contexto](docs/c4/horalis-c1.puml);
   - [C2, containers](docs/c4/horalis-c2.puml);
   - [C3, componentes da aplicação](docs/c4/horalis-c3.puml).
5. **Artefatos de trabalho**, que mostram como cheguei às ADRs:
   - [docs/adrs/mapa-de-investigacao.md](docs/adrs/mapa-de-investigacao.md): a matriz de evidências, os conflitos entre fontes e as limitações;
   - [docs/adrs/registro-de-revisao-ia.md](docs/adrs/registro-de-revisao-ia.md): o que cada IA afirmou, como conferi e o que estava errado.

## Ferramentas de IA e o papel de cada uma

| Ferramenta | Papel |
|---|---|
| **Claude Code** (app desktop, modelo Claude Opus 5.5), agente principal | Criou o fork e o clone completo (`gh`) e leu as fontes na ordem do LEIA-ME. Rodou `git log`, `git show` e `grep` e montou a matriz de evidências. Escreveu ADRs, índice, HLD, C4 e README e executou as verificações mecânicas: hashes, caminhos, numeração, Mermaid contra metadados e PlantUML. |
| **Subagente Claude Sonnet 5.5** (descoberta independente) | Recebeu só o repositório e o prompt 1, sem as minhas conclusões, e devolveu uma lista própria de 14 candidatos e 8 descartes. Usei a lista como segunda opinião e conferi linha a linha. |
| **Subagente Claude Opus 5.5** (avaliador adversarial) | Recebeu o prompt 2 e revisou a entrega inteira contra as fontes. Devolveu 10 achados. Conferi cada um, 9 eram procedentes e foram corrigidos, e 1 foi mantido com justificativa. |
| **Subagente Claude Opus 5.5** (revisor de ponta a ponta) | Depois da publicação, sem o histórico do trabalho, clonou o fork pela URL pública, rodou os próprios scripts e conferiu os 26 critérios de aceite, um a um. Deu 26 aprovados e um achado procedente, corrigido (erro 5 abaixo). |

Ferramentas que não são IA: GitHub CLI (fork e publicação), Git, PlantUML 1.2026.10 (jar oficial das releases) com Eclipse Temurin JRE 21 e scripts de shell que escrevi para as verificações. **Não usei** os plugins do curso (gerador de ADR e de C4) nem outras IAs. Os diagramas foram escritos à mão a partir do inventário do HEAD, porque o gerador de C4 parte de um FDD que este repositório não tem.

O trabalho seguiu um plano escrito antes da execução (spec, tarefas e uma revisão com os 26 critérios de aceite), passado ao agente principal junto com um prompt de execução. Esse plano não faz parte da entrega.

## Como organizei o trabalho

1. **Fork e base.** Criei o fork público, clonei o histórico completo sem `--depth`, adicionei o `upstream` e fixei a base `683762f`, com 163 commits de 2019-04-01 a 2026-11-26.
2. **Fontes, na ordem pedida.**
   - `contexto/LEIA-ME.md` primeiro, para conhecer as limitações: o export é incompleto, há memória de chat e o `#geral` só cobre 2022 em diante.
   - Depois as duas atas, o e-mail da DPO, os dois canais do Slack, o `docs/ARQUITETURA.md` (2019) e o postmortem de 2022.
3. **Histórico.** Li o `git log --reverse` completo e depois o `git show --name-status` e o diff de cada commit candidato. Também conferi a linhagem de arquivos-chave, como `config/lembretes.php`, o `docker-compose.yml` e as migrations.
   - Foi o diff, e não a mensagem do commit, que mostrou que em 2020-03 o canal padrão mudou de `email` para `sms` (`ecca671`).
   - Também foi o diff que mostrou que o S3 local de dev deixou de ser o MinIO citado no Slack e virou `adobe/s3mock` (`23ac85a`).
4. **Descoberta independente em paralelo.** Enquanto eu lia o código, o subagente fazia a própria lista com o prompt 1. Comparei as duas e conferi cada citação dele.
5. **Matriz e triagem.** Montei a [matriz](docs/adrs/mapa-de-investigacao.md) com primeiro registro, commits, arquivos, rastro do porquê, alternativas e estado no HEAD, aplicando os 3 Es. O resultado foram 15 ADRs.
6. **ADRs, na ordem das datas.** Cada data é a de um commit ou rastro citado na própria ADR. Cada porquê veio de uma fonte. Onde a fonte não respondia, escrevi Needs Input com a pergunta específica. Depois vieram o índice e o Mermaid.
7. **Verificação mecânica.** Um script extrai todos os hashes e caminhos entre crases de ADRs e HLD e roda `git cat-file -e`, `git merge-base --is-ancestor` e `git log main -- <caminho>`. Outro script confere o nome, a numeração, a ordem das datas, os status literais, as seções MADR, cada linha do índice e se as setas do Mermaid são exatamente os pares dos metadados, com reciprocidade de supersedes e amends.
8. **C4 e HLD a partir do HEAD.** Inventariei o `docker-compose.yml`, as rotas, os middlewares, os models, os jobs, os comandos, a configuração e as migrations.
   - Compilei o C1 com `-checkonly` antes de escrever o C2, e o C2 antes do C3.
   - Testei um `.puml` quebrado para confirmar que o `-checkonly` falha de verdade (saída 200).
   - Depois escrevi o HLD.
9. **Revisão adversarial.** O segundo subagente revisou tudo com o prompt 2. Conferi cada achado e corrigi os procedentes. Os resultados estão no [registro](docs/adrs/registro-de-revisao-ia.md).
10. **Publicação e prova.** Conferi de novo o HEAD do upstream, fiz o commit só dos caminhos permitidos, publiquei na `main` do fork e repeti todas as verificações num clone novo feito a partir da URL pública.
11. **Revisão de ponta a ponta.** Um terceiro subagente, sem o histórico do trabalho, refez a avaliação inteira a partir da URL pública. Corrigi o achado procedente, decidi os pontos de julgamento (por exemplo, a hospedagem na VPS de 2019 ficou como descarte) e repeti as verificações num clone novo.

## Prompts

### Prompt 1: descoberta independente de candidatos

Enviado ao subagente Sonnet, sem nenhuma conclusão minha:

```text
You are helping with a "decision archaeology" of a legacy Laravel SaaS called Horalis.
Repository (full git clone, read-only for you): C:\Users\alexa\source\repos\FullCycle\mba-ia-desafio-arqueologia-de-decisoes
Do NOT modify any file. Use git commands (git log, git show, git blame) and read files.

Start with contexto/LEIA-ME.md, then read every file in contexto/, docs/ARQUITETURA.md and docs/postmortems/, then survey the git history (git log --reverse --date=iso-strict --name-status 683762ff).

Produce a candidate list of ARCHITECTURAL decisions made between 2019 and 2025. For each candidate give:
1. one-sentence decision statement (one decision only);
2. decision date (YYYY-MM-DD) and which commit or trace that date comes from;
3. implementing commit hashes (short) and the main file paths;
4. the documented reason, quoting the trace file and line/timestamp; if no source states the reason, write "NO SOURCE";
5. alternatives considered, with source, or "NO SOURCE";
6. whether it is still in force at HEAD, was superseded (by what), or was reverted;
7. any disagreement between sources about the reason.

Then list at least 5 things you looked at and judge NOT to deserve an ADR, with the commit/trace and why (structural? evident? stable?).

Be strict: never infer a reason that is not written in a source. Report in Markdown tables, max ~1200 words.
```

Escrevi os prompts para os subagentes em inglês. O bloco acima é o texto enviado, sem alteração. Tradução para o português:

```text
Você está ajudando numa "arqueologia de decisões" de um SaaS legado em Laravel chamado Horalis.
Repositório (clone git completo, somente leitura para você): C:\Users\alexa\source\repos\FullCycle\mba-ia-desafio-arqueologia-de-decisoes
NÃO modifique nenhum arquivo. Use comandos git (git log, git show, git blame) e leia os arquivos.

Comece por contexto/LEIA-ME.md, depois leia todos os arquivos de contexto/, docs/ARQUITETURA.md e docs/postmortems/ e então percorra o histórico do git (git log --reverse --date=iso-strict --name-status 683762ff).

Produza uma lista de candidatos a decisões ARQUITETURAIS tomadas entre 2019 e 2025. Para cada candidato, informe:
1. a decisão em uma frase (uma decisão só);
2. a data da decisão (AAAA-MM-DD) e de qual commit ou rastro essa data vem;
3. os hashes (curtos) dos commits que a implementam e os caminhos dos arquivos principais;
4. o motivo documentado, citando o arquivo do rastro e a linha ou o carimbo de data e hora; se nenhuma fonte disser o motivo, escreva "NO SOURCE";
5. as alternativas consideradas, com a fonte, ou "NO SOURCE";
6. se ela continua valendo no HEAD, foi substituída (por quê) ou foi revertida;
7. qualquer divergência entre fontes sobre o motivo.

Depois, liste pelo menos 5 coisas que você examinou e julga que NÃO merecem ADR, com o commit ou rastro e o porquê (estrutural? evidente? estável?).

Seja rigoroso: nunca deduza um motivo que não esteja escrito numa fonte. Entregue em tabelas Markdown, com no máximo ~1200 palavras.
```

### Prompt 2: revisão adversarial da entrega

Enviado ao subagente revisor, com a entrega já escrita e ainda não commitada:

```text
Act as a strict evaluator of a "decision archaeology" delivery. Repository (read-only, do NOT edit anything):
C:\Users\alexa\source\repos\FullCycle\mba-ia-desafio-arqueologia-de-decisoes
Base commit: 683762ff17c93179b597bb06c703a80d82d82d06. The assignment is README.md at that commit (git show 683762f:README.md).

Review the uncommitted delivery in docs/adrs/ (ADR-*.md and README.md), docs/HLD.md and docs/c4/*.puml against the ONLY valid sources: the code at HEAD, docker-compose.yml, git history, contexto/, docs/ARQUITETURA.md and docs/postmortems/.

Hunt for, and report only with concrete proof (file + timestamp/line or commit hash):
1. any quote, timestamp, date, author, hash or path in an ADR that does not match the source;
2. any reason, alternative or consequence stated as fact that no source supports (should have been Needs Input);
3. any place where sources disagree about a reason and the ADR does not record it;
4. wrong status or missing/one-sided supersedes/amends links; Mermaid arrows that do not match ADR metadata;
5. anything in HLD or C4 that is not true at HEAD, any removed mechanism shown as current, any container missing from C2;
6. any discarded candidate that should have been an ADR, or an ADR that fails the 3 Es (structural, evident, stable).

Output a numbered list of findings, each with: claim in the delivery, evidence, why it is wrong, severity (high/medium/low). Do not pad: if a check finds nothing, say so in one line. Max ~900 words.
```

Tradução para o português:

```text
Aja como um avaliador rigoroso de uma entrega de "arqueologia de decisões". Repositório (somente leitura, NÃO edite nada):
C:\Users\alexa\source\repos\FullCycle\mba-ia-desafio-arqueologia-de-decisoes
Commit base: 683762ff17c93179b597bb06c703a80d82d82d06. O enunciado é o README.md desse commit (git show 683762f:README.md).

Revise a entrega ainda não commitada em docs/adrs/ (ADR-*.md e README.md), docs/HLD.md e docs/c4/*.puml contra as ÚNICAS fontes válidas: o código no HEAD, o docker-compose.yml, o histórico do git, contexto/, docs/ARQUITETURA.md e docs/postmortems/.

Procure, e relate só com prova concreta (arquivo + carimbo ou linha, ou hash de commit):
1. qualquer citação, carimbo, data, autor, hash ou caminho numa ADR que não bata com a fonte;
2. qualquer motivo, alternativa ou consequência afirmada como fato sem apoio em fonte (deveria ser Needs Input);
3. qualquer ponto em que as fontes divergem sobre um motivo e a ADR não registra;
4. status errado ou ligações supersedes/amends ausentes ou de um lado só; setas do Mermaid que não batem com os metadados das ADRs;
5. qualquer coisa no HLD ou no C4 que não seja verdade no HEAD, mecanismo removido mostrado como atual, container ausente do C2;
6. qualquer candidato descartado que deveria ter virado ADR, ou ADR que falha nos 3 Es (estrutural, evidente, estável).

Devolva uma lista numerada de achados, cada um com: a afirmação na entrega, a evidência, por que está errada e a severidade (alta/média/baixa). Não encha linguiça: se uma verificação não achar nada, diga isso em uma linha. No máximo ~900 palavras.
```

## Erros da IA que peguei

Todos os itens abaixo aconteceram nesta execução. O registro completo, com o comando de conferência de cada um, está em [registro-de-revisao-ia.md](docs/adrs/registro-de-revisao-ia.md).

### 1. Citações no canal errado do Slack (subagente de descoberta)

- **Erro.** O subagente citou a migração para a AWS ("terminou na sexta", 2021-06-07) como `geral.md:105`. Também citou a janela de sábado da unificação como `geral.md:147` e o "app 3.0 continua usando /api/v1" como `geral.md:157`.
- **Evidência.** `sed -n 105p contexto/slack/geral.md` devolve `[2023-10-17 15:05] Helena Duarte: perfeito, vou colocar no slide`. O `geral.md` tem só 127 linhas, então as linhas 147 e 157 não existem. Além disso, o cabeçalho do export diz que o `#geral` só tem mensagens de 2022 em diante. As três mensagens estão em `contexto/slack/arquitetura.md`, nas linhas 105, 147 e 157.
- **Correção.** As ADRs-010, 014 e 008 citam `contexto/slack/arquitetura.md`. Também passei a citar Slack pelo carimbo `[AAAA-MM-DD HH:MM]`, que dá para achar com `grep`. O mesmo relatório citava "fechado: redis + worker dedicado" na linha 25, mas a frase está na linha 31.

### 2. O plano da ata tratado como implementação (agente principal, pego pelo revisor)

- **Erro.** Na primeira versão da [ADR-014](docs/adrs/ADR-014-schema-unico-com-tenant-id.md), apresentei a opção escolhida como incluindo "`tenant_id` no payload dos jobs", porque copiei a ata.
- **Evidência.** `git show 827b1b7 -- app/Jobs/EnviarLembreteAgendamento.php` remove `public $tenantId` e muda o construtor para `__construct($agendamentoId)`. No HEAD, o job só recebe `int $agendamentoId`.
- **Correção.** A ADR-014 registra a divergência entre o plano e o código, com o porquê da remoção como Needs Input. O HLD liga isso ao risco de o worker rodar sem escopo de tenant.

### 3. Inferência apresentada como fato na ADR-010 (agente principal, pego pelo revisor)

- **Erro.** Listei `69b2887` (load balancer, 2021-05-11) e `d93c79b` (scheduler em contêiner) como "commits ligados" à migração para a AWS. Também escrevi que a migração "torna possível" várias instâncias.
- **Evidência.** Nenhum rastro liga esses commits à AWS. Só o `cad4e26` fala explicitamente da VPS.
- **Correção.** Os dois commits passaram a "próximos no tempo, ligação Needs Input", e a consequência virou fato posterior, sem causalidade.

### 4. Fonte trocada no HLD e caminhos incompletos (agente principal)

- **Fonte trocada.** O HLD atribuía "centenas de clínicas" ao LEIA-ME. `grep centenas contexto/LEIA-ME.md` não acha nada, e a palavra está no README do commit base. A citação foi corrigida.
- **Caminhos incompletos.** No rascunho, citei arquivos só pelo nome, como `TenantsMigrate.php` e `DefinirSchemaTenant.php`. O meu script rodou `git log main --oneline -- <caminho>` e devolveu vazio para 10 caminhos, em ADRs, HLD e registro. Troquei todos pelo caminho completo, por exemplo `app/Console/Commands/TenantsMigrate.php`, que existe até `827b1b7`.
- **Detalhe inventado no C2.** Escrevi `iOS/Android` na relação do paciente com o app, e Android não aparece em nenhuma fonte. Ficou `App mobile instalado pela loja`.

### 5. Caminho que nunca foi versionado (agente principal, pego pelo revisor de ponta a ponta)

- **Erro.** A ADR-004, a ADR-011 e o mapa citavam o diretório dos anexos como caminho de arquivo, com a subpasta `anexos` dentro de `storage/app`.
- **Evidência.** O critério de evidências manda rodar `git log main --oneline -- <caminho>`, e para essa subpasta o comando volta vazio: ela é criada em tempo de execução e nunca entrou no git. O meu script só extraía caminhos com extensão de arquivo e não pegou o caso.
- **Correção.** A citação passou a ser `storage/app`, que tem histórico, com a subpasta descrita em texto. A varredura passou a cobrir todo termo com barra entre crases, e nomes de pacote e de imagem Docker saíram das crases.

## Verificações executadas

Todas as verificações foram rodadas num clone novo, feito a partir da URL pública depois do push, e repetidas a cada nova publicação. Os resultados abaixo valem para o último commit da `main`.

| Verificação | Resultado |
|---|---|
| Clone completo | `--is-shallow-repository` = `false`, com os 163 commits da base mais os commits desta entrega (`git rev-list --count 683762f..main`). |
| `git merge-base --is-ancestor 683762f main` | Saída 0. O HEAD do upstream continuava em `683762f` antes da publicação. |
| `git diff --stat 683762f main -- . ':!docs/adrs' ':!docs/HLD.md' ':!docs/c4' ':!README.md'` | Vazio. `git status --porcelain` também ficou vazio. |
| ADRs | São 15, no padrão `ADR-NNN-...`, numeradas de 001 a 015 sem buracos e com as datas em ordem (de 2019-04-02 a 2023-09-12). Os status são literais do curso, a data está no formato AAAA-MM-DD, e as seções de contexto, opções, decisão, consequências positivas e negativas e evidências estão em todas. |
| Hashes | Todos os hashes citados em ADRs, índice, HLD e artefatos passam em `git cat-file -e` e em `merge-base --is-ancestor`. |
| Caminhos | Todos os caminhos citados entre crases existem no HEAD ou em `git log main -- <caminho>`. |
| Datas | Cada data coincide com um commit ou rastro citado na própria ADR. A conferência foi manual, ADR a ADR. |
| Índice e Mermaid | Cada linha do índice confere com número, título, status, data e link. As 13 setas do Mermaid são exatamente os 13 pares dos metadados, e supersedes e amends aparecem nos dois lados. |
| Descartes | São 14 candidatos com evidência e justificativa pelos 3 Es. Nenhum deles virou ADR. |
| PlantUML 1.2026.10 (jar oficial), `java -jar plantuml.jar -checkonly "docs/c4/*.puml"` | Saída 0, tanto com o glob quanto com os três arquivos explícitos. Um `.puml` quebrado de controle saiu com 200. |
| C4 | Os três arquivos usam `!include <C4/...>`. As 17 relações do C2 têm tecnologia ou protocolo (contadas com `grep -c ^Rel(`; a primeira versão desta tabela dizia 25, um número que escrevi sem conferir), e os 7 serviços do compose aparecem como containers. |
| Fork | Público, com `parent = devfullcycle/mba-ia-desafio-arqueologia-de-decisoes` e branch padrão `main`. O SHA remoto é igual ao testado. |
| Renderização do Mermaid no GitHub | **Confirmada por mim, autor da entrega, no GitHub, em 2026-11-29.** O agente de IA não conseguiu confirmar sozinho: o navegador embutido do ambiente de trabalho também não renderizou o Mermaid do próprio README do projeto mermaid-js ("Unable to render rich display"). A limitação é do ambiente e não pôde ser isolada. O diagrama usa só `flowchart LR`, nós com rótulo entre aspas e setas com rótulo, e foi conferido contra os metadados pelo script. |

## Como conferir esta entrega

Os comandos abaixo repetem o fluxo do avaliador. Rode-os no Git Bash ou num terminal Linux ou macOS. O PlantUML exige Java 11 ou mais recente.

1. Clone o fork completo, sem `--depth`:

   ```bash
   git clone https://github.com/AlexandreJareck/mba-ia-desafio-arqueologia-de-decisoes.git
   cd mba-ia-desafio-arqueologia-de-decisoes
   ```

2. Confira as duas restrições. O primeiro comando deve imprimir `0`, e o segundo não deve listar nada:

   ```bash
   git merge-base --is-ancestor 683762ff17c93179b597bb06c703a80d82d82d06 main; echo $?
   git diff --stat 683762ff17c93179b597bb06c703a80d82d82d06 main -- . ':!docs/adrs' ':!docs/HLD.md' ':!docs/c4' ':!README.md'
   ```

3. Liste as ADRs. Devem aparecer 15 arquivos, de `ADR-001` a `ADR-015`:

   ```bash
   ls docs/adrs/ADR-*.md
   ```

4. Confira os hashes e os caminhos citados. Nenhuma linha começando com `FALTA` deve aparecer:

   ```bash
   for h in $(grep -ohE '`[0-9a-f]{7,40}`' docs/adrs/*.md docs/HLD.md | tr -d '`' | sort -u); do
     git cat-file -e "$h^{commit}" 2>/dev/null || echo "FALTA hash $h"
   done
   for p in $(grep -ohE '`[A-Za-z0-9_.-]+(/[A-Za-z0-9_.-]+)+/?`' docs/adrs/ADR-*.md docs/HLD.md | tr -d '`' | sort -u); do
     [ -n "$(git log main --oneline -1 -- "$p")" ] || echo "FALTA caminho $p"
   done
   ```

5. Baixe o `plantuml.jar` das [releases oficiais do PlantUML](https://github.com/plantuml/plantuml/releases) para a pasta do clone e compile os diagramas. O código de saída deve ser `0`:

   ```bash
   java -jar plantuml.jar -checkonly "docs/c4/*.puml"; echo $?
   ```

6. Abra o [índice no GitHub](https://github.com/AlexandreJareck/mba-ia-desafio-arqueologia-de-decisoes/blob/main/docs/adrs/README.md) para ver o diagrama Mermaid renderizado.

## Limitações conhecidas

- A lista interna do avaliador não é pública. A cobertura de pelo menos 8 decisões dela não pode ser provada antes da avaliação, só argumentada pela matriz.
- A topologia de produção atual não está no repositório. O HLD separa o que é dev (compose) do que as fontes contam sobre produção até 2024.
- As fontes não respondem várias perguntas, todas marcadas como Needs Input. A mais importante é por que a produção foi para a AWS ([ADR-010](docs/adrs/ADR-010-migracao-da-infraestrutura-para-aws.md)).
