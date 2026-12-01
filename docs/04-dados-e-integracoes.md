# 04 — Dados e integrações

## Fontes

Cada sistema de origem tem uma DAG de ingestão e um schema no `LAKE`. Os nomes internos dos sistemas de outros times
ficam de fora; a tabela os descreve pela função.

| Origem | Mecanismo | Cadência | Observação |
|---|---|---|---|
| CRM próprio (Zé Spot, Aurora PostgreSQL) | o Aurora exporta as views de contrato para o S3 (`aws_s3`), depois COPY | diária, de madrugada | 13 views de contrato e o histórico de eventos gravado por Firehose |
| Plataforma de atendimento (DescoFlow) | o sistema empurra NDJSON gzip de hora em hora para o pouso, com manifesto por tabela e rodada | diária, lendo as partições da janela | 15 tabelas; conferência pela soma dos manifestos |
| Banco transacional central (SQL Server) | o Airflow extrai com credencial só de leitura | diária | tabelas descobertas na hora |
| Réplicas Postgres de produtos | o Airflow extrai, um grupo por réplica | diária | 52 tabelas no inventário |
| Sistema acadêmico da pós-graduação | API | diária | — |
| Mídia paga (Google Ads, Meta, Bing, OpenAI Ads) | dlt | diária, relendo 28 dias | um grupo por plataforma, uma task por conta de anúncio |
| Social orgânico (Instagram, Facebook, LinkedIn, YouTube) | dlt | diária | — |
| Busca orgânica (Search Console, Bing Webmaster) | dlt | diária | — |
| GA4 | dlt | diária | régua para conferir a atribuição de canal do CRM |
| Google Sheets | API | diária | 16 abas: metas, curvas, budget, calendário, de/para |
| ERP, gateway de pagamento e lojas de aplicativo | relatórios por API | diária, relendo dias | fora do expurgo, porque a carga relê janelas |
| Banco Central (SGS) | API | diária | série de câmbio para custos em dólar |
| Sistema de tickets do atendimento ao aluno | API | diária | — |

O pipeline, das fontes aos destinos:

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
  subgraph f_src["Fontes   "]
    zs[("CRM próprio: views de contrato")]
    df["Atendimento: NDJSON.gz + manifesto, de hora em hora"]
    sql[("SQL Server e réplicas Postgres")]
    apis["APIs: mídia, social, busca, GA4, ERP, pagamentos"]
    gs["Google Sheets"]
  end
  subgraph f_ing["Ingestão (Airflow)   "]
    ext1["Extração: credencial só de leitura, dlt ou API"]
    pouso[("S3: pouso por tentativa")]
    cp["COPY + conferência de contagem"]
  end
  subgraph f_sf["Snowflake   "]
    lake[("LAKE: PAYLOAD + procedência")]
    stg["TRANSFORM.STAGING"]
    itm["TRANSFORM.INTERMEDIATE"]
    an[("ANALYTICS por etapa + PII")]
    ops[("PLATFORM.OPS")]
  end
  subgraph f_dst["Destinos   "]
    bi["Power BI, Desco Business, growth"]
    mcp["Claude via MCP"]
    n8["n8n (LGPD)"]
    rev["Reverse ETL: CRM, planilhas, Slack, ERP"]
  end

  zs -->|"aws_s3"| pouso
  df -->|"push"| pouso
  sql & apis & gs --> ext1 --> pouso
  pouso --> cp --> lake
  cp -.->|"ok, vazio ou divergente"| ops
  lake -->|"dbt (Cosmos)"| stg --> itm --> an
  an --> bi & mcp & n8
  an --> rev

  class zs,df,sql,apis,gs ext
  class ext1,cp,stg,itm,rev app
  class pouso,lake,ops dados
  class an destaque
  class bi canal
  class mcp ia
  class n8 seg
    style f_src fill:#FAFAF9,stroke:#78716C,stroke-width:1.5px,color:#1C1917
    style f_ing fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style f_sf fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    style f_dst fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

## Contratos de origem

### CRM próprio: views de contrato e JSON dentro de CSV

O CRM é do próprio time, então o contrato mora no banco dele, como views num schema dedicado, lidas por um papel que
enxerga só as tabelas nominalmente listadas (não um `GRANT` em tudo).

A extensão `aws_s3` do Aurora exporta só CSV, TEXT ou BINARY, sem Parquet. Com CSV, o COPY dependeria de uma lista de
colunas posicional entre dois repositórios, frágil diante de uma coluna nova no meio de uma view. A solução foi
exportar **uma linha JSON por registro**, num CSV de uma coluna só, que o Snowflake recebe em
`PAYLOAD VARIANT`:

- a ordem das colunas deixa de existir;
- coluna nova na origem não quebra a carga: aparece no `PAYLOAD` e espera até um modelo precisar dela;
- a tipagem fica no dbt, versionada e testada.

O contrato roda na máquina local contra um Aurora falso: o schema é um recorte do real, os arquivos de DDL são os
mesmos que vão para produção (montados, não copiados), e um *shim* reimplementa a função de export com a mesma
assinatura, gravando num MinIO. Um verificador confere 14 casos escolhidos a dedo (e-mail com maiúscula e com `+tag`
viram a mesma chave, por exemplo), em vez de milhares de linhas aleatórias.

### Plataforma de atendimento: manifesto por rodada

O contrato com o DescoFlow foi fechado em setembro de 2026: 15 tabelas transacionais em NDJSON gzip, de hora em hora,
com um manifesto por tabela e rodada (linhas, arquivos, bytes e a janela da marca d'água). A DAG lê os manifestos
**antes** do COPY e compara a soma declarada com o que entrou; qualquer diferença grava `divergente` e falha. Arquivo
sem manifesto entra e fica listado, porque a marca d'água do exportador já avançou e aquelas linhas não viriam de
novo.

## O pouso no S3

- **Uma convenção de chave só:** `<prefixo>/<objeto>/dt=AAAA-MM-DD/run=<execução>/t=<tentativa>/`.
- **Uma função monta e confere a chave.** Ela recusa prefixo que nenhum stage lê, objeto fora do padrão de nome, data
  inexistente e tentativa inválida. Toda escrita no pouso passa por ela.
- **Um gate lê as DAGs** e acha toda escrita no S3 (métodos do S3Hook e do boto3, operadores que gravam no S3, SQL que
  manda o banco exportar, `aws s3 cp` em comando de shell). Escrita que não passa pela guarda reprova a PR.
- **O papel do Airflow não tem `DeleteObject`.** O arquivo fica até a expiração do bucket: 7 dias para o que a
  plataforma extrai, 30 para o que a plataforma de atendimento empurra (ela não reenvia).
- **Reprocessar** dentro desse prazo é um COPY da pasta da tentativa registrada no `PLATFORM.OPS`; depois dele, é
  reabrir a janela na origem.

## A forma única do LAKE

Toda tabela do `LAKE` tem a mesma forma, sem exceção:

| Coluna | O que é |
|---|---|
| `PAYLOAD` | o registro como a origem o entregou (`VARIANT`) |
| `_FILE_NAME` | de qual arquivo do S3 a linha veio |
| `_FILE_ROW_NUMBER` | a posição dentro do arquivo |
| `_RUN_ID` | qual execução da DAG a trouxe |
| `_LOADED_AT` | quando o COPY rodou, no horário de São Paulo |

As quatro colunas de procedência respondem "de onde veio esta linha" com um `SELECT`. O COPY usa `PARSE_JSON` (JSON
malformado derruba a carga, em vez de virar NULL silencioso), `ON_ERROR = ABORT_STATEMENT` (pular arquivo é perder um
dia sem ninguém saber) e aponta para o diretório, não para o arquivo (o export divide arquivos grandes em partes).

## Incremental por tempo, nunca por hash

Um anti-join por hash das colunas-chave, técnica da ponte da conta antiga, não captura atualização de linha. Aqui o
corte é sempre uma coluna de tempo, escolhida objeto a objeto:

| Tipo de objeto | Coluna de corte | Por quê |
|---|---|---|
| Cadastro que o produto atualiza | `updated_at` | é o que o gatilho do produto mantém |
| Evento de interesse | `received_at` | evento atrasado (app offline, retentativa de webhook) tem a data de ocorrência no passado; cortar por ela perderia o registro |
| Formulário enviado | `submitted_at` | é imutável |
| Opt-out | carga completa | pequeno, e atraso aqui tem consequência legal |
| Tabelas pequenas sem marca d'água confiável | carga completa | dezenas de linhas |

O LAKE é append puro; quem resolve duplicata é o staging, onde a chave e a ordem de desempate são versionadas e
testadas.

## Camadas e produto

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
  L["LAKE.(sistema).(tabela): PAYLOAD + procedência"] --> S["TRANSFORM.STAGING: stg_ e base_ (tipagem, nomes, sentinela vira NULL)"]
  S --> I["TRANSFORM.INTERMEDIATE: int_ (junções e regras, grão declarado)"]
  I --> M["ANALYTICS.(etapa): fct_ e dim_ (projeção de colunas)"]
  I --> P["ANALYTICS.PII: fatos e dimensões com e-mail ou telefone"]
  M --> C["Power BI, Desco Business, Claude, growth"]
  P --> X["leitura por objeto: Power BI (2 views) e n8n (2 views)"]

    class L,M dados
    class S,I app
    class P,X seg
    class C canal
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
```

O produto é organizado pelas **etapas do funil**, um schema por pasta de marts: `CORE`, `REACH` (mídia e alcance),
`TRAFFIC`, `CONTACTS`, `LEADS`, `SALES`, `STUDENTS`, `PRODUCT`, `MESSAGING` e `PERFORMANCE`. O que tem e-mail ou
telefone vai para o `PII`, a tabela inteira. O detalhe está em [11 — Modelagem e camadas](11-modelagem-e-camadas.md).

## Destinos e consumidores

| Consumidor | Papel no Snowflake | Warehouse | O que lê |
|---|---|---|---|
| Power BI | `BI_READER` | `WH_BI` | o produto e, no `PII`, só duas views liberadas por objeto |
| Desco Business | `DESCO_BUSINESS_READER` | `WH_BI` | só o produto |
| Automações de growth | `GROWTH_READER` | `WH_BI` | só três etapas (alcance, vendas e performance) |
| Fluxo LGPD do n8n | `N8N_READER` | `WH_BI` | duas views de retenção e pedidos (por hash) e o registro da anonimização |
| Claude (MCP) | `MCP_READER` | `WH_MCP` | o produto e quatro tabelas de operação |
| Analistas fora do time | `ANALYST_READER` | `WH_DEV` | vê os bancos e lê o produto e o `PII` |

As entregas que saem pelo Airflow (CRM, planilhas, Slack, ERP) estão em [03 — Funcionalidades](03-funcionalidades.md).

## Retenção

| Onde | Quanto tempo | Regra |
|---|---|---|
| Pouso no S3 | 7 dias (30 para a plataforma de atendimento) | lifecycle do bucket; sem versionamento, porque a origem e o Snowflake já são a cópia |
| LAKE de carga completa | 30 dias, sempre mantendo a última carga | procedure de expurgo chamada pela `maintain_platform` |
| LAKE de carga por chave | sem expurgo | é o único histórico de versões consultável sem novo COPY |
| Staging | permanente, incremental por chave | guarda a última versão de cada registro |
| Fotos da conta antiga | permanentes, no schema `LEGACY` | congeladas, nenhuma carga escreve nelas |
| Bruto da conta antiga | 36 meses em bucket com Object Lock | retenção legal documentada; nenhum modelo nem stage o lê |
| Logs do Airflow | 90 dias | lifecycle |
| Saída para outros sistemas | 7 dias | lifecycle |

## Volume

- O `LAKE` tinha 251 tabelas em outubro de 2026.
- O incremental diário do lake é da ordem de três milhões de linhas, que um warehouse X-Small carrega em minutos.
- No corte para a arquitetura nova, o LAKE ficou igual à camada bruta anterior em 35 tabelas e cerca de 106 milhões
  de linhas.
- Na troca de conta, 882 tabelas de estado, com cerca de dois bilhões de linhas de cada lado, foram conferidas por
  contagem e `HASH_AGG` (ver [12 — Migração de conta](12-migracao-de-conta.md)).
