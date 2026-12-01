# 02 — Arquitetura

> Arquitetura aprovada em outubro de 2026 por José Gomes, gerente de dados que lidera e arquitetou o projeto, e em
> produção desde então. Retrato de novembro de 2026.

## Visão de contexto

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
  subgraph Origens["Origens   "]
    ZS["CRM próprio (Zé Spot, Aurora PostgreSQL)"]
    DF["Plataforma de atendimento (DescoFlow)"]
    SQ["Banco transacional central (SQL Server)"]
    PG["Réplicas Postgres de produtos"]
    API["APIs: mídia paga, social, busca, GA4, ERP, pagamentos, lojas de app"]
    GS["Google Sheets (metas, budget, de/para)"]
  end

  subgraph AWS["AWS: cluster EKS do time de dados   "]
    AF["Airflow 3 (namespace próprio)"]
    S3[("S3: pouso de 7 a 30 dias")]
    VA["Vault: conexões e segredos"]
    SNS["SNS: alertas"]
  end

  subgraph SF["Snowflake: conta dedicada, edição Standard   "]
    LAKE[("LAKE: Iceberg v3, um schema por sistema")]
    TR[("TRANSFORM: staging, intermediate, seeds")]
    AN[("ANALYTICS: produto por etapa do funil + PII")]
    PL[("PLATFORM: operação, Elementary, stages")]
  end

  subgraph Consumo["Consumo   "]
    BI["Power BI"]
    DB["Desco Business"]
    CL["Claude via MCP (só leitura)"]
    N8["n8n (LGPD)"]
  end

  ZS & DF & SQ & PG & API & GS --> AF
  AF --> S3
  S3 -->|COPY| LAKE
  AF -.->|"lê conexões"| VA
  LAKE -->|"dbt (Cosmos)"| TR --> AN
  AF -.->|"registra cargas e builds"| PL
  AN --> BI & DB & CL & N8
  AF -->|"reverse ETL"| ZSR["Zé Spot, Sheets, Slack, ERP"]
  AF --> SNS -->|"alerta"| SL["Slack do time e e-mail"]

    class ZS,DF,SQ,PG,API,GS,N8,ZSR ext
    class AF destaque
    class S3,LAKE,TR,AN,PL dados
    class VA seg
    class SNS,SL obs
    class BI,DB canal
    class CL ia
    style Origens fill:#FAFAF9,stroke:#78716C,stroke-width:1.5px,color:#1C1917
    style AWS fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style SF fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    style Consumo fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

## Os bancos e quem escreve em cada um

Todos pertencem ao papel `DATAVERSE_ADMIN`, e todo schema é `MANAGED ACCESS`. Cada banco tem um único escritor, e o
banco é escolhido pelo papel do dado, não pela unidade de negócio.

| Banco | Formato | O que guarda | Quem escreve |
|---|---|---|---|
| `LAKE` | Iceberg v3, catálogo e armazenamento do Snowflake | o espelho das origens, sem regra: um schema por sistema; o schema `LEGACY` guarda as fotos congeladas da conta antiga | só a carga (`SVC_LOAD`) |
| `TRANSFORM` | nativo | o encanamento do dbt: `STAGING`, `INTERMEDIATE` e `SEEDS`; ninguém de fora do time lê | só o dbt de produção (`SVC_TRANSFORM`) |
| `ANALYTICS` | nativo | o produto: um schema por etapa do funil (`CORE`, `REACH`, `TRAFFIC`, `CONTACTS`, `LEADS`, `SALES`, `STUDENTS`, `PRODUCT`, `MESSAGING`, `PERFORMANCE`) e o `PII` | só o dbt de produção (`SVC_TRANSFORM`) |
| `PLATFORM` | nativo | metadado separado de dado: `OPS` (cargas, builds, frescor, reconciliações, LGPD), `ELEMENTARY` e `STAGES` | a carga, o dbt e a manutenção, cada um na sua tabela |
| `ANALYTICS_DEV` | nativo | um schema por pessoa do time | o dbt de desenvolvimento |
| `ANALYTICS_CI` | nativo | um schema por pull request, apagado com ela | o CI |

## A arquitetura como código

O arquivo `architecture.yml`, na raiz do repositório, é a fonte única da arquitetura. Ele declara:

- os bancos, o formato (Iceberg ou nativo), o dono, os escritores e os leitores de cada um;
- cada schema, a unidade de negócio dele e quais papéis o leem, inclusive leitura **por objeto** (um papel que lê uma
  única view de um schema, sem herdar o resto);
- os schemas que saíram e os que mudaram de banco, com o número do DDL a partir do qual o caminho antigo deixa de valer;
- a cota de consumo de cada warehouse e o teto mensal da conta;
- as pastas do dbt, com o banco, o schema e os prefixos permitidos em cada camada;
- as DAGs, com o verbo permitido no nome e a unidade de negócio.

Três mecanismos garantem que a conta e o código não se afastem do arquivo:

| Mecanismo | Quando roda | O que faz |
|---|---|---|
| Gate `make arquitetura` | em toda PR, no CI | reprova banco, schema, DAG, pasta do dbt, source ou referência `<BANCO>.<SCHEMA>` fora do arquivo |
| Testes de DDL | em toda PR | conferem que o DDL versionado cria só o que o arquivo declara e dá grant só a quem ele lista |
| Deriva diária | `maintain_platform`, todo dia | compara a conta Snowflake viva com o arquivo e avisa o que divergiu |

Mudar a arquitetura é mudar o arquivo na mesma PR do código ou do DDL, à vista da revisão.

## Componentes

| Componente | Papel | Configuração relevante |
|---|---|---|
| Airflow 3.3.2 | orquestração | chart oficial 1.22.0 pelo ArgoCD; `LocalExecutor` e `KubernetesExecutor` juntos; paralelismo de 12 por scheduler |
| Pods de exportação | extração pesada | cada `exportar` roda num pod próprio (1 vCPU, 2 GiB), fora do scheduler |
| astronomer-cosmos 1.15 | executa o dbt dentro do Airflow | duas invocações: `build_lake` (o staging das réplicas, numa task) e `build_core` (um `dbt build` só, em pod próprio) |
| dbt Core 1.12.5 + dbt-snowflake | transformação | virtualenv próprio na imagem; manifest gerado no build da imagem |
| Elementary | resultado de cada modelo e teste, com histórico | grava no `PLATFORM.ELEMENTARY`, sem SaaS |
| dlt | ingestão por API | mídia paga, social, busca orgânica e GA4 |
| Playwright + Chromium | sondas do produto e renderização de cards | rodam em pod próprio, nunca no scheduler |
| HashiCorp Vault | conexões do Airflow e segredos do chart | `VaultBackend` para conexões; `ExternalSecret` para os segredos dos pods |
| S3 | pouso e artefatos | buckets por finalidade, com expiração (ver 05) |
| SNS + Slack | alerta de falha | fora do Snowflake |
| Servidor MCP gerenciado do Snowflake | consulta pelo Claude | uma ferramenta, SQL só leitura, warehouse próprio |

## Diagrama de componentes

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
  subgraph Orquestracao["Airflow 3 no EKS   "]
    SCH["scheduler (LocalExecutor + KubernetesExecutor)"]
    DP["dag-processor"]
    API["api-server (UI e API REST)"]
    TRG["triggerer"]
    subgraph Modulos["módulos compartilhados das DAGs   "]
      ING["ingestão em 4 passos"]
      WAI["esperas por carga e por dbt"]
      ALR["alerta (SNS + Slack)"]
      MON["memória dos monitores"]
      ERA["anonimização LGPD"]
      ACC["usuários de serviço da API"]
    end
    subgraph Pods["pods por tarefa   "]
      EXP["exportar (1 vCPU, 2 GiB)"]
      BC["build_core (dbt build)"]
      BR["Chromium: sondas e cards"]
    end
  end
  subgraph DBT["projeto dbt   "]
    STG["staging gerado e escrito à mão"]
    INT["intermediate"]
    MRT["marts por etapa + PII"]
    TST["testes, unit tests, Elementary"]
    ML["artefatos de ML versionados"]
  end
  subgraph SF["Snowflake   "]
    WH["6 warehouses X-Small com cota"]
    DBS[("LAKE, TRANSFORM, ANALYTICS, PLATFORM")]
    MCP["servidor MCP gerenciado"]
    PROC["procedures de expurgo e anonimização"]
  end
  SCH --> ING & WAI & ALR & MON & ERA
  API --> ACC
  ING --> EXP
  WAI --> BC
  BC --> STG --> INT --> MRT
  TST -.-> MRT
  ML -.-> MRT
  EXP --> DBS
  BC --> WH --> DBS
  ERA --> PROC --> DBS
  MCP --> DBS

    class SCH destaque
    class DP,API,TRG,ING,WAI,MON,ACC,EXP,BC,BR app
    class ALR,TST obs
    class ERA,PROC seg
    class STG,INT,MRT,DBS dados
    class ML,MCP ia
    class WH infra
    style Orquestracao fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style Modulos fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style Pods fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style DBT fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    style SF fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

## Diagrama de implantação

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
  subgraph GH["GitHub   "]
    MAIN["branch main"]
    DEP["branch deploy (chart + tag)"]
    GA["GitHub Actions"]
  end
  subgraph AWS["Conta AWS do time de dados   "]
    ECR[("ECR: imagem por SHA")]
    subgraph EKS["Cluster EKS   "]
      ARGO["ArgoCD (ApplicationSet)"]
      subgraph NS["namespace do Airflow   "]
        PODS["scheduler, dag-processor, api-server, triggerer"]
        TASK["pods de tarefa"]
      end
      NP["NodePool dedicado (Karpenter)"]
      ES["External Secrets"]
    end
    RDS[("RDS PostgreSQL: metadados")]
    S3[("S3: pouso, logs, saída, artefatos, arquivo")]
    SNS["SNS"]
    NLB["NLB interno (VPN)"]
  end
  VAULT["HashiCorp Vault"]
  SNOW[("Snowflake")]
  MAIN --> GA
  GA -->|"OIDC: push da imagem"| ECR
  GA -->|"commit da tag"| DEP
  ARGO -->|"lê"| DEP
  ARGO -->|"sync, migração, pools"| NS
  PODS & TASK -.-> NP
  PODS --> RDS
  TASK -->|"IRSA mínimo"| S3
  ES --> VAULT
  PODS -->|"VaultBackend"| VAULT
  TASK -->|"chave RSA, IP de saída fixo"| SNOW
  PODS --> SNS
  NLB --> PODS

    class MAIN,DEP,GA,ECR,ARGO,NP,NLB infra
    class PODS,TASK app
    class ES,VAULT seg
    class RDS,S3,SNOW dados
    class SNS obs
    style GH fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style AWS fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style EKS fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style NS fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
```

## Fluxos principais

### O caminho de um dado

```mermaid
sequenceDiagram
  autonumber
  box rgb(245,245,244) Origem
    participant O as Origem
  end
  box rgb(220,252,231) AWS
    participant A as Airflow
    participant S as S3 (pouso)
    participant D as dbt
  end
  box rgb(254,243,199) Snowflake
    participant L as LAKE
    participant P as PLATFORM.OPS
    participant N as ANALYTICS
  end
  A->>P: lê a marca d'água do objeto
  A->>O: SELECT incremental da janela
  O-->>A: linhas (em lotes)
  A->>S: grava partes gzip na pasta da tentativa
  A->>L: COPY da pasta da tentativa
  A->>L: conta as linhas da execução
  A->>P: registra a carga (ok, vazio ou divergente)
  Note over A,P: só "ok" e "vazio" avançam a marca d'água
  D->>L: staging incremental por chave
  D->>N: intermediate e marts, com testes na ordem do grafo
  D->>P: registra o build com o SHA do código
```

O detalhe da ingestão está em [04 — Dados e integrações](04-dados-e-integracoes.md); o das camadas, em
[11 — Modelagem e camadas](11-modelagem-e-camadas.md).

### A madrugada: o dbt espera as cargas, e as entregas esperam o dbt

```mermaid
sequenceDiagram
  autonumber
  box rgb(220,252,231) Airflow
    participant I as DAGs de ingestão
    participant T as transform_dbt
    participant E as DAGs de entrega
  end
  box rgb(254,243,199) Snowflake
    participant P as PLATFORM.OPS
  end
  box rgb(204,251,241) Alertas
    participant S as SNS e Slack
  end
  Note over I,T: começam juntas, às 00:30
  T->>I: uma espera por carga do dia (até 05:00)
  I-->>T: cada carga termina (ou falha e já avisou)
  alt carga passou do limite
    T->>S: avisa e segue sem ela
  end
  T->>T: build_lake e depois build_core (pod próprio)
  T->>P: registra o build e a falha de teste crítico
  alt build_core caiu
    T->>T: rerun_core, uma única vez
  end
  E->>P: wait_for_dbt: o build de hoje terminou?
  alt build de hoje ausente no prazo
    E->>S: falha e avisa (a entrega não sai com dado velho)
  else build ok
    E->>E: Zé Spot, Sheets, Slack, ERP
  end
```

### Alerta de falha

```mermaid
sequenceDiagram
  autonumber
  box rgb(220,252,231) Airflow
    participant D as DAG
    participant SH as módulo de alerta
  end
  box rgb(204,251,241) Alertas
    participant SNS as SNS do Airflow
    participant SL as Slack do time
    participant M as e-mail
  end
  D->>SH: callback de falha (toda DAG tem)
  SH->>SNS: publica o assunto e o link do log
  SNS->>M: e-mail
  SH->>SL: mensagem no canal do time
  Note over D,SL: às segundas, um alerta de teste prova que o caminho funciona
```

O fluxo da anonimização LGPD sob demanda está em [06 — Segurança e privacidade](06-seguranca-e-privacidade.md), e o
do deploy automático, em [05 — Infraestrutura e deploy](05-infraestrutura-e-deploy.md).

## Decisões estruturais

| Decisão | Por quê |
|---|---|
| **A unidade de negócio é coluna da linha e tag da peça**, nunca banco, schema ou pasta | evita a mesma regra implementada duas vezes; desacoplar uma unidade vira uma seleção (`tag:bu_<sigla>`), não uma garimpagem |
| **Uma DAG por sistema**, nome `<verbo>_<sistema>`, com sete verbos permitidos | horário ou destino diferente vira task dentro da DAG; menos DAGs, mais tarefas |
| **O dbt espera as cargas, não o relógio** | o build começa junto com a primeira carga e constrói quando a última termina; carga que passa do limite avisa e fica de fora, e a espera que quebra segura o build |
| **A plataforma nunca escreve em banco de produção** | a marca d'água mora no `PLATFORM.OPS`; um teste reprova qualquer escrita na origem a partir das DAGs de ingestão |
| **O LAKE é pouso; o histórico vive no staging incremental** | o LAKE de carga completa expurga com 30 dias; o de carga por chave nunca expurga, porque é o único histórico de versões consultável |
| **O LAKE em Iceberg v3** com catálogo do Snowflake | formato aberto: outro motor lê sem cópia, sem um catálogo externo para manter |
| **Nomes de objeto e de coluna em inglês**, padrão dbt | taxonomia única entre projetos; gate de nomes e vocabulário controlado |
| **Alerta fora do warehouse** | um monitor dentro do warehouse consome crédito e depende dele; aqui o alerta é SNS e há um teste semanal que prova que ele dispara |

## Ligações com outros sistemas

| Sistema | Direção | Como |
|---|---|---|
| Zé Spot (CRM próprio) | origem e destino | views de contrato no Aurora exportadas para o S3; de volta, gasto de mídia de hora em hora (envelopes assinados com HMAC), base de alunos e metas |
| DescoFlow (atendimento) | origem | export horário de 15 tabelas em NDJSON com manifesto por tabela e rodada |
| Desco Business (portal de KPIs) | consumidor | papel de leitura próprio, só o produto |
| n8n | consumidor e gatilho | lê a retenção por hash e dispara a anonimização sob demanda pela API do Airflow |
| Power BI | consumidor | papel `BI_READER`, warehouse próprio; no `PII`, só duas views liberadas por objeto |

Os projetos citados têm documentação própria neste portfólio: `zespot-crm-e-analytics`,
`descoflow-atendimento-omnichannel-ia`, `desco-business-plataforma-kpis`, `n8n-lgpd-anonimizacao` e
`power-bi-cli-e-migracao`.
