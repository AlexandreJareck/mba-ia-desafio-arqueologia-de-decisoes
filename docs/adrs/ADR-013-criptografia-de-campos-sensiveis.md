# ADR-013: Criptografia de CPF e notas clínicas por campo, com hash com chave para a busca por CPF

- **Status:** Accepted
- **Data:** 2022-05-04
- **Decisores:** Rafael Lima, por orientação de Paula Mendes (DPO)
- **Relações:** nenhuma declarada nesta ADR. A [ADR-014](ADR-014-schema-unico-com-tenant-id.md) declara `depends on` esta.

## Contexto

Depois do incidente de 2022-04-12, o time avaliava deixar de separar as clínicas em schemas ([ADR-014](ADR-014-schema-unico-com-tenant-id.md)). A DPO foi consultada e respondeu por escrito em 2022-05-03 (`contexto/emails/2022-05-03-dpo-criptografia.md`).

## Opções consideradas

1. **Confiar só na criptografia em repouso do banco gerenciado.** A DPO avaliou que ela "não basta": protege contra alguém levar o disco ou um backup, mas não contra o acesso pela aplicação ou contra "uma consulta mal escrita que traga registros de outra clínica" (e-mail, item 2).
2. **Criptografia na aplicação, campo a campo**, para as notas clínicas (dado de saúde) e o CPF (e-mail, item 1).
3. Para a busca por CPF, que a recepção usa "o tempo todo", guardar uma "impressão digital" do CPF: um hash com chave secreta, mantida separada do banco (e-mail, item 3).

## Decisão

Opções 2 e 3, a serem colocadas em produção **antes** de qualquer unificação, sem "criptografar depois" (e-mail, item 4). Rafael aceitou em 2022-05-04 09:15: "Vamos fazer a criptografia de CPF e notas clínicas antes de qualquer unificação, com o hash para a busca por CPF do jeito que você descreveu". No mesmo dia, ele encaminhou ao time.

A implementação foi de 2022-05-10 a 2022-05-24:

- `1be1d22`: cast `encrypted` em `Paciente::cpf` e `Agendamento::notas_clinicas`;
- `98ff77d`: `cpf_hash` com HMAC-SHA256 em `app/Criptografia/HashCpf.php`, e a chave em `config('app.cpf_hash_key')`;
- `1896d92`: comando `pacientes:criptografar` para os dados existentes;
- `0b019de`: testes.

A ata de 2022-05-20 registra os casts e o `cpf_hash` "em produção desde 17/05" e confirma que esta ADR era condição da ADR-014.

## Consequências

### Positivas

- Quem lê a tabela diretamente vê o CPF e as notas embaralhados.
- A busca por CPF continua funcionando pelo `cpf_hash`, em `PacienteController::busca`, e o cadastro rejeita CPF duplicado comparando o hash.

### Negativas

- O banco não consegue mais buscar por trechos do CPF nem das notas, porque só existe comparação exata via hash. Isso decorre do desenho.
- Há duas chaves para guardar fora do banco: a `APP_KEY` e a `CPF_HASH_KEY`. **Needs Input:** as fontes não dizem onde essas chaves ficam em produção nem como seriam rotacionadas.
- A DPO também recomendou atualizar o RIPD e restringir e registrar o acesso direto ao banco de produção (e-mail, "Além disso"). **Needs Input:** nada nas fontes confirma que isso foi feito.

## Evidências

- Commits: `1be1d22`, `98ff77d`, `1896d92`, `0b019de`.
- Arquivos: `app/Criptografia/HashCpf.php`, `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Console/Commands/CriptografarDadosPacientes.php`, `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`.
- Rastros: `contexto/emails/2022-05-03-dpo-criptografia.md` (mensagens de 2022-05-03 e 2022-05-04) e `contexto/atas/2022-05-20-reuniao-tenancy.md` ("Condição para a migração").
