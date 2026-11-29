# ADR-004: Anexos guardados no disco local do servidor

- **Status:** Superseded
- **Data:** 2019-06-07
- **Decisores:** Juliana Prado (autora do commit). **Needs Input:** as fontes não registram quem decidiu.
- **Relações:**
  - Superseded by [ADR-011](ADR-011-anexos-no-s3-com-url-temporaria.md).

## Contexto

A recepção precisava anexar exames e documentos aos agendamentos. Em 2019, produção era uma única VPS com nginx, PHP-FPM, PostgreSQL e cron no mesmo servidor (`docs/ARQUITETURA.md`, "Infraestrutura").

## Opções consideradas

- Disco local (`storage/app` (subpasta `anexos`, criada em tempo de execução e não versionada)) com download pelo Laravel. Foi a opção adotada.
- **Needs Input:** nenhuma fonte registra alternativas avaliadas em 2019, como armazenamento de objetos. Falta saber se houve outra opção e por que o disco local foi preferido.

## Decisão

O commit `33e9bfb` (2019-06-07, "upload de anexos no agendamento") cria o disco `anexos` em `config/filesystems.php`, com driver `local` e raiz `storage/app` (subpasta `anexos`, criada em tempo de execução e não versionada), e cria o `AnexoController`. O `docs/ARQUITETURA.md` ("Anexos") descreve o desenho: arquivos separados por agendamento e download por `GET /anexos/{id}`, que "confere o login antes de entregar o arquivo".

**Needs Input:** o porquê da escolha não aparece em nenhum rastro. O documento de 2019 descreve o mecanismo, mas não o motivo.

## Consequências

### Positivas

- Sem dependência externa, coerente com a VPS única de 2019. Isso é descrição, não motivo registrado.
- O download passa pela autenticação do Laravel (`docs/ARQUITETURA.md`).

### Negativas

- Prende o arquivo à instância que recebeu o upload. Em 2021-08-10, com a segunda instância atrás do balanceador, "upload caiu numa instância e o download na outra", e o anexo dava 404 (`contexto/slack/arquitetura.md`, `[2021-08-10 10:40]` a `[10:45]`).

## Ciclo de vida

Foi substituído pelo armazenamento em S3 com URL temporária, decidido em 2021-08-10 ([ADR-011](ADR-011-anexos-no-s3-com-url-temporaria.md)). Os arquivos foram copiados pelo comando `anexos:migrar-para-s3` (`220dd2e`), e os arquivos locais foram apagados em 2021-08-19 (`[2021-08-19 11:40]`). O disco `anexos` saiu de `config/filesystems.php` em `d7a7363` (2022-08-09).

## Evidências

- Commits: `33e9bfb` (criação), `1eec607` (substituição no código), `d7a7363` (remoção do disco).
- Arquivos: `config/filesystems.php`, `app/Http/Controllers/AnexoController.php`, `database/migrations/2019_06_07_110000_create_anexos_table.php`.
- Rastros: `docs/ARQUITETURA.md` ("Anexos") e `contexto/slack/arquitetura.md` (2021-08-10).
