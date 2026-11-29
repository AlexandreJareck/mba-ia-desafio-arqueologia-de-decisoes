# ADR-011: Anexos no S3, entregues por URL pré-assinada de curta duração

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima, Thiago Fonseca, Juliana Prado
- **Relações:**
  - Supersedes [ADR-004](ADR-004-anexos-em-disco-local-do-servidor.md).
  - Depends on [ADR-010](ADR-010-migracao-da-infraestrutura-para-aws.md). O bucket e a role foram criados na conta AWS de produção.

## Contexto

Em 2021-08-09, Thiago subiu a segunda instância da aplicação atrás do balanceador (`contexto/slack/arquitetura.md`, `[2021-08-10 09:12]`). No dia seguinte, a Clínica Movimento relatou que "o anexo sumiu": o exame dava 404, e o problema aparecia "uma vez sim uma vez não" (`[10:40]` e `[10:42]`). Juliana explicou que o anexo ia para `storage/app` (subpasta `anexos`, criada em tempo de execução e não versionada), no disco local: "upload caiu numa instância e o download na outra" (`[10:45]`). A segunda instância foi retirada até a correção (`[10:50]` e `[10:51]`).

## Opções consideradas

- Armazenamento de objetos no S3. Foi a opção adotada.
- Ficar com uma única instância, a medida temporária tomada às 10:51.
- **Needs Input:** nenhuma outra alternativa aparece nas fontes, como disco compartilhado entre instâncias ou afinidade de sessão no balanceador. Falta saber se houve outra opção e por que foi descartada.

## Decisão

Rafael: "anexos vão pro S3. download por URL pré-assinada (`temporaryUrl`), expirando em poucos minutos. o arquivo nunca fica público" (`[2021-08-10 11:05]`). Thiago ficou com o bucket, "com bloqueio de acesso público e criptografia", e com uma role da aplicação "só com put/get nele" (`[11:08]`). Juliana ficou com o código de upload e download (`[11:10]`).

A implementação foi de 2021-08-10 a 2021-08-19:

- `72295a3`: disco `s3` e serviço S3 local no compose;
- `1eec607`: `ArmazenamentoAnexos` com `temporaryUrl`;
- `220dd2e`: comando `anexos:migrar-para-s3`;
- cópia de cerca de 41 mil arquivos (`[2021-08-18 08:50]`) e remoção dos arquivos locais (`[2021-08-19 11:40]`).

## Consequências

### Positivas

- O upload e o download funcionam com várias instâncias: "testei upload e download alternando instância, tudo ok" (`[2021-08-18 10:02]`).
- O arquivo nunca é público. No HEAD, `GET /anexos/{id}` passa pela autenticação e pelo escopo de tenant e redireciona para uma URL válida por 10 minutos (`ArmazenamentoAnexos::VALIDADE_MINUTOS`). As chaves seguem o padrão `tenants/{tenant_id}/agendamentos/{id}/{uuid}.{ext}`.

### Negativas

- Quem tiver a URL pode baixar o arquivo durante a validade, porque a URL não é ligada à sessão. Isso decorre do desenho. As fontes não discutem esse ponto.
- O ambiente de desenvolvimento precisa de um emulador de S3. Era o MinIO em 2021 e é a imagem Docker adobe/s3mock desde `23ac85a` (2025-07-08), que no compose do HEAD é o serviço `s3`.

## Evidências

- Commits: `72295a3`, `1eec607`, `220dd2e`, `6ac7756` (content-type), `e1f518b` (testes), `d7a7363` (remove o comando de migração e o disco `anexos`).
- Arquivos: `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php`, `config/filesystems.php`, `docker-compose.yml`.
- Rastros: `contexto/slack/arquitetura.md` (2021-08-10 a 2021-08-19).
