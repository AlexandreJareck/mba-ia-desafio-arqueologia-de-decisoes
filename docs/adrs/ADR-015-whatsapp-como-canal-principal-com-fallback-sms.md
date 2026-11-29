# ADR-015: WhatsApp pela Cloud API da Meta como canal principal dos lembretes, com fallback para SMS

- **Status:** Accepted
- **Data:** 2023-09-12
- **Decisores:** Rafael Lima, Marcos Teixeira, Juliana Prado, Beatriz Nogueira
- **Relações:**
  - Amends [ADR-007](ADR-007-sms-via-twilio-para-lembretes.md). O SMS continua, mas como fallback.
  - Amends [ADR-006](ADR-006-interface-canal-lembrete.md). A ADR-006 previa um canal único para todos, vindo da configuração. Esta ADR o troca por uma cadeia de canais (`CanalComFallback`), mantendo a interface.

## Contexto

O WhatsApp era pedido desde 2020 e tinha sido adiado por ser "bem burocrático" (`contexto/slack/arquitetura.md`, `[2020-03-10 10:06]` e `[10:10]`). Em julho e agosto de 2023 houve um piloto com 40 clínicas, em que as faltas caíram de 18% para 11% (`contexto/slack/geral.md`, `[2023-09-12 10:02]`).

**Needs Input: como o piloto foi feito.** O piloto é de julho e agosto de 2023, mas o primeiro código de WhatsApp na `main` é o `174d1ba`, de 2023-09-05. As fontes não dizem com que código o piloto rodou (outra branch, script, envio manual) nem quando a decisão de testar o WhatsApp foi tomada. A data desta ADR é a do anúncio e do commit `16d93d2` (2023-09-12), que tornam o WhatsApp o canal principal para todas as clínicas.

## Opções consideradas

1. **Ficar só no SMS.** Thiago perguntou: "por que não ficamos só no SMS, já que funcionava?" Rafael: "o SMS é o 18% do piloto. é caro por mensagem e paciente lê muito menos que whatsapp" (`[2023-09-12 10:15]` e `[10:18]`).
2. **WhatsApp por um BSP (intermediário).** Juliana: "olhamos dois BSPs. cobram por mensagem em cima do que a meta já cobra, e seria mais um intermediário guardando dado de paciente" (`[10:24]`).
3. **WhatsApp direto pela Cloud API da Meta.** Rafael: "a Cloud API direta ficou simples: template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete" (`[10:25]`).

## Decisão

A opção 3, como canal principal. Rafael: "a partir de hoje o WhatsApp é o canal principal dos lembretes em todas as clínicas. SMS fica de fallback" (`[2023-09-12 10:00]`). O WhatsApp só vai para pacientes com `aceita_whatsapp`. Sem o aceite, ou se a mensagem falhar, "sai SMS como antes" (`[10:01]`). Marcos: entrou "como mais uma implementação do `CanalLembrete`, com uma cadeia que tenta o whatsapp e cai pro sms" (`[10:05]`).

A implementação foi de 2023-09-05 a 2023-09-19:

- `174d1ba`: `WhatsAppCloud`;
- `e1dc55f`: opt-in `aceita_whatsapp` no cadastro;
- `16d93d2` (2023-09-12): `CanalComFallback`, `FabricaDeCanais` e `config('lembretes.canais') = ['whatsapp', 'sms']`;
- `0e38e8f`: testes do fallback.

## Consequências

### Positivas

- Faltas menores no piloto, de 18% para 11%. O dado é de 40 clínicas, e Rafael pediu para divulgar só como "nas clínicas do piloto" (`[10:32]`).
- Sem intermediário guardando dado de paciente.
- A mudança no job foi mínima, graças à [ADR-006](ADR-006-interface-canal-lembrete.md).

### Negativas

- Depende do aceite do paciente. No momento da decisão, o aceite só existia no painel, e "no app entra na próxima versão" (`[10:09]`). No HEAD, a API `/api/v1` não tem endpoint de aceite.
- Passa a haver dois provedores externos, Meta e Twilio, e cada um tem seus próprios timeouts. O ajuste de timeout de 2024-03 (`83763e2`) foi motivado pelo Twilio.
- O template precisa ser aprovado no gerenciador da Meta (`[10:25]`).

## Evidências

- Commits: `174d1ba`, `e1dc55f`, `16d93d2`, `0e38e8f`.
- Arquivos: `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php`, `config/lembretes.php`, `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`.
- Rastros: `contexto/slack/geral.md` (2023-09-12 10:00 a 10:32) e `contexto/slack/arquitetura.md` (2020-03-10).
