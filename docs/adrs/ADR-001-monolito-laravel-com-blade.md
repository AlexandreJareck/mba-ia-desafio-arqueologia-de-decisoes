# ADR-001: Monólito Laravel com telas renderizadas em Blade

- **Status:** Accepted
- **Data:** 2019-04-02
- **Decisores:** Helena Duarte, Rafael Lima, Juliana Prado (kickoff técnico)
- **Relações:** nenhuma declarada nesta ADR. A [ADR-008](ADR-008-api-rest-versionada-na-url.md) declara `relates to` esta.

## Contexto

O MVP tinha prazo de três meses para três clínicas parceiras, com uso em produção no começo de julho de 2019 e prazo "inegociável". O escopo era de agenda, cadastro de pacientes, marcação e lembrete por e-mail. O time eram duas pessoas: Rafael e Juliana (`contexto/atas/2019-04-02-kickoff-tecnico.md`, §1 e §2).

## Opções consideradas

1. **Monólito PHP/Laravel com Blade**, sem front-end separado.
2. **Back-end em Node com uma SPA em React.**

## Decisão

Opção 1. Um monólito em PHP com Laravel, com as telas renderizadas no servidor em Blade.

Motivos registrados na ata (§2):

- o time domina PHP e Laravel;
- três meses não comportam aprender uma stack nova nem manter dois projetos (API e front);
- as telas do MVP são formulários e listagens.

A opção 2 foi descartada porque "ninguém do time tem experiência real com essa combinação". A ata registra que Rafael achou que poderia "fazer sentido rever no futuro se houver app ou front mais rico, mas não agora".

O projeto foi criado como Laravel 5.8 em `c5c258b` (2019-04-01, um dia antes da ata). No mesmo dia, `92b00f0` ("remove frontend do skeleton, vamos de blade puro") removeu `package.json`, `webpack.mix.js` e o JS e o Sass do skeleton.

## Consequências

### Positivas

- Um único código e um único deploy. O `docs/ARQUITETURA.md` (2019) afirma: "Não existe front-end separado nem build de JavaScript".
- O monólito continua vigente no HEAD, agora em Laravel 10 e PHP 8.2 (`composer.json`): as views em `resources/views/` e as rotas em `routes/web.php`.
- Quando veio o app do paciente, a API foi colocada no mesmo monólito, em `routes/api.php`. A decisão está no `contexto/slack/arquitetura.md`, `[2021-02-17 10:03]`, e na [ADR-008](ADR-008-api-rest-versionada-na-url.md).

### Negativas

- O plano de 2019 de "separar a agenda num microsserviço em 2020" (`docs/ARQUITETURA.md`, "Próximos passos") nunca foi executado. **Needs Input:** as fontes não dizem se essa separação foi reavaliada e descartada, nem por quê.
- Painel, API, worker e scheduler compartilham o mesmo código e o mesmo banco (ver [HLD](../HLD.md)). As fontes não registram nenhum custo dessa escolha atribuído pelo time.

## Evidências

- Commits: `c5c258b` (projeto inicial, Laravel 5.8), `92b00f0` (remove o frontend do skeleton).
- Arquivos: `routes/web.php`, `resources/views/layouts/painel.blade.php`, `public/css/painel.css`, `webpack.mix.js` (removido em `92b00f0`).
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` §2 e `docs/ARQUITETURA.md` ("Visão geral").
