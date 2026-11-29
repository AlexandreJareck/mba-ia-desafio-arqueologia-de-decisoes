# ADR-007: SMS por provedor externo (Twilio) como canal dos lembretes

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima, Helena Duarte, Juliana Prado, Marcos Teixeira
- **Relações:**
  - Amended by [ADR-015](ADR-015-whatsapp-como-canal-principal-com-fallback-sms.md). O SMS deixa de ser o canal único e passa a ser o fallback.
  - Depends on [ADR-006](ADR-006-interface-canal-lembrete.md).

## Contexto

Helena conversou com seis clínicas: "paciente não lê e-mail". Na Odonto Vila Mariana, as faltas subiram para 22% em fevereiro de 2020 (`contexto/slack/arquitetura.md`, `[2020-03-10 10:02]` e `[10:03]`). As clínicas pediam SMS, e muitas pediam WhatsApp (`[10:06]`).

## Opções consideradas

1. **Continuar só no e-mail, melhorando o texto e o horário**, por exemplo com envios 24h e 2h antes (Marcos, `[10:12]`). Helena: "não resolve. o paciente não abre o e-mail" (`[10:14]`). Rafael concordou (`[10:15]`).
2. **WhatsApp.** Juliana: "whatsapp oficial hoje é bem burocrático. sms dá pra fazer rápido" (`[10:10]`).
3. **SMS por provedor externo.** Rafael: "provedor externo, não vou inventar nada. olhei o Twilio, API simples e tem número brasileiro" (`[10:18]`).

## Decisão

Opção 3: "vamos de SMS" (`[10:15]`), pelo Twilio, plugado como implementação da [ADR-006](ADR-006-interface-canal-lembrete.md).

A implementação foi `8aad430` (2020-03-12, `SmsTwilio` e `config/lembretes.php`), seguida de `ecca671` (2020-03-16), que muda o padrão de `LEMBRETES_CANAL` de `email` para `sms`. O SMS entrou em produção primeiro nas três parceiras (`[2020-03-16 11:45]`).

**Needs Input:** só o Twilio aparece nas fontes. Falta saber se outros provedores de SMS foram comparados e com quais critérios, além de "API simples e número brasileiro".

**Needs Input:** com o padrão `sms`, o canal de e-mail continuou no código, mas fora do padrão, de 2020-03-16 a 2023-12-05 (`5b4aca3`). Falta saber se alguma clínica continuou recebendo e-mail em produção e quando o e-mail deixou de ser usado de fato.

## Consequências

### Positivas

- Resolve o problema que o time associava ao e-mail não lido. As fontes não trazem o efeito do SMS na taxa de faltas de 2020.

### Negativas

- Custo por mensagem. Helena perguntou "quanto custa cada sms mesmo?", e a planilha não está nas fontes (`[2020-03-11 14:12]` e `[14:15]`).
- Em 2023, o SMS ainda era "o 18% do piloto. é caro por mensagem e paciente lê muito menos que whatsapp" (`contexto/slack/geral.md`, `[2023-09-12 10:18]`). Isso motivou a [ADR-015](ADR-015-whatsapp-como-canal-principal-com-fallback-sms.md).
- Houve dependência de um provedor externo com instabilidade: em 2024-03-11, timeouts do Twilio deixaram jobs presos (`contexto/slack/arquitetura.md`, `[2024-03-12 09:50]`).

## Evidências

- Commits: `8aad430`, `ecca671`, `13eb367` (telefone sem DDD), `4c4d6a8`.
- Arquivos: `app/Lembretes/Canais/SmsTwilio.php`, `config/lembretes.php`, `app/Lembretes/Telefone.php`.
- Rastros: `contexto/slack/arquitetura.md` (2020-03-10 a 2020-03-16) e `contexto/slack/geral.md` (2023-09-12).
