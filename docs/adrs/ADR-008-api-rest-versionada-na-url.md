# ADR-008: API REST para o app do paciente, versionada na URL (`/api/v1`) e dentro do monólito

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima, Beatriz Nogueira, com comentários de Marcos Teixeira e Juliana Prado
- **Relações:**
  - Relates to [ADR-001](ADR-001-monolito-laravel-com-blade.md). A API foi colocada no mesmo monólito.

## Contexto

Em 2021-02-17, foi fechado o escopo da primeira versão do app do paciente: ver horários livres, marcar, ver os agendamentos e cancelar (`contexto/slack/arquitetura.md`, `[2021-02-17 10:00]`). Beatriz perguntou: "vou precisar de uma API. hoje tudo é Blade, né?" (`[10:02]`). Rafael respondeu: "tudo blade. a api mora no mesmo monolito, em routes/api.php" (`[10:03]`).

## Opções consideradas

1. **REST com a versão na URL (`/api/v1/...`)**, proposta da Beatriz. Um app de loja não pode forçar atualização e "tem paciente que vai ficar meses com a versão velha", então não se pode quebrar o contrato. "Se mudar muito, vira /api/v2 e a v1 continua viva" (`[10:10]` e `[10:11]`).
2. **Versão no header**, sugerida por Marcos como "mais 'correto'" (`[10:13]`). Beatriz respondeu que, na URL, "é mais fácil de enxergar no log e de rotear. e no app é só a base url" (`[10:15]`).

**Divergência entre um plano e a decisão.** O `docs/ARQUITETURA.md` (2019, "Próximos passos") previa um "App do paciente em React Native, consumindo uma API GraphQL". A discussão de 2021 não menciona GraphQL. Adotei o Slack de 2021 e o código, que são a decisão efetivamente tomada e implementada. O documento de 2019 é um plano, não uma decisão. **Needs Input:** falta saber se o GraphQL foi avaliado e descartado e por quê.

## Decisão

Opção 1. Rafael: "vai de URL. simples" (`[10:16]`) e "fechado: REST, /api/v1, Sanctum com um token por dispositivo" (`[10:30]`). A autenticação está na [ADR-009](ADR-009-autenticacao-da-api-com-sanctum.md).

A implementação foi de 2021-03-02 a 2021-03-23: `4381c6b`, `e75f608`, `c1f87bc`, `5d1b376`, `b267361` e `4f09b9c`. Entrou em produção em 2021-03-24 (`[2021-03-24 10:05]`).

## Consequências

### Positivas

- Até agora, o contrato foi mantido: "o app 3.0 continua usando /api/v1, não precisou de v2" (`[2023-08-01 14:30]`). No upgrade para Laravel 10, Beatriz perguntou se "a api não mudou nada pra fora" (`[2023-07-05 10:04]`), e Rafael respondeu "nada, só dependência" (`[10:05]`).
- No HEAD, `routes/api.php` tem um único prefixo `v1`, com `POST /auth/token`, `GET /horarios`, `GET /agendamentos`, `POST /agendamentos` (que também reagenda, `09c6423`) e `DELETE /agendamentos/{id}`.

### Negativas

- Manter versões antigas vivas é um compromisso de longo prazo. **Needs Input:** não há política registrada de quando uma versão pode ser desligada.
- O contrato da v1 era documentado num workspace do Postman, cujo link chegou a ficar quebrado (`[2022-01-19 14:00]`). Nenhum contrato da API está versionado no repositório.

## Evidências

- Commits: `4381c6b`, `e75f608`, `c1f87bc`, `5d1b376`, `b267361`, `4f09b9c`, `1cd87ff` (paginação), `09c6423` (reagendamento).
- Arquivos: `routes/api.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php`, `app/Http/Resources/AgendamentoResource.php`.
- Rastros: `contexto/slack/arquitetura.md` (2021-02-17 a 2021-03-24 e 2023-08-01) e `docs/ARQUITETURA.md` ("Próximos passos").
