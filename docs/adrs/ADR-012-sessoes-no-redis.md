# ADR-012: Sessões do painel no Redis

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima, Thiago Fonseca, Juliana Prado
- **Relações:**
  - Depends on [ADR-010](ADR-010-migracao-da-infraestrutura-para-aws.md). Usa o Redis gerenciado (ElastiCache) que já existia.
  - Relates to [ADR-011](ADR-011-anexos-no-s3-com-url-temporaria.md). Tem o mesmo gatilho (a segunda instância) e foi decidida "no mesmo movimento".

## Contexto

Com a segunda instância atrás do balanceador, havia "gente sendo deslogada do nada" (`contexto/slack/arquitetura.md`, `[2021-08-10 10:46]`). Juliana explicou: "sessão também tá em arquivo, storage/framework/sessions. trocou de instância, perdeu a sessão" (`[10:47]`). A sessão em arquivo era o padrão do framework, descrito no `docs/ARQUITETURA.md` ("Autenticação").

## Opções consideradas

- Sessões no Redis, que a aplicação já usava. Foi a opção adotada.
- **Needs Input:** as fontes não registram outra alternativa, como sessão no banco ou afinidade no balanceador.

## Decisão

Rafael: "e no mesmo movimento a sessão vai pro Redis, que a gente já tem no ElastiCache" (`[2021-08-10 11:06]`) e "sessão é só SESSION_DRIVER=redis, usa a conexão que já existe" (`[11:13]`).

A implementação é o commit `4e96d46` (2021-08-17). Ele troca os padrões de `config/session.php` e `config/cache.php` para `redis` e ajusta o `.env.example`. O deploy foi combinado para a segunda-feira seguinte (`[2021-08-13 15:20]`) e concluído em `[2021-08-18 08:50]`.

## Consequências

### Positivas

- A sessão sobrevive à troca de instância.
- No HEAD, `SESSION_DRIVER=redis` e `CACHE_DRIVER=redis` estão no `.env.example`. O cache Redis também guarda as travas de deduplicação de `lembretes:enfileirar`.

### Negativas

- O Redis passa a concentrar fila, cache e sessões. Uma falha nele afeta o login do painel, além dos lembretes. Isso decorre do desenho. As fontes não registram nenhum incidente com o Redis.

## Evidências

- Commits: `4e96d46`.
- Arquivos: `config/session.php`, `config/cache.php`, `.env.example`.
- Rastros: `contexto/slack/arquitetura.md` (2021-08-10 10:46 a 11:13, 2021-08-13 e 2021-08-18) e `docs/postmortems/2022-04-12-deploy-travado.md` ("Redis gerenciado (ElastiCache) para fila e sessões").
