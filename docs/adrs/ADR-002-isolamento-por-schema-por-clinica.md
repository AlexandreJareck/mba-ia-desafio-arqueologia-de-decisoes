# ADR-002: Isolamento dos dados com um schema PostgreSQL por clínica

- **Status:** Superseded
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima, Helena Duarte, Juliana Prado (kickoff técnico)
- **Relações:**
  - Superseded by [ADR-014](ADR-014-schema-unico-com-tenant-id.md).

## Contexto

O sistema guarda dados de saúde de pacientes, que a LGPD trata como dados sensíveis. Helena trouxe ao kickoff a orientação do advogado da empresa: os dados de cada clínica devem ficar isolados "da forma mais forte que for viável, para que um erro de programação não exponha pacientes de uma clínica para outra" (`contexto/atas/2019-04-02-kickoff-tecnico.md`, §3).

## Opções consideradas

1. **Um schema por clínica** (`clinica_<slug>`), com as mesmas tabelas.
2. **Banco único com uma coluna `clinica_id`** em cada tabela, filtrando por ela nas consultas.

## Decisão

Opção 1. A opção 2 foi descartada pelo risco de vazamento: "basta uma consulta sem o filtro para mostrar dados de outra clínica" (ata, §3). O `docs/ARQUITETURA.md` registra o mesmo motivo ("Essa foi a orientação do advogado da empresa"), então as duas fontes concordam.

Implementação, de 2019-05-06 a 2019-05-17:

- `3b304c1`: tabela `tenants` e `GerenciadorSchemas`;
- `7a4da6a`: middleware `DefinirSchemaTenant`, que troca o `search_path`, e migrations da clínica movidas para `database/migrations/tenant/`;
- `797ec44`: comando `tenants:migrate`;
- `47031f4`: comando `tenants:criar`.

## Consequências

### Positivas

- Uma consulta sem filtro não enxerga outra clínica. Esse era o objetivo declarado na ata.

### Negativas

- Já no kickoff, Rafael observou que seria preciso migrar todos os schemas e criar um schema para cada clínica nova (ata, §3).
- O tempo de migration cresce com o número de clínicas. Em 2022-04-12, o `tenants:migrate` levou cerca de 5h30 para passar por 380 schemas, e as clínicas ainda não migradas tiveram erro 500 (`docs/postmortems/2022-04-12-deploy-travado.md`).
- A cada deploy havia um estado misto: parte dos schemas migrados e parte não (postmortem, "Causa raiz", item 2).
- Toda migration de tabela da clínica precisava ir para `database/migrations/tenant`, ou "a tela quebra" (`docs/ARQUITETURA.md`).

## Ciclo de vida

O modelo foi substituído pelo schema único com `tenant_id`, decidido em 2022-05-20 ([ADR-014](ADR-014-schema-unico-com-tenant-id.md)). A remoção do código aconteceu em `827b1b7` (2022-06-28, "refactor: remove schema por clínica"), que apagou `app/Http/Middleware/DefinirSchemaTenant.php`, `app/Console/Commands/TenantsMigrate.php`, `app/Console/Commands/CriarTenant.php` e `app/Tenancy/GerenciadorSchemas.php`. No HEAD, as migrations estão de volta em `database/migrations/`, e `database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php` remove a coluna `schema` de `tenants`.

## Evidências

- Commits: `3b304c1`, `7a4da6a`, `797ec44`, `47031f4`, `827b1b7` (remoção).
- Arquivos: `app/Http/Middleware/DefinirSchemaTenant.php` (existe até `827b1b7`), `app/Console/Commands/TenantsMigrate.php` (idem), `database/migrations/2019_05_06_140000_create_tenants_table.php`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` §3, `docs/ARQUITETURA.md` ("Banco de dados e clínicas") e `docs/postmortems/2022-04-12-deploy-travado.md`.
