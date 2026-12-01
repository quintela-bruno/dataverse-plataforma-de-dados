<!-- portfolio:topo:inicio -->
<div align="center">

<a href="https://github.com/quintela-bruno"><img src="https://img.shields.io/badge/Portfolio-Bruno%20Quintela-4F46E5?style=flat-square&logo=github&logoColor=white" alt="Portfolio of Bruno Quintela"></a>
<img src="https://img.shields.io/badge/Track%202-Data%2C%20BI%20and%20governance-D97706?style=flat-square" alt="Track 2: Data, BI and governance">
<img src="https://img.shields.io/badge/project-6%20of%2018-64748B?style=flat-square" alt="Project 6 of 18">
<a href="https://www.linkedin.com/in/bruno-quintela-ai-automation/"><img src="https://img.shields.io/badge/LinkedIn-Bruno%20Quintela-0A66C2?style=flat-square" alt="LinkedIn of Bruno Quintela"></a>

# 🗄️ Dataverse

### The company's data platform: ELT with Airflow, dbt and Snowflake

🇧🇷 A plataforma que organiza os dados de uma edtech

<p>
  <img src="https://cdn.simpleicons.org/snowflake" height="40" alt="Snowflake" title="Snowflake">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/apacheairflow/apacheairflow-original.svg" height="40" alt="Apache Airflow" title="Apache Airflow">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/dbt-labs/dbt-core@v1.8.0/etc/dbt-core.svg" height="30" alt="dbt" title="dbt">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/python/python-original.svg" height="40" alt="Python" title="Python">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/awslabs/aws-icons-for-plantuml@v18.0/dist/Containers/ElasticKubernetesService.png" height="40" alt="Amazon EKS" title="Amazon EKS">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/awslabs/aws-icons-for-plantuml@v18.0/dist/Storage/SimpleStorageService.png" height="40" alt="Amazon S3" title="Amazon S3">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/awslabs/aws-icons-for-plantuml@v18.0/dist/Database/RDS.png" height="40" alt="Amazon RDS" title="Amazon RDS">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/argocd/argocd-original.svg" height="40" alt="Argo CD" title="Argo CD">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/githubactions/githubactions-original.svg" height="40" alt="GitHub Actions" title="GitHub Actions">&nbsp;&nbsp;
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/vault/white"><img src="https://cdn.simpleicons.org/vault" height="40" alt="HashiCorp Vault" title="HashiCorp Vault"></picture>
</p>

<img src="https://img.shields.io/badge/status-in%20production-16A34A?style=for-the-badge" alt="status: in production">
<img src="https://img.shields.io/badge/my%20role-contributor-4F46E5?style=for-the-badge" alt="my role: contributor">
<img src="https://img.shields.io/badge/snapshot-Nov%202026-475569?style=for-the-badge" alt="snapshot: Nov 2026">

**[👀 Quick view](#quick-view--visão-rápida)** &nbsp;·&nbsp; **[🛠️ Technical view](#technical-view--visão-técnica)** &nbsp;·&nbsp; **[📚 Docs](#full-documentation--documentação-completa)** &nbsp;·&nbsp; **[🧭 Other projects](#keep-exploring--continue-navegando)**

</div>

> [!NOTE]
> This repository documents the project: what it does, how it was built and what my role was. The source code is
> proprietary and not published; identifiers, secrets and personal data were removed.
>
> 🇧🇷 Este repositório documenta o projeto: o que ele faz, como foi construído e qual foi o meu papel. O código-fonte
> é proprietário e não é publicado; identificadores, segredos e dados pessoais foram removidos.

<!-- portfolio:topo:fim -->
## Quick view · Visão rápida

### What it is · O que é

Dataverse is the data platform of Descomplica, the Brazilian edtech where I work as Lead AI Engineer. It is an ELT platform: Apache Airflow 3 DAGs on Amazon EKS ingest data from about twenty source systems,
dbt models transform it in tested layers on a Snowflake data warehouse, and governed marts feed Power BI, internal
products, reverse ETL and AI agents.

🇧🇷 O Dataverse é a plataforma de dados da Descomplica, edtech onde atuo como Lead AI Engineer. É uma
plataforma de ELT: DAGs do Apache Airflow 3 no Amazon EKS fazem a ingestão de cerca de vinte sistemas de origem,
modelos dbt transformam os dados em camadas testadas no data warehouse Snowflake, e marts governados alimentam o Power
BI, produtos internos, reverse ETL e agentes de IA.

### The problem · Que problema resolve

The legacy stack had grown across three orchestrators, about 900 in-database routines and hundreds of ad hoc
queries. At that scale, tracing where a number came from, what it cost to produce and where personal data lived took
manual investigation. Dataverse replaces that with a single governed path: lineage, tests, documentation, compute
under a monthly cap and privacy by design.

🇧🇷 O legado tinha crescido por três orquestradores, cerca de 900 rotinas dentro do banco e centenas de consultas
avulsas. Nessa escala, rastrear de onde vinha um número, quanto custava produzi-lo e onde estava o dado pessoal exigia
investigação manual. O Dataverse troca isso por um caminho único e governado: linhagem, testes, documentação,
computação com teto mensal e privacidade desde o desenho.

### How it works · Como funciona

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
  src["🏢 ~20 source systems: sales, CRM, support, marketing"] --> ing["⏰ Airflow DAGs: incremental ELT"]
  ing --> dbt["🧮 dbt models with tests on Snowflake"]
  dbt --> bi["📊 Power BI and internal products"]
  dbt --> rev["🔁 Reverse ETL to operational tools"]
  dbt --> alr["🚨 Severity-based alerts"]

  class src ext
  class ing,rev app
  class dbt destaque
  class bi canal
  class alr obs
  classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
  classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
  classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
  classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
  classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

Airflow DAGs extract each source incrementally and only advance the watermark when the loaded row count matches the
exported one. dbt then builds staging, intermediate and mart layers with automated tests. The marts feed management
dashboards, the business units' spreadsheets, the CRM (via reverse ETL) and the daily summaries sent to the team; any
failure raises a severity-tagged alert immediately.

🇧🇷 As DAGs do Airflow extraem cada origem de forma incremental e só avançam a marca d'água quando a contagem
carregada bate com a exportada. Em seguida, o dbt constrói as camadas staging, intermediate e marts com testes
automatizados. Os marts alimentam os painéis de gestão, as planilhas das áreas, o CRM (por reverse ETL) e os resumos
diários enviados ao time; qualquer falha dispara na hora um alerta com gravidade.

### Results · Resultados

- Replaced three orchestrators, about 900 in-database routines and hundreds of ad hoc queries with a single monorepo of about 30 scheduled DAGs and tested business rules.<br>🇧🇷 Substituiu três orquestradores, cerca de 900 rotinas dentro do banco e centenas de consultas avulsas por um único monorepo com cerca de 30 DAGs agendadas e regras de negócio testadas.
- Snowflake consumption under a monthly cap, tracked per business unit; infrastructure cost well below the market average for a platform of this kind.<br>🇧🇷 Consumo do Snowflake com teto mensal, acompanhado por unidade de negócio; custo de infraestrutura bem abaixo da média de mercado para uma plataforma desse tipo.
- Migration to a new account and shutdown of the legacy stack for every business unit but one in about two months, with every number reconciled against the old system.<br>🇧🇷 Migração para uma conta nova e desligamento do legado para todas as unidades de negócio menos uma em cerca de dois meses, com cada número conferido contra o sistema antigo.
- Personal-data deletion requests (LGPD) served on demand instead of within a week.<br>🇧🇷 Pedidos de exclusão de dados pessoais (LGPD) atendidos sob demanda, e não mais em até uma semana.
- A single alerting and cost standard for the five systems that share the same AWS account and for the common infrastructure.<br>🇧🇷 Um padrão único de alertas e de custo para os cinco sistemas que dividem a mesma conta AWS e para a infraestrutura comum.

### My role · Meu papel

Dataverse is led by manager **José Gomes**, who conceived and architected the platform. I worked alongside him
building and configuring parts of it: I designed and rolled out the alerting, audit and cost standard for the AWS
account where the platform runs; I built the on-demand personal-data deletion, connecting the platform to the LGPD
automation I created; I delivered the data and tables the corporate-solutions (B2B) Power BI dashboards needed for
their migration; I produced a cost and capacity analysis of the infrastructure; and I took part in migrating the
legacy pipeline to the new one. I am one of the six data team members who make the decisions about the platform.

🇧🇷 O Dataverse é liderado pelo gerente **José Gomes**, que idealizou e arquitetou a plataforma. Atuei ao lado dele
construindo e configurando partes dela: desenhei e implantei o padrão de alertas, auditoria e custo da conta AWS onde
a plataforma roda; construí a exclusão de dados pessoais sob demanda, ligando a plataforma à automação LGPD que criei;
entreguei os dados e tabelas de que os painéis de Power BI de soluções corporativas (B2B) precisavam para a migração;
fiz uma análise de custo e capacidade da infraestrutura; e participei da migração do pipeline antigo para o novo. Sou
um dos seis do time de dados que decidem sobre a plataforma.

### Skills · Habilidades demonstradas

- Data engineering (ELT, Airflow, dbt, Snowflake)<br>🇧🇷 Engenharia de dados (ELT, Airflow, dbt, Snowflake)
- Cloud data architecture<br>🇧🇷 Arquitetura de dados em nuvem
- AWS and Kubernetes (EKS)<br>🇧🇷 AWS e Kubernetes (EKS)
- Observability and incident response<br>🇧🇷 Observabilidade e resposta a incidentes
- Data privacy (LGPD)<br>🇧🇷 Proteção de dados pessoais (LGPD)
- Cloud cost management (FinOps)<br>🇧🇷 Gestão de custos de nuvem (FinOps)
- Legacy system migration<br>🇧🇷 Migração de sistemas legados
- Data governance<br>🇧🇷 Governança de dados
- AI-assisted development (Claude Code)<br>🇧🇷 Desenvolvimento assistido por IA (Claude Code)

### Status · Status

**In production** since October 2026. Snapshot: November 2026.

🇧🇷 **Em produção** desde outubro de 2026. Retrato de novembro de 2026.

---

## Technical view · Visão técnica

### Technical summary · Resumo técnico

ELT platform in a monorepo: Airflow 3.3 on EKS (official chart via ArgoCD, `LocalExecutor` + `KubernetesExecutor`),
dbt Core 1.12 orchestrated by Cosmos, Snowflake Standard in a dedicated account with six databases, each with an
exclusive role (`LAKE` on Iceberg v3, `TRANSFORM`, `ANALYTICS` by funnel stage, `PLATFORM` for operations, plus
ephemeral dev and CI schemas). The whole architecture is declared in an `architecture.yml` that CI enforces as a gate,
DDL tests read, and a DAG compares daily against the live account. Ingestion follows a single four-step pattern with
a Snowflake-stored watermark, a per-attempt S3 folder and zero-tolerance count reconciliation. RBAC with one writer per
database, `MANAGED ACCESS` schemas, per-object reads on `PII`, RSA keys, and LGPD handled by a weekly sweep plus
on-demand anonymization. Development is SDD + TDD with mutation testing, about 870 specs, about 470 test files and
automatic branch-based deploys picked up by ArgoCD.

🇧🇷 Plataforma ELT num monorepo: Airflow 3.3 no EKS (chart oficial via ArgoCD, `LocalExecutor` + `KubernetesExecutor`),
dbt Core 1.12 orquestrado pelo Cosmos, Snowflake Standard em conta dedicada com seis bancos de papel exclusivo (`LAKE`
em Iceberg v3, `TRANSFORM`, `ANALYTICS` por etapa do funil, `PLATFORM` de operação, e schemas efêmeros de dev e CI).
A arquitetura inteira é declarada num `architecture.yml` que o CI aplica como gate, os testes de DDL leem e uma DAG
compara diariamente com a conta viva. A ingestão segue um padrão único de quatro passos com marca d'água no Snowflake,
pasta por tentativa no S3 e confirmação por contagem com tolerância zero. RBAC com um escritor por banco, schemas
`MANAGED ACCESS`, leitura por objeto no `PII`, chaves RSA e LGPD com varredura semanal e anonimização sob demanda. O
desenvolvimento é SDD + TDD com mutantes, cerca de 870 specs, cerca de 470 arquivos de teste e deploy automático por
branch lido pelo ArgoCD.

### Architecture · Arquitetura completa

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
  subgraph SRC["📥 Sources   "]
    DBS["Databases: own CRM on Aurora, SQL Server, Postgres replicas"]
    DF["Support hub (DescoFlow)"]
    AP["APIs: media, social, search, GA4, ERP, payments, app stores"]
    GS["Google Sheets"]
  end
  subgraph ORQ["⏰ Airflow 3 on EKS   "]
    SC["scheduler, dag-processor, api-server"]
    KP["Pods: export, build_core, Chromium"]
    CO["Cosmos + dbt Core"]
  end
  subgraph DAT["❄️ S3 landing and Snowflake   "]
    S3[("S3 landing, 7–30 days")]
    LK[("LAKE: Iceberg v3")]
    TF[("TRANSFORM: staging, intermediate")]
    AN[("ANALYTICS: 10 stages + PII")]
    PL[("PLATFORM: OPS, Elementary")]
  end
  subgraph CON["📊 Consumption   "]
    BI["Power BI and Desco Business"]
    MCP["Claude via read-only MCP"]
    RE["Reverse ETL: CRM, Sheets, Slack, ERP"]
    N8["n8n LGPD automation"]
  end
  subgraph DEL["🚀 Delivery   "]
    GA["GitHub Actions: gates, pytest, mutants, dbt in merge queue"]
    ARGO["ECR + ArgoCD, branch deploy"]
  end
  subgraph SEG["🛡️ Security   "]
    VA["Vault + External Secrets"]
    RB["IRSA, RBAC: one writer per database"]
  end
  subgraph OBS["🔔 Observability   "]
    CW["CloudWatch, CloudTrail, Config, Inspector, Backup"]
    SNS["SNS + formatter Lambda to Slack"]
  end

  SRC ==>|"incremental extract"| ORQ
  ORQ ==>|"gzip parts, COPY, dbt build"| DAT
  DAT ==>|"governed marts"| CON
  DEL -.->|"GitOps"| ORQ
  SEG -.->|"secrets, least privilege"| ORQ
  ORQ -.->|"failures, metrics"| OBS

  class DBS,DF,AP,GS,N8 ext
  class SC,AN destaque
  class KP,CO,RE app
  class S3,LK,TF,PL dados
  class MCP ia
  class GA,ARGO infra
  class VA,RB seg
  class CW,SNS obs
  class BI canal
  style SRC fill:#FAFAF9,stroke:#78716C,stroke-width:1.5px,color:#1C1917
  style ORQ fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
  style DAT fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
  style CON fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
  style DEL fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
  style SEG fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
  style OBS fill:#F0FDFA,stroke:#0D9488,stroke-width:1.5px,color:#134E4A
  classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
  classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
  classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
  classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
  classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
  classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
  classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
  classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
  classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

> [!TIP]
> Detailed diagram: on GitHub, hover over it to use the zoom and pan controls.
> 🇧🇷 Diagrama detalhado: no GitHub, passe o mouse sobre ele para usar os controles de zoom e de movimento.

### Main pipeline · Pipeline principal

The path from a source object to consumption: ingestion always follows the same four steps and only advances the
watermark when the loaded count matches the exported one; dbt waits for the day's loads, transforms in tested layers,
and deliveries wait for the build to finish.

🇧🇷 O caminho de um objeto de origem até o consumo: a ingestão segue sempre os mesmos quatro passos e só avança a marca
d'água quando a contagem carregada bate com a exportada; o dbt espera as cargas do dia, transforma em camadas com
testes, e as entregas esperam o build terminar.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
  src(["Source: database, API or spreadsheet"])
  subgraph p_ing["⏰ 4-step ingestion in Airflow   "]
    jan["① window: read the watermark"]
    exp["② export: incremental SELECT, gzip parts"]
    pouso[("S3: per-attempt folder")]
    cop["③ copy: COPY from the folder"]
    conf{"④ loaded = exported?"}
  end
  subgraph p_sf["❄️ Snowflake   "]
    lake[("LAKE: PAYLOAD + provenance")]
    ops[("PLATFORM.OPS: loads and builds")]
    stg["STAGING: typing and dedup by key"]
    itm["INTERMEDIATE: rules and declared grain"]
    mrt[("ANALYTICS: marts by stage + PII")]
  end
  tst["dbt tests and Elementary"]
  dvg["Mismatch: task fails and alerts"]
  subgraph p_cons["📊 Consumption   "]
    bi["Power BI and Desco Business"]
    mcp["Claude via MCP"]
    rev["Reverse ETL: CRM, Sheets, Slack, ERP"]
  end

  src --> jan --> exp --> pouso --> cop --> lake
  cop --> conf
  conf -->|"yes: advance watermark"| ops
  conf -->|"no"| dvg
  ops -.->|"dbt waits for the day's loads"| stg
  lake --> stg --> itm --> mrt
  tst -.-> mrt
  mrt --> bi
  mrt --> mcp
  mrt -->|"after the daily build"| rev

  class src ext
  class jan,exp,cop,stg,itm,rev app
  class conf seg
  class pouso,lake,ops dados
  class mrt destaque
  class tst,dvg obs
  class bi canal
  class mcp ia
  style p_ing fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
  style p_sf fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
  style p_cons fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
  classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
  classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
  classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
  classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
  classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
  classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
  classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
  classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

### Stack · Stack

| Layer · Camada | Technologies · Tecnologias | Purpose · Para quê |
|---|---|---|
| Storage and compute<br>🇧🇷 Armazenamento e computação | Snowflake Standard, Iceberg v3, six Gen1 X-Small warehouses | Warehouse with a monthly consumption cap and cost split by purpose<br>🇧🇷 Warehouse com teto de consumo mensal e custo separado por finalidade |
| Transformation<br>🇧🇷 Transformação | dbt Core 1.12.5, dbt-snowflake, dbt_utils, Elementary, dbt Python models | Staging → intermediate → marts layers, tests and results inside the warehouse, ML scores<br>🇧🇷 Camadas staging → intermediate → marts, testes e resultados no próprio warehouse, scores de ML |
| Orchestration<br>🇧🇷 Orquestração | Apache Airflow 3.3.2, astronomer-cosmos 1.15 | DAGs per system, load sensors, dbt inside Airflow<br>🇧🇷 DAGs por sistema, esperas por carga, dbt dentro do Airflow |
| Ingestion<br>🇧🇷 Ingestão | dlt, in-house batch extractor, Aurora `aws_s3`, Snowflake COPY | APIs, databases and files in one four-step pattern<br>🇧🇷 APIs, bancos e arquivos num padrão de quatro passos |
| Infrastructure<br>🇧🇷 Infraestrutura | AWS EKS, Karpenter, RDS PostgreSQL, S3, ECR, SNS, Lambda, DynamoDB | Execution, landing, metadata and alerts<br>🇧🇷 Execução, pouso, metadados e alertas |
| Continuous delivery<br>🇧🇷 Entrega contínua | GitHub Actions, ArgoCD, Helm (official Airflow chart) | Gates, image per SHA, branch-based deploy<br>🇧🇷 Gates, imagem por SHA, deploy por branch |
| Security<br>🇧🇷 Segurança | HashiCorp Vault, External Secrets, IRSA, RSA keys, SAML SSO, OAuth with PKCE | Secrets out of the code and least privilege<br>🇧🇷 Segredos fora do código e menor privilégio |
| Observability<br>🇧🇷 Observabilidade | CloudWatch, CloudTrail, AWS Config, AWS Backup, Amazon Inspector, Dependabot, Slack | Severity-based alerts, audit and vulnerabilities<br>🇧🇷 Alertas com gravidade, auditoria e vulnerabilidades |
| Quality<br>🇧🇷 Qualidade | pytest, ruff, sqlglot, sqlfluff, actionlint, shellcheck, in-house mutation testing | Static gates and proof that tests catch defects<br>🇧🇷 Gates estáticos e prova de que os testes pegam defeito |
| Lineage and docs<br>🇧🇷 Linhagem e docs | sqlglot, dbt-colibri, dbt docs, generated site | Column-level lineage and documentation generated from code<br>🇧🇷 Linhagem coluna a coluna e documentação a partir do código |
| ML | LightGBM (benchmarked against XGBoost, CatBoost and EBM) | Lead score and renewal score served as tables<br>🇧🇷 Score de lead e nota de renovação servidos como tabelas |
| Synthetic probes<br>🇧🇷 Sondas | Playwright + Chromium | Synthetic monitoring of checkout, accounts, landing pages and blog<br>🇧🇷 Monitoramento sintético de checkout, contas, landing pages e blog |

### Engineering highlights · Destaques de engenharia

- **Architecture as code** → anything not in `architecture.yml` does not exist → a CI gate, DDL tests and daily drift detection keep account, code and design identical.<br>🇧🇷 **Arquitetura como código** → o que não está no `architecture.yml` não existe → gate no CI, testes de DDL e deriva diária mantêm conta, código e desenho iguais.
- **Watermark advances only when the count matches the source, zero tolerance** → a task that "succeeds" is not proof that data arrived → any incomplete load or stalled source becomes an alert on the same day.<br>🇧🇷 **Marca d'água só avança com contagem igual à da origem, tolerância zero** → task com sucesso não prova que o dado chegou → carga incompleta ou fonte parada vira alerta no mesmo dia.
- **JSON inside CSV in a `PAYLOAD VARIANT`** → the Aurora export extension cannot write Parquet, and positional column lists across two repositories are brittle → a new column at the source breaks nothing.<br>🇧🇷 **JSON dentro de CSV no `PAYLOAD VARIANT`** → a extensão de export do Aurora não faz Parquet, e lista posicional de colunas entre dois repositórios é frágil → coluna nova na origem não quebra nada.
- **Per-attempt landing folder and a gate that finds every S3 write** → each attempt is isolated, so a retry never reads parts from a previous one → reprocessing is a COPY of one registered folder.<br>🇧🇷 **Pasta por tentativa no pouso e um gate que acha toda escrita no S3** → cada tentativa fica isolada, e uma nova tentativa nunca lê partes da anterior → reprocessar é um COPY de uma pasta registrada.
- **dbt waits for loads, not the clock, and deliveries wait for dbt** → a fixed schedule would leave late loads out of the day → the build starts with the first load and nothing ships stale data.<br>🇧🇷 **O dbt espera as cargas, não o relógio, e as entregas esperam o dbt** → um horário fixo deixaria carga atrasada fora do dia → o build começa com a primeira carga e nada sai com dado velho.
- **One writer per database, `MANAGED ACCESS` and per-object reads** → Power BI and n8n each read exactly two `PII` views, without inheriting the schema → minimal personal-data surface.<br>🇧🇷 **Um escritor por banco, `MANAGED ACCESS` e leitura por objeto** → o Power BI e o n8n leem exatamente duas views do `PII` cada, sem herdar o schema → dado pessoal com superfície mínima.
- **dbt CI against the last green production build, with `--defer`** → as the project grew, CI became 44% of the account's compute → builds of 2 to 4.7 minutes on an X-Small warehouse.<br>🇧🇷 **CI do dbt contra o último build verde de produção, com `--defer`** → com o crescimento do projeto, o CI chegou a 44% do compute da conta → builds de 2 a 4,7 minutos num warehouse X-Small.
- **SDD + TDD with mutation testing** → a passing gate proves nothing until someone tries to fool it → every production change ships a spec, red before green and 8 to 12 killed mutants.<br>🇧🇷 **SDD + TDD com mutantes** → gate que passa não prova nada até alguém tentar enganá-lo → cada mudança de produção traz spec, vermelho antes do verde e 8 a 12 mutantes mortos.
- **Deploy through a `deploy` branch with a load window** → ArgoCD only acts when the manifest changes, so an immutable image tag committed to the branch is what triggers it → about 15 minutes from merge to pods, fully automatic, without restarting the scheduler overnight.<br>🇧🇷 **Deploy por branch `deploy` com janela de carga** → o ArgoCD só age quando o manifesto muda, e a tag imutável gravada no branch é o que o dispara → do merge aos pods em cerca de 15 minutos, de forma automática, sem reiniciar o scheduler de madrugada.
- **Severity-based alerts, one thread per problem and root-cause suppression** → five systems and a shared infrastructure in one AWS account call for a single alerting language → one standard covering every project, the Airflow metadata database and the shared infrastructure, with hand-picked metrics and tight scope to keep it cheap.<br>🇧🇷 **Alertas com gravidade, thread por problema e supressão por causa** → cinco sistemas e uma infraestrutura comum numa conta AWS pedem uma linguagem única de alerta → um padrão para todos os projetos, o banco de metadados do Airflow e a infraestrutura comum, com métricas escolhidas a dedo e escopo fechado para custar pouco.

### Technical figures · Números técnicos

| Metric · Métrica | Value · Valor (Nov 2026) |
|---|---|
| DAGs | 29 |
| dbt models<br>🇧🇷 Modelos dbt | 368 SQL + 2 Python (186 staging, 53 intermediate, 129 marts) |
| Tests<br>🇧🇷 Testes | 47 singular data tests, grain tests on every fact, dbt unit tests, about 470 pytest files<br>🇧🇷 47 testes singulares de dados, testes de grão em todo fato, unit tests do dbt, cerca de 470 arquivos de pytest |
| Specs | ~870 |
| Versioned, immutable DDL<br>🇧🇷 DDL versionado e imutável | 200+ files<br>🇧🇷 mais de 200 arquivos |
| Tables in LAKE<br>🇧🇷 Tabelas no LAKE | 251 (Oct 2026 · out/2026) |
| Daily incremental<br>🇧🇷 Incremental diário | ~3 million rows<br>🇧🇷 ordem de 3 milhões de linhas |
| Account migration<br>🇧🇷 Migração de conta | 882 tables and ~2 billion rows reconciled with `HASH_AGG`<br>🇧🇷 882 tabelas e cerca de 2 bilhões de linhas conferidas por `HASH_AGG` |
| Snowflake consumption control<br>🇧🇷 Controle de consumo do Snowflake | Monthly account cap across six X-Small warehouses, each with its own quota<br>🇧🇷 Teto mensal da conta, em seis warehouses X-Small com cota própria |
| Freshness<br>🇧🇷 Frescor | dbt done before 04:05 on a normal day<br>🇧🇷 dbt pronto antes das 04:05 em dia normal |
| Deploy | ~15 min from merge to pods<br>🇧🇷 cerca de 15 min do merge aos pods |

### Challenges solved · Desafios resolvidos

- **Business rules spread across dashboard views.** The legacy survey found embedded logic in 114 of 150 views, filters applied inside 85% of them and an implicit grain in 42. → Three layers with exclusive roles and gates (no rules in staging, marts only project, grain declared and tested). → Every metric lives in exactly one tested place.<br>🇧🇷 **Regras de negócio espalhadas pelas views dos painéis.** O levantamento do legado achou regra embutida em 114 de 150 views, filtro aplicado dentro de 85% delas e grão implícito em 42. → Três camadas com papéis exclusivos e gates (sem regra no staging, mart só projeta, grão declarado e testado). → Cada métrica tem um lugar só, testado.
- **Switching accounts without stopping operations.** → A 90-minute cutover copying 882 tables, reconciling by count and `HASH_AGG`, warming the COPY history and switching Airflow by merge. → Daily comparison green and no duplicated load.<br>🇧🇷 **Trocar de conta sem parar a operação.** → Virada de 90 minutos com cópia de 882 tabelas, conferência por contagem e `HASH_AGG`, aquecimento do histórico de COPY e troca do Airflow por merge. → Comparação diária verde e nenhuma carga duplicada.
- **On-demand personal-data deletion.** The weekly sweep covered every request, and the LGPD automation needed an answer per ticket. → An on-demand DAG triggered by n8n through the Airflow API, with the retention rule in a single place, a read role over three objects and a result free of personal data. → Tickets answered on the spot; the weekly sweep remains as a second check.<br>🇧🇷 **Exclusão de dados pessoais sob demanda.** A varredura semanal cobria todos os pedidos, e a automação LGPD precisava de resposta por ticket. → DAG sob demanda acionada pelo n8n pela API do Airflow, com a regra de retenção num lugar só, papel de leitura de três objetos e resultado sem dado pessoal. → Ticket respondido na hora; a varredura semanal segue como segunda checagem.
- **Multi-replica ingress on the shared cluster.** Running the ingress controller with more than one replica depends on node-to-node network rules and cross-zone load balancing. → Network rule aligned, cross-zone balancing enabled and eight per-zone "no healthy target" alarms. → Ingress changes follow a written validation rule, monitored by alarms.<br>🇧🇷 **Ingress com várias réplicas no cluster compartilhado.** Rodar o controlador de ingress com mais de uma réplica depende de regra de rede entre nós e de balanceamento entre zonas. → Regra de rede alinhada, balanceamento entre zonas ligado e oito alarmes de zona sem alvo saudável. → Mudança no ingress segue uma regra de validação escrita, monitorada por alarmes.

## Full documentation · Documentação completa

| Document · Documento | What you will find · O que o especialista encontra |
|---|---|
| [01 — Overview and scope · Visão geral e escopo](docs/01-visao-geral-e-escopo.md) | The measured legacy, goals, audience, scope and non-functional requirements<br>🇧🇷 O legado medido, objetivos, público, escopo e requisitos não funcionais |
| [02 — Architecture · Arquitetura](docs/02-arquitetura.md) | Context, databases and writers, `architecture.yml`, components, deployment and sequences<br>🇧🇷 Contexto, bancos e escritores, `architecture.yml`, componentes, implantação e sequências |
| [03 — Features · Funcionalidades](docs/03-funcionalidades.md) | Ingestion, transformation, reverse ETL, maintenance, LGPD, probes, ML, MCP, lineage and `Makefile`<br>🇧🇷 Ingestão, transformação, reverse ETL, manutenção, LGPD, sondas, ML, MCP, linhagem e `Makefile` |
| [04 — Data and integrations · Dados e integrações](docs/04-dados-e-integracoes.md) | Sources, source contracts, landing, LAKE shape, incremental loads, consumers and retention<br>🇧🇷 Fontes, contratos de origem, pouso, forma do LAKE, incremental, consumidores e retenção |
| [05 — Infrastructure and deploy · Infraestrutura e deploy](docs/05-infraestrutura-e-deploy.md) | Snowflake and warehouses, EKS, buckets, image, workflows, automatic deploy, governed DDL and cost optimization techniques<br>🇧🇷 Snowflake e warehouses, EKS, buckets, imagem, workflows, deploy automático, DDL governado e técnicas de otimização de custo |
| [06 — Security and privacy · Segurança e privacidade](docs/06-seguranca-e-privacidade.md) | Authentication, RBAC, secrets, weekly and on-demand LGPD, audit and threats addressed<br>🇧🇷 Autenticação, RBAC, segredos, LGPD semanal e sob demanda, auditoria e ameaças tratadas |
| [07 — Observability and operations · Observabilidade e operação](docs/07-observabilidade-e-operacao.md) | Operations tables, freshness, cost, the AWS account alerting standard, routine and operating rules<br>🇧🇷 Tabelas de operação, frescor, custo, padrão de alertas da conta AWS, rotina e regras de operação |
| [08 — Quality and engineering · Qualidade e engenharia](docs/08-qualidade-e-engenharia.md) | SDD + TDD with mutants, gates, dbt CI, data tests, skeptical reviews and AI<br>🇧🇷 SDD + TDD com mutantes, gates, CI do dbt, testes de dados, revisões céticas e IA |
| [09 — Decisions and lessons · Decisões e aprendizados](docs/09-decisoes-e-aprendizados.md) | 20 summarized ADRs, trade-offs, problems solved and lessons<br>🇧🇷 20 ADRs resumidos, trade-offs, problemas resolvidos e lições |
| [10 — DAG catalog · Catálogo de DAGs](docs/10-catalogo-de-dags.md) | The 29 DAGs, the overnight schedule and shared modules<br>🇧🇷 As 29 DAGs, a agenda da madrugada e os módulos compartilhados |
| [11 — Modeling and layers · Modelagem e camadas](docs/11-modelagem-e-camadas.md) | Staging, intermediate, marts by funnel stage, incrementals, tests and ML in dbt<br>🇧🇷 Staging, intermediate, marts por etapa do funil, incrementais, testes e ML no dbt |
| [12 — Account migration · Migração de conta](docs/12-migracao-de-conta.md) | Account switch, architecture cut, dual-run, validation rules and phased shutdown<br>🇧🇷 Troca de conta, corte de arquitetura, dual-run, régua de validação e desligamento em ondas |

<!-- portfolio:rodape:inicio -->

---

<div align="center">

## Keep exploring · Continue navegando

<a href="https://github.com/quintela-bruno/arena-jogo-educacional">⬅️ 🏆 <b>Arena</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://github.com/quintela-bruno">🏠 <b>Full portfolio · Portfólio completo</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://www.linkedin.com/in/bruno-quintela-ai-automation/">💼 <b>LinkedIn</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://github.com/quintela-bruno/power-bi-cli-e-migracao"><b>CLI do Power BI</b> 📊 ➡️</a>

</div>

| 🚀 **Product platforms**<br>🇧🇷 Plataformas de produto | 📊 **Data, BI and governance**<br>🇧🇷 Dados, BI e governança | ⚙️ **Automation and infrastructure**<br>🇧🇷 Automação e infraestrutura | 🤖 **Applied AI and agents**<br>🇧🇷 IA aplicada e agentes |
|:--|:--|:--|:--|
| [💬 DescoFlow](https://github.com/quintela-bruno/descoflow-atendimento-omnichannel-ia) | 📍 **🗄️ Dataverse** | [☸️ n8n no Amazon EKS](https://github.com/quintela-bruno/n8n-queue-mode-eks) | [📣 HQ Agents](https://github.com/quintela-bruno/agentes-marketing-social) |
| [📈 Desco Business](https://github.com/quintela-bruno/desco-business-plataforma-kpis) | [📊 CLI do Power BI](https://github.com/quintela-bruno/power-bi-cli-e-migracao) | [⚡ Catálogo de automações n8n](https://github.com/quintela-bruno/n8n-automacoes-catalogo) | [🔎 Auditoria SEO, GEO e AEO](https://github.com/quintela-bruno/agentes-auditoria-seo-geo-aeo) |
| [🎯 Zé Spot](https://github.com/quintela-bruno/zespot-crm-e-analytics) | [💸 Lens](https://github.com/quintela-bruno/lens-finops-ia) | [✍️ Blog automático](https://github.com/quintela-bruno/n8n-blog-postagem-automatica) | [🧪 Matrix](https://github.com/quintela-bruno/matrix-simulacao-de-publico) |
| [📝 MeuCurri](https://github.com/quintela-bruno/meucurri-curriculo-com-ia) | [🔐 Automação LGPD](https://github.com/quintela-bruno/n8n-lgpd-anonimizacao) | [📱 Agente da Meta](https://github.com/quintela-bruno/meta-business-agente-operacional) | [🧠 AndreIA Analyst](https://github.com/quintela-bruno/andreia-analyst-extensao-chrome) |
| [🏆 Arena](https://github.com/quintela-bruno/arena-jogo-educacional) |   |   | [🎨 Brand kit para IA](https://github.com/quintela-bruno/brand-kit-design-system-para-ia) |

<p align="center"><sub>Portfolio documentation by Bruno Quintela · proprietary source code, publication authorized by the company · snapshot of Nov 2026<br>🇧🇷 Documentação de portfólio de Bruno Quintela · código-fonte proprietário, publicação autorizada pela empresa · retrato de nov/2026</sub></p>

<!-- portfolio:rodape:fim -->
