# 08 — Qualidade e engenharia

## O método: SDD + TDD "com dente"

**Nada que muda comportamento entra sem spec citando o arquivo, sem teste que o runner alcança e, no nível mais alto,
sem mutante que prove que a assertiva pega defeito.** O método é desenvolvimento orientado a especificação (SDD) com
testes escritos antes (TDD), e a máquina cobra cada etapa.

| Camada | Pergunta | Quem cobra |
|---|---|---|
| Spec | está escrito antes de existir? | gate "a spec cobre o diff" e gate de forma da spec |
| Teste | existe teste que o runner alcança? | gate da dívida de testes |
| DDL aplicado | arquivo já aplicado mudou ou sumiu? | gate de DDL imutável |
| Ordem | o teste viu vermelho antes do verde? | revisão da PR, com a saída colada na spec |
| Mutante | a assertiva pega defeito? | runner de mutação sobre as tabelas de mutantes de cada spec |
| Oráculo | o número afirmado foi medido? | regra do projeto: todo número cita o arquivo de onde saiu, ou diz "não medido" |

### Níveis de mudança

| Nível | Exemplo | O que se entrega |
|---|---|---|
| L1 | descrição de coluna, seed, comentário | spec de uma página |
| L2 | código em superfície existente que nenhuma DAG ligada executa | spec e teste que reprova antes e passa depois |
| L3 | superfície nova, DDL em conta viva, qualquer coisa que roda em produção | ciclo completo: vermelho e verde duas vezes, tabela de 8 a 12 mutantes rodada duas vezes, revisor cético em subagente |

A regra é usar o menor nível que cabe, porque rigor custa tempo de sessão.

### Specs com delta e requisitos vigentes

Cada mudança é uma pasta em `specs/` (cerca de 870 em novembro de 2026) com superfície, nível, cenários, evidência e
uma seção de delta por capacidade (requisito adicionado, modificado ou removido). Duas ideias vieram do OpenSpec, sem
o CLI dele: o delta e o "arquivamento", que reaplica os deltas em ordem e regenera um arquivo de requisitos vigentes
por capacidade (mais de 40 capacidades: ingestão, LGPD, plataforma EKS, score de lead, migração, etc.). O vigente é
gerado; o gate reprova quem o edita à mão ou deixa de regenerá-lo.

### A dívida de testes só encolhe

Uma lista de superfícies Python sem teste, com o motivo de cada uma, é lida **da base do diff**: a PR que converte uma
superfície tira a linha e traz o teste juntos, e a lista não pode crescer.

## Gates

| Gate | Defeito que impede |
|---|---|
| Staging sem regra de negócio | 114 das 150 views antigas tinham regra embutida |
| Mart sem filtro, junção, `CASE` ou agregação | 85% das views antigas filtravam algo que o painel não mostrava |
| Todo fato declara o grão e o testa | 42 de 150 views tinham grão mais fino que a chave |
| Unidade de negócio e cliente são coluna, nunca prefixo de nome | a mesma regra implementada duas vezes com prefixos diferentes |
| Todo modelo e toda DAG declaram uma unidade de negócio | desacoplar uma unidade exigia listar peça por peça |
| Sintaxe por dialeto (Postgres no contrato, Snowflake no resto) e um `GRANT` por papel | concatenação válida num banco e inválida no outro |
| Coluna referenciada existe entre CTEs e entre modelos, sem warehouse (`sqlglot`) | pegar coluna inexistente antes de qualquer execução no warehouse |
| Gerado não se edita à mão | SQL gerado alterado manualmente |
| Nenhum e-mail de aluno ou CPF em claro | o catálogo do legado guarda o texto de objetos de produção |
| Arquitetura | banco, schema, DAG ou pasta fora do `architecture.yml` |
| Nomes | objeto fora da taxonomia em inglês; palavra fora do vocabulário controlado |
| Pouso | escrita no S3 que não passa pela guarda de chave |
| Workflows (`actionlint` e `shellcheck`) | expressão malformada num workflow, que só apareceria na hora do deploy |
| Uma versão por action | `checkout@v4` num workflow e `@v5` noutro |
| Forma da fila | tarefa fora do formato, changelog, handoff ou "prompt de próxima sessão" |

**Os gates se autotestam.** Cada um tem um modo que introduz o defeito de propósito e verifica que a regra reprova, e
que **não** reprova quando o mesmo texto aparece só num comentário. A primeira versão de um gate era `grep` e barrou o
próprio repositório por um `CASE WHEN` escrito no comentário que explicava a regra.

## CI

| Job | Detalhe |
|---|---|
| Gates | todos os gates acima, em segundos, sem tocar no Snowflake |
| pytest | cerca de 470 arquivos de teste, em quatro fatias paralelas; testes carregam o DagBag real, as funções de ingestão, o alerta e os workflows |
| Imagem | build do Docker na PR |
| Mutantes | as tabelas das specs tocadas pelo diff, em até 16 fatias, duas rodadas |
| dbt | só na fila de merge e só quando o diff toca o dbt |

O job de dbt foi desenhado para custar pouco:

- **Warehouse próprio**, X-Small, com cota mensal própria.
- **Seleção:** `state:modified+` contra a base da fila de merge, mais os ancestrais que diferem do último build verde
  de produção (o SHA vem do `PLATFORM.OPS.DBT_RUNS`). O resto vem de produção por `--defer`. Antes disso, o CI
  reconstruía a linhagem inteira desde o LAKE e chegou a 44% do compute da conta numa semana.
- **Clone** só dos incrementais que o build toca, numa consulta.
- **Elementary desligado** no CI, salvo em PR que muda versão do dbt ou de pacote.
- **Medido:** de 2 a 4,7 minutos por execução na fila de merge.

Os checks obrigatórios do `main` são o agregador dos gates e do pytest, o gate de spec e o agregador dos mutantes; os
agregadores falham se uma fatia for cancelada ou pulada.

## Testes de dados

- **Grão:** todo fato compara `count(*)` com `count(distinct <chave>)`.
- **Testes singulares** (47 em novembro de 2026), cada um com o defeito que previne. Exemplos: "contato com opt-out não
  recebe mensagem", "o fato diário bate com o fato de origem", "a identidade numera pessoas sem lacunas", "a foto
  legada não traz e-mail", "a conciliação das lojas de app fica dentro de 1%", "o custo do WhatsApp bate com a fatura".
- **Testes genéricos próprios**, cada um com o defeito descrito.
- **Unit tests do dbt** para regras de modelos intermediários e marts.
- **Canal desconhecido** vira `nao_mapeado`, e um teste falha se passar de 5% das sessões do dia.
- **Evento não catalogado** entra no funil como tal, e um teste falha acima de 2% dos eventos do dia.

## Revisões céticas periódicas

O projeto passou por sete revisões críticas datadas. Na sexta, sete revisores céticos (um por área: entregas, dbt,
ingestão, conta Snowflake, método e CI, documentação e infraestrutura, e as trilhas do dado da origem ao consumidor)
receberam o mesmo briefing: achado só com evidência (arquivo e linha), cenário de falha concreto e a consulta que o
confirmaria. Saíram 101 achados; o que dependia da conta foi medido em leitura, e o que a conta desmentiu foi
rebaixado. Cada achado virou tarefa na fila ou correção.

## A fila de tarefas

- **Uma pasta por frente, um arquivo por tarefa, uma linha cada** (cerca de 270 tarefas em novembro de 2026).
- A tarefa concluída sai com `git rm` na PR que a resolve.
- Não existe changelog, lista de pendências em documento nem "prompt de próxima sessão": o estado mora no código e
  na fila, e a documentação explica o porquê.
- A tarefa diz quem decide; qualquer pessoa do time de seis decide sozinha o que é decisão de projeto.

## Convenções

- **Nomes em inglês, padrão dbt:** `stg_<sistema>__<entidade>`, `base_`, `int_`, `fct_`, `dim_`; chave
  `<sistema>_<entidade>_id`; horário de São Paulo com sufixo `_at_brt`; booleano `is_`/`has_`. O nome antigo fica em
  metadado. Toda palavra de nome está num vocabulário controlado; a palavra nova entra na PR que a usa.
- **Documentação, comentário e commit em português.**
- **Todo horário em São Paulo** por macro, nunca por conversão implícita.
- **Antes de todo push**, `make pronto` (cerca de um minuto) roda o que mais reprova no CI.
- **PR sempre a partir do `main`**, nunca empilhada.

## Desenvolvimento com IA

O projeto é desenvolvido em par com o Claude Code em praticamente toda sessão, com regras explícitas:

- um prompt de projeto versionado no repositório (dezenas de versões), que é a fonte da verdade das regras;
- sem pedido explícito na sessão, o agente não roda DDL ou DML no Snowflake, não mexe em DAG de produção e não faz
  merge; `SELECT` e `SHOW` são livres;
- o agente usa uma credencial própria na conta, sem `ACCOUNTADMIN`;
- revisores céticos em subagentes nas mudanças de nível L3 e nas revisões periódicas;
- skills do agente versionadas no repositório.
