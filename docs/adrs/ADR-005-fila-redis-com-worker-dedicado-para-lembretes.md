# ADR-005: Fila no Redis com worker dedicado para os lembretes

- **Status:** Accepted
- **Data:** 2020-02-12
- **Decisores:** Rafael Lima, Marcos Teixeira, Juliana Prado
- **Relações:**
  - Supersedes [ADR-003](ADR-003-lembretes-sincronos-por-comando-agendado.md).

## Contexto

A Clínica Movimento reclamou de lembretes repetidos. A execução de `lembretes:enviar` passou a levar 14 minutos, e o cron chamava o comando a cada 10, então duas execuções pegavam os mesmos agendamentos. O envio era síncrono, com uma conexão SMTP por e-mail (`contexto/slack/arquitetura.md`, `[2020-02-11 09:14]` a `[09:22]`).

## Opções consideradas

1. **Só `withoutOverlapping` no schedule.** "Resolve a duplicação, não o tempo", porque os lembretes atrasam (`[2020-02-11 09:31]`). A opção foi mantida como complemento, não como solução (`[09:33]`).
2. **Fila com driver `database`.** É o mais fácil, porque só precisa da tabela `jobs`. Rafael a rejeitou: o worker faria polling e lock na tabela "o tempo todo", o que pesaria no Postgres, "que já fica apertado na VPS de tarde". Além disso, havia a dúvida sobre em qual schema a tabela ficaria (`[2020-02-12 10:15]` e `[10:16]`).
3. **Amazon SQS.** "A gente nem tá na aws", e "não vou abrir conta na aws só pra ter fila. se um dia a gente for pra lá a gente revê" (`[10:18]` e `[10:19]`).
4. **Redis com worker em container separado** (`[10:21]` a `[10:23]`).

## Decisão

Opção 4, mais o `withoutOverlapping`: "fechado: redis + worker dedicado" (`[2020-02-12 10:25]`). Como ficou:

- o comando vira `lembretes:enfileirar` e só despacha um job por lembrete;
- o job `EnviarLembreteAgendamento` vai para a fila `notificacoes`, separada da `default` "pq vai ter outras coisas lá" (`[10:26]`);
- há uma trava por agendamento no cache para não despachar o mesmo lembrete duas vezes (`[10:28]` e `[10:29]`, commit `8142e75`).

A implementação foi de 2020-02-12 a 2020-02-27: `e4cf1d5` (Redis e worker no compose), `2fb26b9` (job), `d79772d` (o comando vira `enfileirar`) e `8142e75` (deduplicação). Foi para produção em 2020-02-17 (`[2020-02-17 09:40]`).

## Consequências

### Positivas

- "O enfileirar tá rodando em 3 segundos agora" (`[2020-02-17 11:20]`), e não houve mais reclamação de duplicados (`[2020-02-18 09:05]`).
- Durante o incidente de 2022-04-12, os jobs ficaram no Redis e foram reprocessados com `queue:retry` (`docs/postmortems/2022-04-12-deploy-travado.md`, "O que funcionou").
- No HEAD: `QUEUE_CONNECTION=redis`, `withoutOverlapping()` em `app/Console/Kernel.php`, `Cache::add` em `app/Console/Commands/EnfileirarLembretes.php` e o serviço `worker` com `queue:work redis --queue=notificacoes,default` no `docker-compose.yml`.

### Negativas

- Passam a existir mais dois componentes para operar: o Redis e o worker.
- Timeouts incoerentes entre o job e o worker causaram jobs presos e SMS repetidos em 2024-03 (`[2024-03-12 09:50]` a `[09:52]`). O ajuste em `83763e2` é tratado como parâmetro, não como nova decisão (ver o [índice](README.md)).

## Evidências

- Commits: `e4cf1d5`, `2fb26b9`, `d79772d`, `8142e75`, `6252025` (tabela de failed jobs).
- Arquivos: `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php`, `app/Console/Kernel.php`, `config/queue.php`, `docker-compose.yml`.
- Rastros: `contexto/slack/arquitetura.md` (2020-02-11 a 2020-02-18) e `docs/postmortems/2022-04-12-deploy-travado.md`.
