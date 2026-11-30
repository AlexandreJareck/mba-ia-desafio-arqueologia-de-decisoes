# Registro de revisão das saídas de IA

Artefato intermediário (não é ADR). Este registro guarda, em ordem, cada saída de IA que foi conferida contra as fontes, e os erros encontrados nessa conferência. O README da raiz resume este arquivo.

Convenção das citações: `ARQ:n` é a linha `n` de `contexto/slack/arquitetura.md`, e `GER:n` é a linha `n` de `contexto/slack/geral.md`. O tamanho dos arquivos no commit base `683762f` é de 178 linhas no ARQ e de 127 linhas no GER, segundo `wc -l`.

## Revisão 1: descoberta independente de candidatos (subagente Claude Sonnet)

O prompt 1 do README foi enviado a um subagente sem acesso às minhas conclusões. Ele devolveu 14 candidatos e 8 descartes. Cada linha citada foi conferida com `sed -n '<n>p'` nos arquivos do commit base.

| # | Afirmação da IA | Verificação | Resultado |
|---|---|---|---|
| 1 | A migração para a AWS "terminou na sexta", citada como **GER:105**, mensagem de 2021-06-07. | `sed -n 105p contexto/slack/geral.md` devolve `[2023-10-17 15:05] Helena Duarte: perfeito, vou colocar no slide`. O `#geral` só começa em 2022 (cabeçalho do export). A mensagem real está em **ARQ:105**: `[2021-06-07 09:35] Rafael Lima: ... a migração da VPS pra AWS terminou na sexta`. | **Erro.** Canal trocado. A ADR-010 cita `contexto/slack/arquitetura.md`, com data e hora. |
| 2 | A janela de sábado da unificação foi citada como **GER:147**. | `contexto/slack/geral.md` tem 127 linhas, então a linha 147 não existe. A mensagem está em **ARQ:147**: `[2022-06-27 09:10] Thiago Fonseca: janela de sábado concluída`. | **Erro.** Citação inexistente. A ADR-014 cita o `#arquitetura`. |
| 3 | "app 3.0 still on v1" foi citado como **GER:157**. | A linha 157 não existe no `contexto/slack/geral.md`. A mensagem está em **ARQ:157**, `[2023-08-01 14:30]`. | **Erro.** É o mesmo padrão de troca de canal. A ADR-008 cita o `#arquitetura`. |
| 4 | "fechado: redis + worker dedicado" foi citado como **ARQ:25**. | ARQ:25 é `[2020-02-12 10:15] Rafael Lima: database eu não queria...`. A frase citada está em **ARQ:31** (`10:25`). | **Erro.** Linha errada, embora o arquivo esteja certo. As ADRs passaram a citar data e hora em vez do número da linha. |
| 5 | Na ADR candidata de sessões no Redis, foi apontada como "divergência entre fontes" a distância de 7 dias entre a decisão (2021-08-10) e o commit `4e96d46` (2021-08-17). | O critério do desafio trata de divergência sobre o **motivo**. Implementar uma semana depois não contradiz nenhuma fonte, porque o Slack de 2021-08-13 combina o deploy para a segunda-feira. | **Erro de classificação.** Não foi registrado como divergência na ADR-012. |
| 6 | Unificação: o motivo é o deploy (ata) e o custo é contestado (GER:103). | `sed -n 103p contexto/slack/geral.md` confirma a fala da Helena de 2023-10-17. A ata de 2022-05-20 diz "Não foi motivo da escolha". | Correto. Foi usado na ADR-014. |
| 7 | `CanalLembrete`: alternativas marcadas como "NO SOURCE". | ARQ:56 (`2020-03-10 10:24`) diz "o job não chama o Twilio direto", o que descarta explicitamente chamar o provedor de dentro do job. | **Parcialmente errado.** Existe uma alternativa registrada. A ADR-006 a cita. |
| 8 | Não listou o envio síncrono de 2019 nem os anexos em disco local como decisões. | O `docs/ARQUITETURA.md` (2019) descreve os dois como arquitetura vigente, e as decisões de 2020-02-12 e 2021-08-10 os substituem explicitamente (ARQ:16-31, ARQ:114-121). | Omissão. Foram mantidos como ADR-003 e ADR-004, ambos com status `Superseded`. |

O que a revisão mudou na entrega:

1. Todas as citações de Slack nas ADRs passaram a usar o arquivo mais o carimbo `[AAAA-MM-DD HH:MM]`, que pode ser conferido com `grep`, no lugar do número de linha.
2. O que a IA pôs como "disagreement" só entra como divergência quando duas fontes discordam do porquê.

## Revisão crítica independente das ADRs, do HLD e do C4

O resultado está na seção seguinte.

### Revisão 2: avaliador adversarial (subagente Claude Opus 5.5, prompt 2 do README)

O subagente devolveu 10 achados. Cada um foi conferido antes de qualquer correção.

| # | Achado | Verificação | Resultado |
|---|---|---|---|
| 1 | A ADR-014 apresenta como escolhido o "`tenant_id` no payload dos jobs", mas o código o removeu. | `git show 827b1b7 -- app/Jobs/EnviarLembreteAgendamento.php` mostra que `public $tenantId` foi removido e que o construtor virou `__construct($agendamentoId)`. | **Procedente. Era um erro meu, do agente principal:** tratei o plano da ata como a implementação. A ADR-014 ganhou a seção "Divergência entre o plano da ata e o código", com o porquê da remoção como Needs Input. |
| 2 | A ADR-015 muda a decisão de "um canal para todos" da ADR-006 sem um par amends/amended by. | `16d93d2` troca `'canal' => env(...)` por `'canais' => ['whatsapp','sms']` e muda `app/Lembretes/CanalLembrete.php`. | **Procedente.** Foi criado o par `ADR-015 amends ADR-006` nas duas ADRs, no índice e no Mermaid, no lugar do `depends on`. |
| 3 | O piloto de julho e agosto de 2023 é anterior ao primeiro commit de WhatsApp (`174d1ba`, 2023-09-05). | `contexto/slack/geral.md` `[2023-09-12 10:02]` e `git log`. | **Procedente.** Entrou como Needs Input na ADR-015. |
| 4 | A ADR-010 liga `69b2887` e `d93c79b` à AWS e diz que a migração "torna possível" várias instâncias, sem fonte. | Nenhum rastro faz essa ligação. Só o `cad4e26` diz "vps". | **Procedente. Era um erro meu, do agente principal:** inferência apresentada como fato. Os dois commits passaram a ser "próximos no tempo, ligação Needs Input", e a consequência foi reescrita como fato posterior, sem causalidade. |
| 5 | O HLD não linka a ADR-010. | `grep ADR-010 docs/HLD.md` não encontrou nada. | **Procedente.** O link foi adicionado. |
| 6 | O HLD atribui "centenas" ao LEIA-ME. | `grep centenas contexto/LEIA-ME.md` não encontrou nada. A palavra está no `README.md` do commit base, na linha 3. | **Procedente. Era um erro meu, do agente principal.** A citação foi corrigida. |
| 7 | O C2 diz que a aplicação web despacha jobs. | `grep -rn dispatch app` mostra que o único job despachado está em `EnfileirarLembretes` (scheduler). O `Agendamento.php:86` despacha um evento síncrono. | **Procedente.** O rótulo virou "Sessões e cache", e entrou a relação do scheduler com o Sentry. |
| 8 | Duas citações juntam falas de pessoas diferentes (índice e ADR-008). | `[2023-07-05 10:04]` é da Beatriz e `[10:05]` é do Rafael. `[2021-02-17 10:02]` é da Beatriz e `[10:03]` é do Rafael. | **Procedente.** Cada fala agora é atribuída a quem a disse. |
| 9 | Faltava avaliar Sentry, eventos e listeners, e o scheduler em contêiner. | Os commits existem, e esses itens não estavam no índice. | **Procedente.** Os três entraram como descartes, com a justificativa pelos 3 Es. |
| 10 | A ADR-012 é fraca no critério "estrutural". | É uma mudança de uma linha de configuração, mas que move o estado das sessões para fora da instância. | **Mantida.** Ela é necessária para a aplicação rodar com várias instâncias, e as fontes a tratam como uma decisão própria (`[2021-08-10 11:06]`). |

### Revisão 3: agente revisor de ponta a ponta (subagente Claude Opus 5.5, depois da publicação)

Um agente sem o histórico do trabalho clonou o fork, rodou os próprios scripts e conferiu os 26 critérios. Resultado: 26 PASS, com achados de severidade baixa e média-baixa.

| Achado | Verificação | Resultado |
|---|---|---|
| A ADR-004 e a ADR-011 citam `storage/app` + `anexos` como caminho, mas a subpasta nunca foi versionada. | `git log main --oneline -- storage/app/anexos` volta vazio. O meu script de verificação só extraía caminhos com extensão de arquivo, então não pegou o caso. | **Procedente. Era um erro meu, do agente principal.** A citação passou a ser `storage/app`, que tem histórico, com a subpasta descrita como criada em tempo de execução. Também ampliei a varredura para todo termo com barra entre crases e reescrevi nomes de pacote e de imagem Docker sem crases. |
| A hospedagem numa VPS única em 2019 (ata §2) e o Postgres não têm ADR nem descarte. | A ata registra "Hospedagem: uma VPS contratada pelo Rafael" e "Banco: Postgres". | **Resolvido por decisão do autor da entrega: descarte.** A VPS entrou no índice como candidato descartado, com a justificativa pelos 3 Es: a ata a registra sem motivo nem alternativa, e o ciclo dela já está no contexto da ADR-010. O Postgres não muda de 2019 até o HEAD e é parte da ADR-001 e da ADR-002 (escolha de stack). |
| A ADR-008 junta "API no monólito" e "versão na URL". | São a mesma discussão de `[2021-02-17]`, com o mesmo fechamento às `10:30`. | Mantida como uma decisão só: a localização da API é contexto, e o que se decidiu ali foi o versionamento. |
