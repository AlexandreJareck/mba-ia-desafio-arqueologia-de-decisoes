# ADR-006: Abstração `CanalLembrete` para os canais de envio de lembretes

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima, com pedido de Helena Duarte
- **Relações:**
  - Depends on [ADR-005](ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md). A abstração é injetada no job `EnviarLembreteAgendamento` criado por ela.
  - Amended by [ADR-015](ADR-015-whatsapp-como-canal-principal-com-fallback-sms.md). O canal único da configuração virou uma cadeia `whatsapp > sms`. A interface continua, ganhando `nome()` e `aceita()` (`16d93d2`).

## Contexto

As clínicas passaram a pedir SMS no lugar do e-mail ([ADR-007](ADR-007-sms-via-twilio-para-lembretes.md)), e muitas pediam WhatsApp. Helena: "e um dia vai ter WhatsApp, deixa preparado" (`contexto/slack/arquitetura.md`, `[2020-03-10 10:22]`).

## Opções consideradas

1. **O job chamar o provedor de SMS diretamente.** Foi rejeitada explicitamente: "então o job não chama o Twilio direto" (`[2020-03-10 10:24]`).
2. **Uma interface de canal**, com uma implementação por canal (`[10:24]`).
3. Sobre a escolha do canal, Juliana perguntou se a clínica escolheria nas configurações (`[10:25]`). A resposta foi "por enquanto simples: um canal pra todo mundo, configurado no .env" (`[10:27]`).

## Decisão

Opção 2. A interface é `CanalLembrete`, com `enviar($paciente, $mensagem)`. O e-mail "vira só uma implementação dela", o SMS é outra e "quando vier whatsapp é só mais uma" (`[10:24]`). O canal ativo é único para todas as clínicas e vem da configuração.

O commit `850b301` (2020-03-10, "interface de canal pros lembretes") cria `app/Lembretes/CanalLembrete.php` e `app/Lembretes/Canais/EmailCanal.php`, liga a interface no `AppServiceProvider` e passa o job a chamar `$canal->enviar(...)`.

## Consequências

### Positivas

- O WhatsApp entrou em 2023 como mais uma implementação, com uma cadeia de fallback, e "quase não mexemos no job" (`contexto/slack/geral.md`, `[2023-09-12 10:05]`). Juliana: "a interface de 2020 se pagou" (`[2023-09-12 10:06]`).
- No HEAD, a interface tem `nome()`, `aceita()` e `enviar()`, com as implementações `SmsTwilio`, `WhatsAppCloud`, `LogCanal` (driver de desenvolvimento, `8e6ba6a`) e o compositor `CanalComFallback`.

### Negativas

- A escolha de canal por clínica ficou para depois. No HEAD, `config('lembretes.canais')` é a mesma lista para todas as clínicas. **Needs Input:** não há registro de que a configuração por clínica tenha sido reavaliada.

## Evidências

- Commits: `850b301` (interface), `8aad430` (implementação SMS), `16d93d2` (fallback), `4c4d6a8` (testes dos canais).
- Arquivos: `app/Lembretes/CanalLembrete.php`, `app/Providers/AppServiceProvider.php`, `app/Lembretes/Canais/EmailCanal.php` (existe de `850b301` a `5b4aca3`).
- Rastros: `contexto/slack/arquitetura.md` (2020-03-10 10:22 a 10:31) e `contexto/slack/geral.md` (2023-09-12 10:05 e 10:06).
