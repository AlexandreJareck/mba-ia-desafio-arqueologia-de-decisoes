# Decisões arquiteturais da Horalis (2019–2025)

Este índice reúne as ADRs reconstruídas a partir do código, do histórico do git (base `683762f`) e dos rastros em `contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/`. Todas seguem o formato MADR. Os status estão em inglês, como no curso, e o que as fontes não respondem está marcado como **Needs Input**.

Artefatos de trabalho (não são ADRs):

- [mapa-de-investigacao.md](mapa-de-investigacao.md): a matriz de evidências e os conflitos entre fontes;
- [registro-de-revisao-ia.md](registro-de-revisao-ia.md): as saídas de IA conferidas e os erros encontrados.

## Linha do tempo

| Nº | Título | Status | Data | Link |
|---|---|---|---|---|
| 001 | Monólito Laravel com telas renderizadas em Blade | Accepted | 2019-04-02 | [ADR-001](ADR-001-monolito-laravel-com-blade.md) |
| 002 | Isolamento dos dados com um schema PostgreSQL por clínica | Superseded | 2019-04-02 | [ADR-002](ADR-002-isolamento-por-schema-por-clinica.md) |
| 003 | Lembretes enviados de forma síncrona por um comando agendado no cron | Superseded | 2019-06-04 | [ADR-003](ADR-003-lembretes-sincronos-por-comando-agendado.md) |
| 004 | Anexos guardados no disco local do servidor | Superseded | 2019-06-07 | [ADR-004](ADR-004-anexos-em-disco-local-do-servidor.md) |
| 005 | Fila no Redis com worker dedicado para os lembretes | Accepted | 2020-02-12 | [ADR-005](ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md) |
| 006 | Abstração `CanalLembrete` para os canais de envio de lembretes | Accepted | 2020-03-10 | [ADR-006](ADR-006-interface-canal-lembrete.md) |
| 007 | SMS por provedor externo (Twilio) como canal dos lembretes | Accepted | 2020-03-10 | [ADR-007](ADR-007-sms-via-twilio-para-lembretes.md) |
| 008 | API REST para o app do paciente, versionada na URL (`/api/v1`) e dentro do monólito | Accepted | 2021-02-17 | [ADR-008](ADR-008-api-rest-versionada-na-url.md) |
| 009 | Autenticação da API com tokens opacos do Laravel Sanctum, um por dispositivo | Accepted | 2021-02-17 | [ADR-009](ADR-009-autenticacao-da-api-com-sanctum.md) |
| 010 | Produção sai da VPS única e passa a rodar na AWS com serviços gerenciados | Accepted | 2021-06-07 | [ADR-010](ADR-010-migracao-da-infraestrutura-para-aws.md) |
| 011 | Anexos no S3, entregues por URL pré-assinada de curta duração | Accepted | 2021-08-10 | [ADR-011](ADR-011-anexos-no-s3-com-url-temporaria.md) |
| 012 | Sessões do painel no Redis | Accepted | 2021-08-10 | [ADR-012](ADR-012-sessoes-no-redis.md) |
| 013 | Criptografia de CPF e notas clínicas por campo, com hash com chave para a busca por CPF | Accepted | 2022-05-04 | [ADR-013](ADR-013-criptografia-de-campos-sensiveis.md) |
| 014 | Schema único com `tenant_id` e escopo global na aplicação | Accepted | 2022-05-20 | [ADR-014](ADR-014-schema-unico-com-tenant-id.md) |
| 015 | WhatsApp pela Cloud API da Meta como canal principal dos lembretes, com fallback para SMS | Accepted | 2023-09-12 | [ADR-015](ADR-015-whatsapp-como-canal-principal-com-fallback-sms.md) |

As ADRs `Accepted` continuam vigentes no HEAD. A [ADR-007](ADR-007-sms-via-twilio-para-lembretes.md) e a [ADR-006](ADR-006-interface-canal-lembrete.md) seguem `Accepted`, emendadas pela ADR-015: o SMS virou fallback, e o canal único virou uma cadeia de canais. As `Superseded` ficam no índice como histórico.

## Relações entre as ADRs

O diagrama tem uma seta por par declarado nos metadados. Os pares de substituição e emenda aparecem nas duas ADRs envolvidas. As relações `depends on` e `relates to` estão declaradas na ADR de origem da seta.

```mermaid
flowchart LR
    ADR001["ADR-001 Monólito Laravel + Blade"]
    ADR002["ADR-002 Schema por clínica (Superseded)"]
    ADR003["ADR-003 Lembrete síncrono no cron (Superseded)"]
    ADR004["ADR-004 Anexos em disco local (Superseded)"]
    ADR005["ADR-005 Fila Redis + worker"]
    ADR006["ADR-006 Interface CanalLembrete"]
    ADR007["ADR-007 SMS via Twilio"]
    ADR008["ADR-008 API REST /api/v1"]
    ADR009["ADR-009 Tokens Sanctum"]
    ADR010["ADR-010 Migração para AWS"]
    ADR011["ADR-011 Anexos no S3"]
    ADR012["ADR-012 Sessões no Redis"]
    ADR013["ADR-013 Criptografia por campo"]
    ADR014["ADR-014 Schema único com tenant_id"]
    ADR015["ADR-015 WhatsApp + fallback SMS"]

    ADR005 -->|supersedes| ADR003
    ADR014 -->|supersedes| ADR002
    ADR011 -->|supersedes| ADR004
    ADR015 -->|amends| ADR007
    ADR006 -->|depends on| ADR005
    ADR007 -->|depends on| ADR006
    ADR015 -->|amends| ADR006
    ADR009 -->|depends on| ADR008
    ADR011 -->|depends on| ADR010
    ADR012 -->|depends on| ADR010
    ADR014 -->|depends on| ADR013
    ADR008 -->|relates to| ADR001
    ADR012 -->|relates to| ADR011
```

| Origem | Relação | Destino | Declarado em |
|---|---|---|---|
| ADR-005 | supersedes / superseded by | ADR-003 | ADR-005 e ADR-003 |
| ADR-014 | supersedes / superseded by | ADR-002 | ADR-014 e ADR-002 |
| ADR-011 | supersedes / superseded by | ADR-004 | ADR-011 e ADR-004 |
| ADR-015 | amends / amended by | ADR-007 | ADR-015 e ADR-007 |
| ADR-006 | depends on | ADR-005 | ADR-006 |
| ADR-007 | depends on | ADR-006 | ADR-007 |
| ADR-015 | amends / amended by | ADR-006 | ADR-015 e ADR-006 |
| ADR-009 | depends on | ADR-008 | ADR-009 |
| ADR-011 | depends on | ADR-010 | ADR-011 |
| ADR-012 | depends on | ADR-010 | ADR-012 |
| ADR-014 | depends on | ADR-013 | ADR-014 |
| ADR-008 | relates to | ADR-001 | ADR-008 |
| ADR-012 | relates to | ADR-011 | ADR-012 |

## Needs Input e divergências

- **Needs Input do porquê ou das alternativas.** O caso central é a [ADR-010](ADR-010-migracao-da-infraestrutura-para-aws.md) (migração para a AWS). Também entram a [ADR-003](ADR-003-lembretes-sincronos-por-comando-agendado.md) (alternativas), a [ADR-004](ADR-004-anexos-em-disco-local-do-servidor.md) (motivo e alternativas), a [ADR-007](ADR-007-sms-via-twilio-para-lembretes.md) (outros provedores), a [ADR-008](ADR-008-api-rest-versionada-na-url.md) (abandono do GraphQL planejado em 2019), a [ADR-011](ADR-011-anexos-no-s3-com-url-temporaria.md) e a [ADR-012](ADR-012-sessoes-no-redis.md) (alternativas).
- **Divergência sobre o motivo.** Na [ADR-014](ADR-014-schema-unico-com-tenant-id.md), a ata de 2022-05-20 diz que o motivo é o deploy, e o `#geral` de 2023-10-17 diz que é a economia de RDS. Foi adotada a ata, e a justificativa está na própria ADR.
- **Divergência entre plano e código.** Na [ADR-014](ADR-014-schema-unico-com-tenant-id.md), a ata previa `tenant_id` no payload dos jobs, e `827b1b7` o removeu. O porquê é Needs Input. Na [ADR-015](ADR-015-whatsapp-como-canal-principal-com-fallback-sms.md), o piloto de julho e agosto de 2023 é anterior ao primeiro commit de WhatsApp na `main`, e como o piloto rodou é Needs Input.
- **Divergência de registro.** Na [ADR-003](ADR-003-lembretes-sincronos-por-comando-agendado.md), a autoria e a data do lembrete por e-mail diferem entre o Slack e o commit. Na [ADR-008](ADR-008-api-rest-versionada-na-url.md), o plano GraphQL de 2019 difere do REST decidido em 2021.

## Candidatos avaliados que não viraram ADR

A regra dos 3 Es: uma decisão só vira ADR se for **estrutural** (muda a forma do sistema ou é difícil de reverter), **evidente** (há registro de que foi uma escolha) e **estável** (vigorou tempo suficiente para moldar o sistema). Nenhum item abaixo aparece como ADR, em nenhum status.

| Candidato | Evidência | Estrutural | Evidente | Estável | Por que ficou de fora |
|---|---|---|---|---|---|
| Busca de pacientes com Laravel Scout e Meilisearch | `a08461f`, `0494bd3`, `8629f57`, revertidos em `a9de541`, `307e564` e `c99efbb` (2023-06-06). `contexto/slack/geral.md` de 2023-05-09 a 2023-06-06 | Seria, porque adicionava um serviço | Sim | **Não** | Foi um teste com prazo, "duas semanas e a gente decide" (`[2023-05-09 11:10]`), revertido em três semanas porque "não compensou" (`[2023-06-06 10:30]`). Não chegou a moldar o sistema, e no HEAD não sobra nada dele. |
| Troca do php-cs-fixer pelo Pint | `d179407`, `97ab0bf`. `contexto/slack/geral.md`, `[2023-01-10 10:00]` | **Não** | Sim | Sim | É ferramenta de formatação de código. Não muda componente, fluxo, dado nem interface. |
| Upgrades de framework (Laravel 6, 8, 9 e 10, PHP 7.4 a 8.2) | `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`. `contexto/slack/arquitetura.md`, `[2023-07-05 10:00]` | **Não** | Sim | Sim | É manutenção dentro da [ADR-001](ADR-001-monolito-laravel-com-blade.md), sem alternativas em disputa. Beatriz perguntou se "a api não mudou nada pra fora" (`[2023-07-05 10:04]`), e Rafael respondeu "nada, só dependência" (`[10:05]`). |
| Ajuste de `$timeout`, `$tries` e `$backoff` do job e do worker | `83763e2`. `contexto/slack/arquitetura.md`, `[2024-03-12 09:50]` a `[2024-03-13 11:20]` | **Não** | Sim | Sim | É ajuste de parâmetros operacionais da fila da [ADR-005](ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md), reversível ao trocar números. Não muda a estrutura. |
| Remoção do canal de e-mail (`EmailCanal`) | `5b4aca3` (2023-12-05). `ecca671` e `16d93d2` já o tinham tirado do padrão | **Não** | **Não** | n/a | É limpeza de código que já não estava na cadeia de canais, a consequência de [ADR-007](ADR-007-sms-via-twilio-para-lembretes.md) e [ADR-015](ADR-015-whatsapp-como-canal-principal-com-fallback-sms.md). Nenhum rastro trata isso como escolha. |
| Hotfix dos lembretes 3h adiantados (UTC × America/Sao_Paulo) | `81c9949`. `contexto/slack/geral.md`, `[2022-11-08 21:12]` a `[2022-11-09 09:25]` | **Não** | Sim | Sim | É correção de bug introduzido na reescrita da unificação. Não houve escolha entre alternativas de arquitetura. |
| "Próximos passos" de 2019: API GraphQL e agenda num microsserviço em 2020 | `docs/ARQUITETURA.md` (`fd9a487` e `dd800dc`) | Seria | **Não** | **Não** | Eram intenções escritas, nunca implementadas. O HEAD é um monólito com REST ([ADR-001](ADR-001-monolito-laravel-com-blade.md), [ADR-008](ADR-008-api-rest-versionada-na-url.md)). |
| Sessão e cache em arquivo (2019) | `c5c258b`. `docs/ARQUITETURA.md` ("Autenticação") | Sim | **Não** | Sim | Era o padrão do skeleton do Laravel, sem registro de escolha. A mudança para Redis é a [ADR-012](ADR-012-sessoes-no-redis.md). |
| Ajustes do ambiente de desenvolvimento: entrypoint que roda migrate e seed, s3mock no lugar do MinIO, remoção do mailhog, imagens com tag fixa | `eff7ee9`, `23ac85a`, `9ca4b39`, `989d7cc`. `contexto/slack/arquitetura.md`, `[2025-03-11 15:00]` | **Não** | Sim | Sim | Só afetam o `docker-compose.yml` de desenvolvimento, não a arquitetura do sistema em produção. |
| Adoção do Sentry para erros | `2bc64ae` (2019-09-10, "sentry"), `4e03756` (sentry-laravel 4) | **Não** | **Não** | Sim | Nenhum rastro registra uma escolha ou alternativas, só o commit. É uma integração por SDK no `app/Exceptions/Handler.php`, que pode ser trocada sem mudar a forma do sistema. O Sentry aparece no HLD e no C4 como sistema externo atual, sem ADR. |
| Eventos de domínio e listeners (`AgendamentoStatusAlterado`, log de status, aviso à lista de espera) | `8aad4ed`, `9c5c3ab`, `3f24942` | **Não** | **Não** | Sim | É organização interna do código do monólito, com listeners síncronos e sem novo container, fila ou integração. Nenhum rastro discute a escolha. |
| Scheduler em contêiner próprio no lugar do cron do servidor | `d93c79b` (2021-06-15), `cad4e26` (remove `scripts/crontab`) | **Não** | **Não** | Sim | Muda como o mesmo `schedule:run` e `schedule:work` é empacotado no compose, não o que o sistema faz. Nenhum rastro discute o assunto. Pode ter feito parte da ida para a AWS, mas isso é Needs Input na [ADR-010](ADR-010-migracao-da-infraestrutura-para-aws.md). |
| Hospedagem numa VPS única contratada pelo Rafael (2019) | `contexto/atas/2019-04-02-kickoff-tecnico.md`, §2, "Outros pontos de stack". Fim em `contexto/slack/arquitetura.md`, `[2021-06-07 09:35]`, e `cad4e26` ("remove script de deploy da vps") | Sim | **Não** | Sim | A ata registra a VPS como fato operacional ("Hospedagem: uma VPS contratada pelo Rafael; ele cuida do servidor e dos backups"), numa lista de itens sem motivo nem alternativa, ao contrário da stack e do isolamento, que na mesma ata aparecem como "Decidido" com a alternativa descartada. Diferente da [ADR-004](ADR-004-anexos-em-disco-local-do-servidor.md), não deixou desenho próprio no código da aplicação, só um script de deploy. Todo o ciclo de vida da VPS, das limitações à substituição, já está registrado como contexto na [ADR-010](ADR-010-migracao-da-infraestrutura-para-aws.md). |
| Log do tempo de cada schema no `tenants:migrate` | `d2bbdab`. `contexto/slack/arquitetura.md`, `[2022-04-20 11:30]` | **Não** | Sim | **Não** | Foi uma ação de postmortem de observabilidade, removida junto com o comando em `827b1b7` dois meses depois. |
