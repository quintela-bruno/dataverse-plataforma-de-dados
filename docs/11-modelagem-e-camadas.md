# 11 — Modelagem e camadas

Retrato de novembro de 2026: 368 modelos SQL e 2 modelos Python no dbt, 31 seeds, 31 macros, 47 testes singulares e
mais de 80 arquivos YAML de propriedades, testes e unit tests.

## Por que três camadas

Na conta antiga havia de quatro a sete saltos entre o painel e a tabela física, e cada salto era um lugar a mais
onde um filtro podia entrar sem ficar visível. Três camadas com papéis exclusivos dão a cada pergunta um único
lugar onde a resposta pode estar:

| Pergunta | Camada | Banco e schema |
|---|---|---|
| "Este campo vem de onde?" | staging: o nome do modelo diz a tabela de origem | `TRANSFORM.STAGING` |
| "Esta métrica é calculada como?" | intermediate: toda regra e toda junção | `TRANSFORM.INTERMEDIATE` |
| "Por que o painel mostra isso?" | mart: só projeção de colunas; a resposta está no intermediate | `ANALYTICS.<etapa>` ou `ANALYTICS.PII` |

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
  subgraph LAKE["LAKE (bruto, Iceberg)   "]
    R1[("PAYLOAD + procedência")]
  end
  subgraph STG["STAGING: 186 modelos   "]
    S1["stg_(sistema)__(entidade)"]
    S2["base_ 1:1 com a origem"]
  end
  subgraph INT["INTERMEDIATE: 53 modelos   "]
    I1["int_: junções, regras, identidade"]
  end
  subgraph MRT["MARTS: 129 modelos   "]
    M1["fct_ e dim_ por etapa do funil"]
    M2["PII: fct_ e dim_ com e-mail ou telefone"]
  end
  R1 --> S2 --> S1 --> I1 --> M1
  I1 --> M2

    class R1,M1 dados
    class S1,S2,I1 app
    class M2 seg
    style LAKE fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    style STG fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    style INT fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    style MRT fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
```

## Staging

| Regra | Detalhe |
|---|---|
| Uma pasta por sistema de origem | 16 pastas; o staging das réplicas Postgres é **gerado** a partir do catálogo e não se edita à mão |
| Só tipagem, renomeação e sentinela → NULL | nenhum `CASE`, `IFF` ou `DECODE`: um gate reprova regra de negócio no staging, inclusive no gerado |
| Tabela incremental por chave | guarda a última versão de cada registro; o LAKE é pouso, e o staging é o histórico |
| Bases 1:1 | quando a composição junta duas origens, ela é uma view fina sobre bases 1:1 (`base_`) |
| Bases de carga completa sem `full_refresh` | guardam a união das chaves, para um registro antigo não perder a referência quando a origem apaga a chave |
| Horário de São Paulo | por macro, nunca por conversão implícita |
| Staging do lake fica view | materializar modelo sem consumidor gastaria crédito todo dia; materializar é decisão por consumo medido |

## Intermediate

- Toda regra mora aqui, escrita uma vez: atribuição de canal (seis funções transcritas da conta antiga e testadas
  contra ela), unidade de negócio do contato, regra de booking, regra da base de alunos.
- **Grão declarado** em comentário padronizado e testado (`count(*)` contra `count(distinct <chave>)`).
- **Cofre de identidade:** um modelo atribui um `person_id` a cada pessoa a partir de e-mail e telefone normalizados.
  O telefone leva a pessoa do e-mail; testes provam que a numeração não tem lacunas e que todo e-mail de contato tem
  pessoa. A anonimização troca e-mail e telefone no cofre, mas mantém a pessoa e o hash da chave: uma identidade
  apagada que a origem traz de volta não renasce como outra pessoa.
- Modelos usados por mais de um mart moram na pasta do mart que alimentam.

## Marts: o produto por etapa do funil

Cada pasta de marts vira um schema do `ANALYTICS` com o nome dela. Quem lê o produto lê todos os schemas das etapas;
o `PII` é à parte.

| Schema | Modelos | O que tem (exemplos) |
|---|---:|---|
| `CORE` | 6 | dimensões comuns: datas, calendário de eventos, unidades de negócio, câmbio, parceiros, catálogo de eventos de interesse |
| `REACH` | 5 | investimento em mídia por dia; alcance social; busca orgânica |
| `TRAFFIC` | 8 | tráfego e visitas diárias, eventos de interesse, landing pages, erros e Web Vitals do site |
| `CONTACTS` | 8 | contatos, formulários e entradas, sem dado pessoal |
| `LEADS` | 12 | leads; jornada de checkout e recuperação; score de lead, histórico, drift e monitoramento |
| `SALES` | 12 | bookings, transações, parcelas, cobranças, planos, convênios, conciliação das lojas de app, custo de WhatsApp |
| `STUDENTS` | 10 | contratos de alunos, alunos ativos por dia, contratos corporativos, nota de renovação |
| `PRODUCT` | 16 | uso do produto por dia, contrato, métrica e item; aprendizagem; redações; logins; NPS; provas |
| `MESSAGING` | 12 | engajamento de CRM, emissões de gatilhos com grupo de controle, conversas de atendimento, tickets, custo de e-mail e de WhatsApp |
| `PERFORMANCE` | 34 | funil de aquisição por dia, canal, campanha, página, dispositivo e checkout; atribuição; coortes; metas diárias e horárias; relatórios; mix de mídia |
| `PII` (pasta de privacidade e modelos marcados) | 6 + modelos marcados | pedidos de exclusão, retenção, identidades, lista de supressão, violações de opt-out e as tabelas com e-mail ou telefone |

O funil de aquisição é o centro do produto: investimento → alcance → cliques → tráfego → contatos → leads → vendas →
bookings, por dia e unidade de negócio, com metas e cancelamentos. O modelo consolidado não recalcula nada que já
tenha dono: cada número vem do fato que o produz. Ele substitui uma agregação da conta antiga que varria terabytes
por dia para produzir uma linha por dia × canal × unidade.

A atribuição de canal tem duas réguas no produto: a regra de toque (primeiro e último) e uma atribuição orientada a
dados por cadeia de Markov de primeira ordem com *removal effect*, calculada no CRM próprio e trazida como fato.

## Estratégias incrementais

| Tipo de modelo | Estratégia | Janela |
|---|---|---|
| Staging | `merge` por chave, filtrando o que pousou depois da marca do modelo | contínua |
| Fatos diários | `delete+insert` por data | reprocessa 7 dias; 30 em vendas |
| Fatos sobre fotos | última foto de cada dia ou aba | — |

Um teste de setembro de 2026 provou que uma linha que muda de unidade de negócio entre execuções não duplica.

## Regras de modelagem cobradas pelo CI

1. Nenhuma regra de negócio no staging.
2. Todo fato declara o grão e tem teste de unicidade da chave.
3. Unidade de negócio e cliente são coluna, nunca prefixo de nome de objeto.
4. Toda coluna referenciada existe, entre CTEs e entre modelos, verificada com `sqlglot` sem warehouse.
5. Mart não filtra, não junta, não agrega: projeta colunas.
6. Todo modelo declara uma unidade de negócio por tag (`bu_<sigla>`, ou `bu_all` quando é de várias).
7. Nada gerado se edita à mão.
8. Nenhum e-mail ou CPF literal.
9. Nome em inglês, com prefixo da camada e palavras do vocabulário controlado.

## Unidade de negócio: coluna e tag

- **A coluna diz de quem é a linha.** O dado comum fica num fato só, com a coluna da unidade.
- **A tag diz de quem é a peça.** Um modelo que só existe para uma unidade leva a tag dela.
- Com isso, `dbt ls -s tag:bu_<sigla>` lista as peças de uma unidade, e `dbt build --exclude tag:bu_<sigla>` constrói
  o resto sem ela.
- No Snowflake, o dbt aplica a tag `BU` a cada objeto que constrói em produção (post-hook), e o custo por consulta
  carrega a unidade no `QUERY_TAG`.

## Seeds

31 arquivos CSV, cada um com a origem descrita no YAML (de/para, catálogo de eventos, convênios, planos). Dado pessoal
nunca é seed.

## Testes

| Tipo | Exemplo do que protege |
|---|---|
| Grão | soma sobre fato com chave repetida |
| Singular | opt-out recebendo mensagem; fato diário que não bate com o fato de origem; foto legada com e-mail; conciliação das lojas fora de 1% |
| Genérico próprio | cada um com o defeito que previne descrito no YAML |
| Unit test do dbt | a regra de um modelo com entradas e saída esperada, sem dado real |
| Porcentagem tolerada | canal não mapeado acima de 5% das sessões; evento não catalogado acima de 2% |
| Crítico | a falha vira linha no `PLATFORM.OPS` e alerta |

## Machine learning dentro do dbt

- Os artefatos de cada versão de modelo (o modelo treinado, um *card* com as métricas e um manifest) ficam versionados
  numa pasta do projeto dbt.
- Dois modelos Python do dbt aplicam os artefatos no Snowflake e gravam as previsões do dia no intermediate; os marts
  projetam a lista final.
- A escolha do modelo de score de lead passou por uma bateria comparativa (LightGBM, XGBoost, CatBoost, EBM, regressão
  logística e ensembles), com validação fora do tempo, correção de Holm para comparações múltiplas e revisão
  independente dos números. O LightGBM foi escolhido por empatar com o melhor e ser mais simples de servir; o cartão
  de regras do legado segue ao lado, para comparar e para voltar.
- O histórico das previsões em modo sombra fica numa tabela própria, que o monitor diário usa para calibração e drift.

## Linhagem

A linhagem coluna a coluna tem três degraus: da tabela no sistema de origem ao `PAYLOAD` (pelos contratos das DAGs e,
no CRM, pela leitura das views de contrato com `sqlglot`), do `PAYLOAD` ao modelo e de modelo a modelo, em ordem
topológica. Ela também lista onde o tipo inferido diverge do tipo real no Snowflake.
