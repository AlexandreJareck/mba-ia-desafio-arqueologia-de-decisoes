# ADR-003: Lembretes enviados de forma síncrona por um comando agendado no cron

- **Status:** Superseded
- **Data:** 2019-06-04
- **Decisores:** Rafael Lima, Juliana Prado
- **Relações:**
  - Superseded by [ADR-005](ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md).

## Contexto

O escopo do MVP inclui um "lembrete do atendimento para o paciente por e-mail" (`contexto/atas/2019-04-02-kickoff-tecnico.md`, §1). Na seção de stack, a ata já previa "Lembretes: comando agendado no cron (detalhes com a Juliana)" e "Envio de e-mail: SMTP do provedor da VPS por enquanto". O MVP atendia três clínicas.

## Opções consideradas

- Comando agendado que envia cada e-mail na hora, pelo SMTP. Foi a opção adotada.
- **Needs Input:** nenhuma fonte de 2019 registra outra alternativa (fila, worker, serviço de e-mail transacional). Falta saber se o envio assíncrono foi considerado já no MVP e por que ficou para depois.

## Decisão

O comando `lembretes:enviar`, agendado no `app/Console/Kernel.php` a cada 10 minutos, percorre as clínicas, busca os agendamentos das próximas 24 horas sem lembrete, envia o e-mail de forma síncrona e grava `lembrete_enviado_em`. Isso está em `docs/ARQUITETURA.md` ("Lembretes") e no commit `2187466`.

O único porquê registrado é provisório: "por enquanto síncrono mesmo, são 3 clínicas" (`contexto/slack/arquitetura.md`, `[2019-06-03 15:42]`, Rafael Lima).

**Divergência de registro, não de motivo.** Em `[2019-06-03 15:40]`, Juliana anuncia "lembrete por e-mail pronto". O commit `2187466` é do Rafael e de 2019-06-04 15:10. Adotei a data do commit porque é o registro verificável da implementação e porque fica dentro da janela que começa no kickoff (2019-04-02). A autoria fica registrada como incerta.

## Consequências

### Positivas

- Era simples para o volume do MVP. Segundo a Juliana, "quando eu escrevi isso eram 3 clínicas e rodava em 20 segundos" (`[2020-02-11 09:21]`).

### Negativas

- Em 2020-02, a execução das 18h levou 14 minutos. Como o cron chamava a cada 10 minutos, duas execuções se sobrepunham e mandavam o mesmo lembrete duas ou três vezes (`[2020-02-11 09:14]` a `[09:16]`).
- O envio era limitado pela lentidão do SMTP da VPS: "uma conexão smtp por e-mail" (`[2020-02-11 09:22]`).

## Ciclo de vida

Foi substituído em 2020-02-12 pelo enfileiramento com Redis e worker dedicado ([ADR-005](ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md)). O commit `d79772d` (2020-02-17) apaga `app/Console/Commands/EnviarLembretes.php` e cria `app/Console/Commands/EnfileirarLembretes.php`.

## Evidências

- Commits: `2187466` (lembrete por e-mail), `4115d91` (não envia para agendamento cancelado), `d79772d` (substituição).
- Arquivos: `app/Console/Commands/EnviarLembretes.php` (existe até `d79772d`), `app/Console/Kernel.php`, `database/migrations/2019_06_04_151000_add_lembrete_enviado_em_to_agendamentos_table.php`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` §2, `contexto/slack/arquitetura.md` (2019-06-03 e 2020-02-11), `docs/ARQUITETURA.md`.
