# ADR-014: Schema único com `tenant_id` e escopo global na aplicação

- **Status:** Accepted
- **Data:** 2022-05-20
- **Decisores:** Rafael Lima, Juliana Prado, Marcos Teixeira, Thiago Fonseca, Beatriz Nogueira
- **Relações:**
  - Supersedes [ADR-002](ADR-002-isolamento-por-schema-por-clinica.md).
  - Depends on [ADR-013](ADR-013-criptografia-de-campos-sensiveis.md). A unificação só podia começar com a criptografia por campo em produção.

## Contexto

Em 2022-04-12, a release 2.14 adicionou uma coluna em `agendamentos`. O `tenants:migrate` percorreu 380 schemas em sequência e levou cerca de 5h30. Durante esse tempo, o código novo convivia com schemas não migrados, e todas as clínicas tiveram erro 500 em algum momento (`docs/postmortems/2022-04-12-deploy-travado.md`). A primeira ação do postmortem foi "Avaliar o modelo de multi-tenancy", com prazo em 2022-05-20.

A ata de 2022-05-20 resume os dois problemas a resolver: o tempo de migration cresce com o número de clínicas (380, com previsão de mais de 600 até o fim de 2023) e existe um estado misto durante o deploy (`contexto/atas/2022-05-20-reuniao-tenancy.md`, "Contexto").

## Opções consideradas

Todas estão em `contexto/atas/2022-05-20-reuniao-tenancy.md`:

- **(a) Manter um schema por clínica, migrando em paralelo.** O protótipo da Juliana reduziria o tempo para perto de 50 minutos. Foi descartada porque "só reduz o tempo; não muda a natureza do problema": o estado misto continua e o paralelismo é limitado pela carga do banco.
- **(b) Um banco por clínica.** Foi descartada porque piora a migração e a gestão de conexões, e "o limite de conexões do RDS já é uma preocupação hoje".
- **(c) Schema único com Row Level Security.** Foi descartada porque conflita com o pool de conexões (risco de herdar a variável de sessão de outra clínica) e porque "ninguém do time domina RLS". Foi registrada como revisitável no futuro.
- **(d) Schema único com `tenant_id`, trait `BelongsToTenant` com escopo global, middleware de identificação e `tenant_id` no payload dos jobs.** Foi a escolhida.

## Decisão

A opção (d). Pela ata, "a migration passa a rodar uma vez só, independentemente do número de clínicas, e o deploy deixa de ter estado misto". A condição é que a criptografia por campo esteja em produção e os dados existentes já estejam convertidos ([ADR-013](ADR-013-criptografia-de-campos-sensiveis.md)).

### Divergência entre o plano da ata e o código

A ata diz que "os jobs carregam o `tenant_id` no payload". O commit `827b1b7` (2022-06-28) fez o contrário. Ele removeu `public $tenantId` de `app/Jobs/EnviarLembreteAgendamento.php`, e o construtor passou a receber só o `agendamentoId`. No HEAD, o job recebe apenas `int $agendamentoId` e roda sem `TenantContext`, ou seja, sem o escopo global. O registro adotado como estado atual é o código. **Needs Input:** nenhuma fonte explica por que o `tenant_id` saiu do payload. A consequência aparece no risco 1 do [HLD](../HLD.md).

### Divergência entre as fontes sobre o motivo

| Fonte | O que diz |
|---|---|
| `contexto/atas/2022-05-20-reuniao-tenancy.md`, escrita no dia por Marcos Teixeira | O motivo é o deploy. A economia de RDS é um "efeito colateral bem-vindo" e "**Não foi motivo da escolha**". Rafael pediu "para não vender a mudança internamente como economia, porque o motivo é o deploy". |
| `contexto/slack/geral.md`, `[2023-10-17 15:00]` (Helena Duarte) e `[15:04]` (Thiago Fonseca) | "a unificação do banco foi pra economizar no RDS". Thiago responde: "sim, a conta caiu bastante depois disso". |

**Fonte adotada: a ata.** Ela é contemporânea à decisão, registra as opções e os responsáveis e antecipa e rejeita explicitamente a leitura "economia". A mensagem de 2023 é de mais de um ano depois, num contexto de preparar slides para o conselho, e o LEIA-ME avisa que "as pessoas falam de memória". A resposta do Thiago confirma que o custo caiu, o que é compatível com o "efeito colateral" da ata, mas não mostra que a economia foi o motivo.

## Implementação

Foi de 2022-06-07 a 2022-07-12:

- `396964c`: `BelongsToTenant`, `TenantScope` e `TenantContext`;
- `e75b0d0`: middleware `IdentificarTenant`;
- `08fab1a`: migrations de volta a `database/migrations/` e `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`;
- `f60eb60`: comando de cópia dos schemas;
- `f61f605`: testes de isolamento entre clínicas;
- janela de sábado concluída, com "contagens batendo em todas as tabelas" (`contexto/slack/arquitetura.md`, `[2022-06-27 09:10]`);
- `827b1b7` (2022-06-28): remove o schema por clínica;
- `9356b12`: a API passa a identificar o tenant pelo dono do token;
- `d7a7363`: remove os comandos de migração já executados.

## Consequências

### Positivas

- As migrations voltam ao `php artisan migrate` comum, que roda uma vez para todas as clínicas.
- O número de conexões e o volume de metadados caem. A ata dá isso como efeito, não como motivo, e o `#geral` de 2023-10-17 relata a queda de custo.

### Negativas

- O isolamento passa a depender do escopo global. Uma consulta que fuja dele (SQL cru, `DB::table`, `withoutGlobalScopes`) pode trazer dados de outra clínica. A mitigação registrada são testes de isolamento e a revisão obrigatória desses usos (ata, "Riscos discutidos"). No HEAD existe `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`.
- A separação física deixa de existir, o que torna a criptografia por campo uma condição necessária ([ADR-013](ADR-013-criptografia-de-campos-sensiveis.md)).
- A reescrita de `lembretes:enfileirar` na unificação introduziu o bug de fuso de 2022-11, em que os lembretes saíam 3h adiantados (`contexto/slack/geral.md`, `[2022-11-08 21:55]` e `[21:56]`). Foi corrigido em `81c9949`.

## Evidências

- Commits: `396964c`, `e75b0d0`, `08fab1a`, `f60eb60`, `f61f605`, `827b1b7`, `9356b12`, `d7a7363`.
- Arquivos: `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Http/Middleware/IdentificarTenant.php`, `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`.
- Rastros: `docs/postmortems/2022-04-12-deploy-travado.md`, `contexto/atas/2022-05-20-reuniao-tenancy.md`, `contexto/emails/2022-05-03-dpo-criptografia.md`, `contexto/slack/arquitetura.md` (2022-06-27) e `contexto/slack/geral.md` (2023-10-17).
