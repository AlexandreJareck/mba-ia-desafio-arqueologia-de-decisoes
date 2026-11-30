# Mapa de investigação (matriz de evidências)

Artefato intermediário, não é ADR. A base fixa é o commit `683762ff17c93179b597bb06c703a80d82d82d06`. Todo o histórico investigado é ancestral dele (163 commits, de 2019-04-01 a 2025-11-18, mais os dois commits de 2026 com o export e o enunciado). Os carimbos dos commits estão em `-03:00`. Nenhum commit de decisão cai perto da meia-noite, exceto `81c9949` (2022-11-08T23:40), que é um descarte.

Ordem de leitura das fontes: `contexto/LEIA-ME.md`, as atas, o e-mail, `contexto/slack/arquitetura.md`, `contexto/slack/geral.md`, `docs/ARQUITETURA.md`, o postmortem, `git log --reverse --name-status`, o `git show` dos commits candidatos e, por fim, o código e o `docker-compose.yml` no HEAD.

Limitações das fontes, segundo o LEIA-ME:

- O export é de 2026 e está incompleto, porque houve conversas em call e DM.
- O `#geral` só tem mensagens de 2022 em diante.
- Mensagem de chat é memória de quem escreveu.
- O `docs/ARQUITETURA.md` é de julho de 2019 e está desatualizado em quase tudo o que diz sobre a infraestrutura.

## Candidatos que viraram ADR

Os 3 Es são: estrutural (S), evidente (E) e estável (T).

| ADR | Decisão | Primeiro registro | Commits de implementação | Arquivos | Porquê (rastro) | Alternativas (rastro) | Estado no HEAD | 3 Es |
|---|---|---|---|---|---|---|---|---|
| 001 | Monólito Laravel com Blade | `c5c258b` 2019-04-01, ata de 2019-04-02 | c5c258b, 92b00f0 | resources/views/, routes/web.php | ata 2019-04-02 §2 | Node + React (ata) | vigente | S E T |
| 002 | Um schema por clínica | ata 2019-04-02 §3 | 3b304c1, 7a4da6a, 797ec44, 47031f4 | app/Http/Middleware/DefinirSchemaTenant.php (removido), database/migrations/tenant/ | ata 2019-04-02 §3, ARQUITETURA.md | `clinica_id` (ata) | removido em 827b1b7 | S E T (3 anos) |
| 003 | Lembrete enviado de forma síncrona pelo comando no cron | ata 2019-04-02 ("comando agendado no cron") | 2187466 (2019-06-04) | app/Console/Commands/EnviarLembretes.php (removido) | ARQ `[2019-06-03 15:42]` "por enquanto síncrono mesmo, são 3 clínicas" | Needs Input | substituído em d79772d | S E T (8 meses) |
| 004 | Anexos no disco local (`storage/app` (subpasta `anexos`, criada em tempo de execução e não versionada)) | 33e9bfb (2019-06-07) | 33e9bfb | config/filesystems.php, app/Http/Controllers/AnexoController.php | Needs Input | Needs Input | removido em d7a7363 | S E T (2 anos) |
| 005 | Fila Redis e worker dedicado para os lembretes | ARQ `[2020-02-11 09:14]` | e4cf1d5, 2fb26b9, d79772d, 8142e75 | app/Jobs/EnviarLembreteAgendamento.php, app/Console/Commands/EnfileirarLembretes.php, docker-compose.yml | ARQ 2020-02-11/12 | database, SQS, só `withoutOverlapping` | vigente | S E T |
| 006 | Interface `CanalLembrete` | ARQ `[2020-03-10 10:24]` | 850b301 | app/Lembretes/CanalLembrete.php | ARQ 2020-03-10 10:22-10:27 | job chamando o Twilio direto (ARQ 10:24) | vigente | S E T |
| 007 | SMS (Twilio) como canal dos lembretes | ARQ `[2020-03-10 10:02]` | 8aad430, ecca671 | app/Lembretes/Canais/SmsTwilio.php, config/lembretes.php | ARQ 2020-03-10 | só e-mail com texto melhor, WhatsApp | vigente como fallback (emendado) | S E T |
| 008 | API REST versionada na URL (`/api/v1`) no monólito | ARQ `[2021-02-17 10:00]` | 4381c6b, e75f608, c1f87bc, 5d1b376, b267361 | routes/api.php, app/Http/Controllers/Api/V1/ | ARQ 2021-02-17 | versão no header. GraphQL no plano de 2019 | vigente | S E T |
| 009 | Tokens opacos do Sanctum, um por dispositivo | ARQ `[2021-02-17 10:20]` | 4381c6b, e75f608 | config/sanctum.php, app/Http/Controllers/Api/V1/AuthController.php | ARQ 2021-02-17 | JWT tymon/jwt-auth | vigente | S E T |
| 010 | Produção sai da VPS e vai para a AWS (RDS, ElastiCache) | 69b2887 (2021-05-11) | 69b2887, cad4e26, d93c79b | scripts/deploy.sh (removido), app/Http/Middleware/TrustProxies.php | **Needs Input** | **Needs Input** | vigente (postmortem 2022) | S E T |
| 011 | Anexos no S3 com URL temporária | ARQ `[2021-08-10 10:40]` | 72295a3, 1eec607, 220dd2e | app/Anexos/ArmazenamentoAnexos.php | ARQ 2021-08-10 | Needs Input | vigente | S E T |
| 012 | Sessões no Redis | ARQ `[2021-08-10 10:46]` | 4e96d46 | config/session.php | ARQ 2021-08-10 | Needs Input | vigente | S E T |
| 013 | Criptografia de CPF e notas clínicas por campo, com `cpf_hash` | e-mail 2022-05-03 | 1be1d22, 98ff77d, 1896d92, 0b019de | app/Criptografia/HashCpf.php, app/Models/Paciente.php | e-mail da DPO | só a criptografia em repouso do RDS | vigente | S E T |
| 014 | Schema único com `tenant_id` e escopo global | postmortem 2022-04-14 (ação) | 396964c, e75b0d0, 08fab1a, f60eb60, f61f605, 827b1b7, 9356b12 | app/Tenancy/BelongsToTenant.php, app/Http/Middleware/IdentificarTenant.php | ata 2022-05-20 (**divergência**: GER `[2023-10-17 15:00]`) | paralelizar, banco por clínica, RLS | vigente | S E T |
| 015 | WhatsApp Cloud API como canal principal, com fallback para SMS | ARQ `[2020-03-10 10:22]` ("um dia vai ter WhatsApp") | 174d1ba, e1dc55f, 16d93d2, 0e38e8f | app/Lembretes/CanalComFallback.php, app/Lembretes/Canais/WhatsAppCloud.php | GER 2023-09-12 | só SMS, BSP | vigente | S E T |

## Candidatos descartados

A justificativa de cada descarte, pelos 3 Es, está no [índice](README.md#candidatos-avaliados-que-não-viraram-adr).

| Candidato | Evidência | Classificação |
|---|---|---|
| POC de busca com Scout e Meilisearch | a08461f, 0494bd3, 8629f57, revertidos em a9de541, 307e564 e c99efbb. GER 2023-05-09 a 2023-06-06 | não estável |
| Pint no lugar do php-cs-fixer | d179407, 97ab0bf. GER 2023-01-10 | não estrutural |
| Upgrades de Laravel e PHP | 5f57d55, 2069974, 9cae2ef, 40d1dc9 | não é escolha de arquitetura |
| Timeout, tries e backoff dos jobs | 83763e2. ARQ 2024-03-12 | ajuste de parâmetro |
| Remoção do `EmailCanal` | 5b4aca3 | limpeza de código sem uso |
| Hotfix de fuso dos lembretes | 81c9949. GER 2022-11-08 | correção de bug |
| GraphQL e microsserviço de agenda ("Próximos passos" de 2019) | docs/ARQUITETURA.md (dd800dc) | nunca implementado |
| Sessão em arquivo e cache em arquivo (2019) | c5c258b, docs/ARQUITETURA.md | padrão do framework, não houve escolha |
| Ajustes do ambiente de desenvolvimento (entrypoint, s3mock no lugar do MinIO, remoção do mailhog) | eff7ee9, 23ac85a, 9ca4b39 | só desenvolvimento |
| Log por schema no `tenants:migrate` | d2bbdab | mitigação temporária, removida em 827b1b7 |
| Adoção do Sentry | 2bc64ae | sem rastro de escolha, SDK substituível |
| Hospedagem numa VPS única (2019) | ata do kickoff §2, cad4e26. ARQ 2021-06-07 | registrada sem escolha nem alternativa; ciclo coberto pela ADR-010 |
| Eventos de domínio e listeners | 8aad4ed, 9c5c3ab, 3f24942 | organização interna |
| Scheduler em contêiner próprio | d93c79b | empacotamento, sem rastro |

## Conflitos entre fontes e entre fonte e código

1. **Motivo da unificação.** A ata de 2022-05-20 diz deploy: "Não foi motivo da escolha" a economia. O GER `[2023-10-17 15:00]`, da Helena, e o `[15:04]`, do Thiago, dizem economia de RDS. Adotada a ata. Ver ADR-014.
2. **Autoria e data do lembrete por e-mail.** O ARQ `[2019-06-03 15:40]` tem a Juliana anunciando "lembrete por e-mail pronto". O commit `2187466` é do Rafael e de 2019-06-04. A divergência é de autoria e data, não de motivo. A data adotada é a do commit. Ver ADR-003.
3. **`docs/ARQUITETURA.md` (2019) contra o HEAD.** O documento ainda descreve schema por clínica, disco local, sessão em arquivo, e-mail síncrono, `scripts/deploy.sh`, mailhog e "pacientes não acessam o sistema". Tudo isso mudou. O HLD segue o HEAD.
4. **S3 local de desenvolvimento.** O ARQ `[2021-08-10 11:12]` fala em "minio no compose de dev". No HEAD, o serviço `s3` é `adobe/s3mock:4.7.0`, desde o `23ac85a`.
5. **Topologia de produção.** O postmortem de 2022 cita duas instâncias atrás de balanceador, RDS, ElastiCache e Sentry. O repositório só tem o compose de desenvolvimento. A produção atual não pode ser verificada no HEAD e é tratada como lacuna no HLD.
