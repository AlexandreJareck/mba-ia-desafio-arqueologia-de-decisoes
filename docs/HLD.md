# HLD: Horalis no estado atual (HEAD)

Este documento descreve o sistema como ele está no HEAD do repositório. A base conferida é `683762f`, e o último commit de código é `989d7cc`, de 2025-11-18. Toda afirmação foi conferida no código, na configuração ou no `docker-compose.yml`. O `docs/ARQUITETURA.md` (2019) **não** descreve o sistema atual: schema por clínica, disco local, sessão em arquivo, e-mail síncrono, `scripts/deploy.sh` e mailhog já não existem. As decisões que explicam como o sistema chegou aqui estão no [índice de ADRs](adrs/README.md). Os diagramas estão em [`c4/`](c4/).

**Limite das evidências.** O repositório só contém o ambiente de **desenvolvimento**, no `docker-compose.yml`. Os últimos registros sobre produção são o postmortem de 2022-04 e mensagens do Slack até 2024: AWS com RDS, ElastiCache, S3, duas instâncias atrás de um balanceador, worker em contêiner, Sentry e pipeline de deploy. Nada disso pode ser verificado no HEAD. Onde este documento fala de produção, cita a fonte e a trata como **não confirmada no estado atual**. A ida para a AWS está na [ADR-010](adrs/ADR-010-migracao-da-infraestrutura-para-aws.md), cujo porquê é Needs Input.

## 1. Objetivo técnico

O Horalis é um SaaS de agendamento para clínicas. O enunciado do desafio (README do commit base, linha 3) diz que o Horalis "hoje atende centenas" de clínicas, e o `#geral` de 2025-02-03 registra 900 clínicas ativas. O sistema precisa:

- oferecer à equipe da clínica (admin, recepção e profissional) um painel web de agenda, pacientes, anexos e lista de espera;
- oferecer ao app do paciente uma API estável para ver horários livres, marcar, reagendar, listar e cancelar;
- enviar lembretes de consulta automaticamente, cerca de 24h antes, por WhatsApp ou SMS;
- manter os dados de cada clínica isolados e os dados sensíveis (CPF e notas clínicas) criptografados.

## 2. Arquitetura geral

O Horalis é um **monólito Laravel 10 em PHP 8.2** ([ADR-001](adrs/ADR-001-monolito-laravel-com-blade.md)). O mesmo código roda em três processos: a aplicação web (PHP-FPM atrás do nginx), o worker de filas e o scheduler. Os dados ficam num **PostgreSQL** com **schema único e `tenant_id`** ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id.md)). O **Redis** guarda filas, sessões e cache ([ADR-005](adrs/ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md), [ADR-012](adrs/ADR-012-sessoes-no-redis.md)), e o **S3** guarda os anexos ([ADR-011](adrs/ADR-011-anexos-no-s3-com-url-temporaria.md)).

Containers no HEAD, conforme o `docker-compose.yml` e o [C2](c4/horalis-c2.puml):

| Container (C4) | Serviço no compose | Tecnologia | Papel |
|---|---|---|---|
| Servidor web | `nginx` | `nginx:1.27.5-alpine` | Porta 8080, serve `public/`, FastCGI para `app:9000`, gzip, `client_max_body_size 20M` (`docker/nginx/default.conf`). |
| Aplicação web | `app` | `php:8.2.34-fpm-bookworm` (`docker/Dockerfile`) | Painel Blade e API `/api/v1`. Em dev, o entrypoint espera o Postgres e roda `migrate` e `db:seed`. |
| Worker de filas | `worker` | mesma imagem | `php artisan queue:work redis --queue=notificacoes,default --tries=3 --timeout=60`. |
| Scheduler | `scheduler` | mesma imagem | `php artisan schedule:work`, que roda `lembretes:enfileirar` a cada 10 minutos com `withoutOverlapping()`. |
| Banco de dados | `postgres` | `postgres:16.15-alpine` | Banco `horalis`. `docker/postgres/criar-banco-testes.sql` cria o banco de testes. |
| Redis | `redis` | `redis:7.2.16-alpine` | Fila, sessão, cache e travas. |
| Armazenamento de anexos | `s3` | `adobe/s3mock:4.7.0` em dev, S3 em produção (ADR-011) | Bucket `horalis-anexos`. |

Sistemas externos ([C1](c4/horalis-c1.puml)):

- **App do paciente**: cliente da API. O funcionamento interno está fora do escopo.
- **WhatsApp Cloud API (Meta)** e **Twilio (SMS)**: canais de lembrete ([ADR-015](adrs/ADR-015-whatsapp-como-canal-principal-com-fallback-sms.md), [ADR-007](adrs/ADR-007-sms-via-twilio-para-lembretes.md)).
- **Sentry**: exceções, via o pacote Composer sentry/sentry-laravel ^4.1.

Não há servidor de e-mail na arquitetura atual. O canal de e-mail dos lembretes foi removido (`5b4aca3`), o mailhog saiu do compose (`9ca4b39`) e o `.env.example` usa `MAIL_MAILER=log`.

## 3. Componentes

Os componentes do container da aplicação estão no [C3](c4/horalis-c3.puml).

| Componente | Código | Responsabilidade |
|---|---|---|
| Controllers do painel | `app/Http/Controllers/{Agenda,Agendamento,Paciente,Profissional,ListaEspera,Anexo}Controller.php`, `app/Http/Controllers/Auth/LoginController.php`, `resources/views/` | Telas Blade de agenda do dia, novo agendamento e mudança de status, pacientes (cadastro, ficha, busca por nome e por CPF), profissionais, lista de espera e anexos. |
| Controllers da API v1 | `app/Http/Controllers/Api/V1/`, `app/Http/Resources/AgendamentoResource.php` | Token, horários livres, agendamentos (listar, criar ou reagendar, cancelar) ([ADR-008](adrs/ADR-008-api-rest-versionada-na-url.md)). |
| Autenticação | `config/auth.php` (guard `web` por sessão), pacote laravel/sanctum | Equipe por e-mail e senha com sessão. Paciente por token opaco por dispositivo ([ADR-009](adrs/ADR-009-autenticacao-da-api-com-sanctum.md)). |
| Tenancy | `app/Http/Middleware/IdentificarTenant.php`, `app/Tenancy/{TenantContext,BelongsToTenant,TenantScope}.php` | Define a clínica pelo `tenant_id` do usuário autenticado (membro da equipe ou paciente dono do token), aplica o escopo global e preenche `tenant_id` na criação ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id.md)). |
| Disponibilidade | `app/Agenda/Disponibilidade.php` | Horários livres por faixa semanal, conflitos, bloqueios e feriados (`config/feriados.php`). É usado pelo painel e pela API (`e3b2252`, `8cd4f7d`). |
| Anexos | `app/Anexos/ArmazenamentoAnexos.php` | Upload para o disco `s3` e URL temporária de 10 minutos ([ADR-011](adrs/ADR-011-anexos-no-s3-com-url-temporaria.md)). |
| Criptografia de campos | casts `encrypted` em `Paciente::cpf` e `Agendamento::notas_clinicas`, `app/Criptografia/HashCpf.php` | Criptografia por campo e HMAC-SHA256 do CPF ([ADR-013](adrs/ADR-013-criptografia-de-campos-sensiveis.md)). |
| Eventos | `app/Events/AgendamentoStatusAlterado.php`, `app/Listeners/{RegistrarMudancaDeStatus,AvisarListaEspera}.php` | Registra no log as mudanças de status. No cancelamento, marca `avisado_em` nas entradas da lista de espera do mesmo dia. Os listeners são síncronos. |
| Lembretes | `app/Console/Commands/EnfileirarLembretes.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Lembretes/` | Seleção, enfileiramento e envio pela cadeia `whatsapp > sms` ([ADR-005](adrs/ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md), [ADR-006](adrs/ADR-006-interface-canal-lembrete.md), [ADR-015](adrs/ADR-015-whatsapp-como-canal-principal-com-fallback-sms.md)). |
| Comandos de operação | `app/Console/Commands/RelatorioFaltas.php` (`relatorios:faltas`), `app/Console/Commands/CriptografarDadosPacientes.php` (`pacientes:criptografar`) | Taxa de faltas por profissional no mês. Conversão de dados legados para a forma criptografada. |
| Tratamento de erros | `app/Exceptions/Handler.php` | `Integration::captureUnhandledException` envia as exceções para o Sentry. |

## 4. Fluxo de requisição

**Painel.** Navegador → nginx → PHP-FPM → grupo `web`: cookies criptografados, sessão no Redis e CSRF → `auth` → `tenant` (`IdentificarTenant`) → controller → models com `TenantScope` → PostgreSQL → view Blade.

Exemplo de marcação: o `AgendamentoController::store` valida o horário com `Disponibilidade` e cria o agendamento com `tenant_id`. Na mudança de status, `alterarStatus` dispara `AgendamentoStatusAlterado`.

**API do app.** App → nginx → grupo `api`, com `throttle` de 60 req/min por usuário ou IP (`RouteServiceProvider`).

- `POST /api/v1/auth/token`: recebe e-mail, senha, slug da clínica e dispositivo. Define o tenant pelo slug, confere a senha do paciente e devolve o token Bearer.
- As demais rotas passam por `auth:sanctum` (token em `personal_access_tokens`) e por `tenant`, que identifica a clínica pelo paciente dono do token (`9356b12`).
- `POST /agendamentos` abre uma transação com `lockForUpdate` no profissional, confere o conflito (responde 409 se o horário foi ocupado) e o horário livre (422), cria o agendamento e, quando há `reagendar_de`, cancela o anterior.

**Lembretes, assíncronos.** O scheduler roda `lembretes:enfileirar` a cada 10 minutos. Para cada tenant, ele calcula o "agora" no fuso da clínica (`Tenant::agora()`, desde `81c9949`) e seleciona os agendamentos `agendado` ou `confirmado` sem `lembrete_enviado_em` nas próximas 24h. Cada um recebe uma trava `Cache::add` de 1h e um job `EnviarLembreteAgendamento` na fila `notificacoes`. O worker executa o job: ignora agendamentos inativos ou já lembrados, monta a mensagem (com o link de teleconsulta, se houver), chama o `CanalComFallback` (WhatsApp, se `aceita_whatsapp` e houver telefone; senão, ou se falhar, SMS) e grava `lembrete_enviado_em`.

**Anexo.** O upload (`POST /agendamentos/{id}/anexos`, até 10 MB, pdf, jpg, png ou txt) grava em `tenants/{tenant}/agendamentos/{id}/{uuid}.{ext}` no S3. O download (`GET /anexos/{id}`) confere a sessão e o tenant e redireciona para a URL pré-assinada.

## 5. Modelo de dados

O PostgreSQL usa o schema `public` ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id.md)). As migrations estão em `database/migrations/`.

| Tabela | Campos principais | Observações |
|---|---|---|
| `tenants` | `nome`, `slug`, `timezone` | A coluna `schema` foi removida em 2022-06-28. |
| `users` | `tenant_id`, `name`, `email`, `password`, `papel` (`admin`, `recepcao`, `profissional`) | Equipe da clínica. |
| `profissionais` | `tenant_id`, `nome`, `especialidade`, `registro`, `ativo` | |
| `servicos` | `tenant_id`, `nome`, `duracao_minutos` | |
| `disponibilidades` | `tenant_id`, `profissional_id`, `dia_semana`, `hora_inicio`, `hora_fim` | |
| `bloqueios` | `tenant_id`, `profissional_id` (nulo para a clínica toda), `data`, `data_fim`, `motivo` | |
| `pacientes` | `tenant_id`, `nome`, `cpf` (**criptografado**), `cpf_hash`, `telefone`, `email` (único por tenant), `data_nascimento`, `senha` (hash, para o app), `aceita_whatsapp` | |
| `agendamentos` | `tenant_id`, `paciente_id`, `profissional_id`, `servico_id`, `inicio`, `fim`, `status` (`agendado`, `confirmado`, `cancelado`, `faltou`, `realizado`), `notas_clinicas` (**criptografado**), `link_teleconsulta`, `convenio`, `lembrete_enviado_em` | |
| `anexos` | `tenant_id`, `agendamento_id`, `caminho` (chave no S3), `nome_original`, `tipo`, `tamanho` | |
| `lista_espera` | `tenant_id`, `paciente_id`, `profissional_id`, `servico_id`, `data_desejada`, `observacao`, `avisado_em` | |
| `personal_access_tokens` | `tokenable`, `name` (dispositivo), `token` (hash), `last_used_at`, `expires_at` | Sanctum. |
| `failed_jobs`, `password_resets` | | Do framework. |

Fora do banco ficam a fila, as sessões e o cache (Redis) e os arquivos dos anexos (S3).

## 6. Interfaces públicas

**Painel web** (`routes/web.php`, sessão):

- `GET /health` (público);
- `GET|POST /login` e `POST /logout`;
- `/agenda`;
- `/agendamentos/novo`, `POST /agendamentos` e `PATCH /agendamentos/{id}/status`;
- `POST /agendamentos/{id}/anexos` e `GET /anexos/{id}`;
- `/pacientes`, `/pacientes/busca` (por CPF), `/pacientes/{id}` e `POST /pacientes`;
- `/profissionais` e `/lista-espera`.

**API REST v1** (`routes/api.php`, JSON, Bearer, [ADR-008](adrs/ADR-008-api-rest-versionada-na-url.md) e [ADR-009](adrs/ADR-009-autenticacao-da-api-com-sanctum.md)):

| Método e rota | Uso |
|---|---|
| `POST /api/v1/auth/token` | `email`, `senha`, `clinica` (slug), `dispositivo`. Responde 201 com o token, ou 422. |
| `GET /api/v1/horarios` | `profissional_id`, `servico_id`, `data` (hoje ou depois). |
| `GET /api/v1/agendamentos` | Agendamentos do paciente, paginados de 20 em 20. |
| `POST /api/v1/agendamentos` | Cria ou reagenda (`reagendar_de`). Responde 201, 409 ou 422. |
| `DELETE /api/v1/agendamentos/{id}` | Cancela o agendamento. Responde 204, ou 404 se for de outro paciente. |

**Comandos Artisan:** `lembretes:enfileirar`, `relatorios:faltas {clinica} --mes=AAAA-MM` e `pacientes:criptografar`.

**Integrações de saída:**

- Meta Graph API (`graph.facebook.com/{versao}/{phone_number_id}/messages`, template `lembrete_consulta`, pt_BR);
- Twilio (`api.twilio.com/2010-04-01/Accounts/{sid}/Messages.json`);
- S3;
- Sentry.

Todas são configuradas por variáveis de ambiente (`.env.example`). Em dev, os canais usam o driver `log`.

## 7. Escalabilidade

- A aplicação web não guarda estado local: a sessão fica no Redis e os anexos no S3. Por isso, ela pode ter várias instâncias atrás de um balanceador. A configuração do balanceador está em `69b2887` (`TrustProxies`). O postmortem de 2022 registra duas instâncias em produção. O número atual de instâncias não pode ser verificado.
- Os lembretes escalam pelo worker. O scheduler é um processo só e usa `withoutOverlapping()` para não sobrepor execuções.
- As migrations rodam uma vez para todas as clínicas, porque o deploy deixou de crescer com o número de clínicas ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id.md)).
- O banco é um PostgreSQL único compartilhado por todas as clínicas, com índices em `tenant_id`. A busca por nome usa `ilike '%termo%'`. A alternativa com Meilisearch foi testada e revertida em 2023 porque, para o volume da época (a maior clínica tinha cerca de 30 mil pacientes), "a busca de hoje no banco dá conta" (`#geral`, `[2023-06-06 10:32]`).
- Rate limit da API: 60 req/min por usuário ou IP.

## 8. Segurança

- **Isolamento entre clínicas** pelo escopo global de `tenant_id` ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id.md)). Os testes estão em `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`.
- **Criptografia por campo** de `pacientes.cpf` e `agendamentos.notas_clinicas` com a `APP_KEY`, e busca por `cpf_hash` (HMAC com `CPF_HASH_KEY`) ([ADR-013](adrs/ADR-013-criptografia-de-campos-sensiveis.md)).
- **Autenticação:**
  - a equipe entra por sessão com regeneração no login e senha com cast `hashed`;
  - os pacientes usam tokens Sanctum (`senha` com cast `hashed`, token guardado como hash no banco);
  - a API `/api/v1/agendamentos/{id}` só enxerga agendamentos do próprio paciente (`c982411`).
- **Autorização por papel:** existem os papéis `admin`, `recepcao` e `profissional` (`User::PAPEL_*`), mas nenhuma rota do HEAD restringe acesso por papel. Ver os riscos.
- **Anexos:** o bucket é privado e o acesso é por URL pré-assinada de 10 minutos. Pelo Slack de 2021, o bucket tem bloqueio público, criptografia e uma role restrita a put e get, o que não pode ser verificado no repositório.
- Também há CSRF no painel e `TrustProxies` para rodar atrás do balanceador.

## 9. Observabilidade

- **Erros:** Sentry via `app/Exceptions/Handler.php`, com `SENTRY_LARAVEL_DSN`. No `.env.example`, `SENTRY_TRACES_SAMPLE_RATE=0`, ou seja, sem tracing de performance.
- **Logs:** `LOG_CHANNEL=stderr` no `.env.example` de dev, com o padrão `stack` em `config/logging.php`. Logs de domínio:
  - mudança de status do agendamento (`RegistrarMudancaDeStatus`);
  - aviso à lista de espera;
  - falha de canal de lembrete (`CanalComFallback`, `warning`);
  - lembrete enviado em dev (`LogCanal`).
- **Saúde:** `GET /health` responde `{"status":"ok"}` e não verifica o banco nem o Redis. Em dev, o healthcheck do container `app` é o arquivo `/tmp/horalis-pronto`.
- **Falhas de fila:** os jobs que falham vão para `failed_jobs` e podem ser reenviados com `queue:retry`.
- O repositório não tem métricas nem alertas. O alerta do Sentry citado no postmortem não pode ser verificado.

## 10. Riscos

Os riscos abaixo foram observados no código e nas fontes. Não são decisões e não foram corrigidos.

1. **Escopo global inativo fora de requests.** O `TenantScope` só filtra quando o `TenantContext` está ativo, ou seja, depois do middleware. O worker, o scheduler e os comandos rodam sem contexto e veem todas as clínicas, a menos que filtrem `tenant_id` explicitamente, como fazem `EnfileirarLembretes` e `RelatorioFaltas`. Um comando ou job novo sem esse cuidado vaza ou mistura dados. É o risco que a ata de 2022-05-20 já apontava para consultas que fogem do escopo.
2. **Envio duplicado.** O job tem 3 tentativas e o `CanalComFallback` tenta o SMS quando o WhatsApp lança exceção. Se o provedor entregou a mensagem mas respondeu com timeout, o paciente pode receber duas mensagens, como aconteceu com o SMS em 2024-03 (`#arquitetura`, `[2024-03-12 09:52]`). O `lembrete_enviado_em` só é gravado depois do envio.
3. **Tokens da API sem expiração** (`config/sanctum.php`: `expiration => null`). A revogação depende de apagar o token.
4. **Papéis sem efeito.** `papel` existe, mas não há policy nem middleware por papel nas rotas. Qualquer usuário da clínica acessa todas as telas, inclusive as notas clínicas. **Needs Input:** não se sabe se isso é intencional.
5. **URL de anexo como capacidade.** Durante 10 minutos, quem tiver a URL baixa o arquivo sem sessão.
6. **Dependência concentrada no Redis.** Fila, sessão, cache e travas ficam no mesmo serviço. Se ele cair, o painel desloga e os lembretes param.
7. **Dois provedores externos de mensagem** com custo por mensagem e disponibilidade fora do controle do time. O aceite de WhatsApp não existe na API v1, só no painel.
8. **Documentação desatualizada.** O `docs/ARQUITETURA.md` descreve a arquitetura de 2019 como se fosse a atual. Agentes de IA e pessoas novas podem tomar por vigentes mecanismos removidos.
9. **Produção não documentada no repositório.** A topologia, o pipeline de deploy, os backups e as chaves (`APP_KEY` e `CPF_HASH_KEY`) não estão versionados nem descritos depois de 2022. O `.env.example` traz chaves fixas de desenvolvimento, que não podem ser reaproveitadas fora de dev.
10. **Health check raso.** O `/health` não confere as dependências, então o balanceador pode manter uma instância que não acessa o banco.
11. **Busca por nome sem índice textual.** O `ilike '%...%'` no banco compartilhado vai custar mais à medida que o número de clínicas cresce. Eram 900 em 2025-02.
