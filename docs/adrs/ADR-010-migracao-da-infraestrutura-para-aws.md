# ADR-010: Produção sai da VPS única e passa a rodar na AWS com serviços gerenciados

- **Status:** Accepted
- **Data:** 2021-06-07
- **Decisores:** **Needs Input.** As fontes só registram que Rafael Lima anunciou a conclusão.
- **Relações:** nenhuma declarada nesta ADR. A [ADR-011](ADR-011-anexos-no-s3-com-url-temporaria.md) e a [ADR-012](ADR-012-sessoes-no-redis.md) declaram `depends on` esta.

## Contexto

Desde 2019, produção rodava numa única VPS com nginx, PHP-FPM, PostgreSQL e cron no mesmo servidor, e o deploy era feito por `scripts/deploy.sh` (`docs/ARQUITETURA.md`, "Infraestrutura", e o commit `48fa4b5`). Em 2020, ao escolher a fila, Rafael não quis abrir conta na AWS "só pra ter fila. se um dia a gente for pra lá a gente revê" (`contexto/slack/arquitetura.md`, `[2020-02-12 10:19]`).

## Opções consideradas

**Needs Input.** Nenhuma fonte registra a discussão que levou à migração. Falta saber:

- quais alternativas foram avaliadas (continuar na VPS, VPS maior, outro provedor de nuvem);
- qual problema motivou a mudança. O disco da VPS chegou a 85% em 2020-05 (`[2020-05-06 14:20]`), mas nenhuma fonte liga isso à migração, e não adoto essa ligação.

## Decisão

Produção passa para a AWS. A data é a do registro: "a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache, aplicação e worker rodando lá. a VPS desliga dia 30" (`contexto/slack/arquitetura.md`, `[2021-06-07 09:35]`, Rafael Lima). O LEIA-ME avisa que há decisões que "aparecem só depois de tomadas". Este é um desses casos: a data exata da decisão não pode ser recuperada, e por isso usei a do primeiro rastro escrito.

Commits:

- ligado explicitamente à saída da VPS: `cad4e26` (2021-06-08, "remove script de deploy da vps"), que apaga `scripts/deploy.sh`, `scripts/crontab` e `scripts/supervisor/horalis-worker.conf`;
- próximos no tempo, mas sem ligação declarada com a AWS em nenhuma fonte: `69b2887` (2021-05-11, "configuração para rodar atrás do load balancer", `TrustProxies` e `.env.example`) e `d93c79b` (2021-06-15, scheduler em contêiner próprio no compose de desenvolvimento). **Needs Input:** falta saber se esses dois commits fazem parte da migração.

O postmortem de 2022 descreve o estado que resultou: Postgres gerenciado (RDS) com uma instância, duas instâncias da aplicação atrás de um balanceador, um contêiner de worker, ElastiCache para fila e sessões, Sentry e deploy por pipeline (`docs/postmortems/2022-04-12-deploy-travado.md`, "Contexto da infraestrutura").

**Needs Input:** o porquê da migração não está em nenhum rastro.

## Consequências

### Positivas

- Fato registrado depois da migração: a segunda instância da aplicação subiu atrás de um balanceador em 2021-08-09 (`[2021-08-10 09:12]`), o que levou às [ADR-011](ADR-011-anexos-no-s3-com-url-temporaria.md) e [ADR-012](ADR-012-sessoes-no-redis.md). As fontes não dizem que a migração foi feita para permitir isso.
- O banco passa a ter criptografia de disco gerenciada (`contexto/emails/2022-05-03-dpo-criptografia.md`, item 2).

### Negativas

- O limite de conexões do RDS "já é uma preocupação hoje" (`contexto/atas/2022-05-20-reuniao-tenancy.md`, opção b).
- Há manutenção do provedor com indisponibilidade agendada, por exemplo a de 2024-02 (`[2024-02-07 09:40]`).
- **Needs Input:** não há registro de custo nem de comparação com a VPS antes da migração.

## Evidências

- Commits: `69b2887`, `cad4e26`, `d93c79b`, `48fa4b5` (script de deploy na VPS, que é o estado anterior).
- Arquivos: `app/Http/Middleware/TrustProxies.php`, `scripts/deploy.sh` (existe de `48fa4b5` a `cad4e26`), `docker-compose.yml`.
- Rastros: `contexto/slack/arquitetura.md` (2020-02-12 10:19, 2021-06-07 09:35, 2021-08-10 09:12) e `docs/postmortems/2022-04-12-deploy-travado.md`.
