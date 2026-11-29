# ADR-009: Autenticação da API com tokens opacos do Laravel Sanctum, um por dispositivo

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima, Beatriz Nogueira, Juliana Prado
- **Relações:**
  - Depends on [ADR-008](ADR-008-api-rest-versionada-na-url.md).

## Contexto

O app do paciente precisava autenticar pacientes na nova API `/api/v1`. Até então, só a equipe da clínica fazia login, por sessão (`docs/ARQUITETURA.md`, "Autenticação").

## Opções consideradas

1. **JWT com o pacote Composer tymon/jwt-auth**, proposta da Beatriz, que já o usava no emprego anterior (`contexto/slack/arquitetura.md`, `[2021-02-17 10:20]`).
2. **JWT com blacklist no cache, ou token curto com refresh.** Foi a resposta da Beatriz à objeção sobre revogação (`[10:25]`).
3. **Laravel Sanctum**, com token opaco guardado no banco (`[10:27]`).

## Decisão

Opção 3. A objeção ao JWT foi da Juliana: "jwt stateless é chato de revogar. paciente perde o celular, clínica bloqueia o paciente, como derruba o token?" (`[10:24]`). Sobre a opção 2, Rafael disse: "aí a gente reinventa sessão em cima de jwt. o Sanctum resolve: token opaco guardado no banco, revogar é apagar a linha" (`[10:27]`). Beatriz acrescentou que o Sanctum "é oficial do laravel, menos uma dependência de terceiro" (`[10:28]`). Fechado: "Sanctum com um token por dispositivo" (`[10:30]`).

A implementação foi `4381c6b` (2021-03-02, instala o Sanctum) e `e75f608` (2021-03-04, login do paciente por token). No HEAD, `AuthController::store` cria o token com o nome do dispositivo (`createToken($dados['dispositivo'] ?? 'app')`).

## Consequências

### Positivas

- Revogar o acesso é apagar uma linha de `personal_access_tokens`.
- Não há dependência de terceiros: o pacote laravel/sanctum está em `composer.json`.

### Negativas

- Cada request autenticado consulta o banco para validar o token. Isso decorre do desenho. As fontes não registram que tenha virado problema.
- Em 2021, a tabela ficava no schema da clínica, e o app mandava o slug no login e no header `X-Clinica` (`[2021-02-18 15:12]` e `[15:20]`). Depois da unificação ([ADR-014](ADR-014-schema-unico-com-tenant-id.md)), a clínica passou a vir do dono do token (`9356b12`, 2022-07-12), e o middleware por cabeçalho foi removido.
- No HEAD, `config/sanctum.php` tem `'expiration' => null`, ou seja, os tokens não expiram por tempo. **Needs Input:** não há registro de que a falta de expiração tenha sido uma escolha deliberada.

## Evidências

- Commits: `4381c6b`, `e75f608`, `9356b12`, `c982411` (404 ao cancelar agendamento de outro paciente).
- Arquivos: `config/sanctum.php`, `app/Http/Controllers/Api/V1/AuthController.php`, `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`, `app/Models/Paciente.php`.
- Rastros: `contexto/slack/arquitetura.md` (2021-02-17 e 2021-02-18).
