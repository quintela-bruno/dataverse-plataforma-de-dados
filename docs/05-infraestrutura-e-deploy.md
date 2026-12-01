# 05 — Infraestrutura e deploy

## Snowflake

| Item | Configuração |
|---|---|
| Conta | dedicada à plataforma, edição Standard, na mesma região AWS do pouso, do cluster e dos bancos de origem |
| Autenticação | par de chaves RSA para todo usuário de serviço (a conta não aceita senha); SSO SAML para pessoas |
| Teto | teto de consumo mensal da conta, repartido em cotas por warehouse |
| Monitores de recurso | só avisam; nenhum suspende warehouse, para uma cota estourada não derrubar o produto |

Seis warehouses Gen1 X-Small, um por finalidade, cada um com cota mensal declarada no `architecture.yml`:

| Warehouse | Finalidade |
|---|---|
| `WH_TRANSFORM` | dbt de produção (a maior cota) |
| `WH_LOAD` | cargas e exports |
| `WH_CI` | dbt das pull requests |
| `WH_DEV` | sessões e dbt de desenvolvimento |
| `WH_BI` | Power BI, Desco Business, growth e n8n |
| `WH_MCP` | conector do Claude |

Separar por finalidade é o que permite atribuir custo: o CI chegou a ser 44% do compute da conta numa semana, e a
medição só foi possível porque ele tinha warehouse próprio. A correção (seleção de modelos contra o último build de
produção, ver [08](08-qualidade-e-engenharia.md)) saiu dessa medição.

## AWS

O Airflow roda no cluster EKS compartilhado do time de dados, numa conta AWS dedicada, em namespace próprio.

| Recurso | Configuração |
|---|---|
| EKS | chart oficial do Airflow 1.22.0 como chart guarda-chuva, sincronizado pelo ArgoCD; validado no CI para Kubernetes 1.30 e 1.34 |
| Nós | NodePool dedicado do Karpenter para o Airflow (instâncias m6a desde novembro de 2026; antes, m5) |
| Executor | `LocalExecutor` e `KubernetesExecutor` juntos: o resto roda no scheduler; a exportação, o `build_core`, as sondas com Chromium e os cards rodam em pod próprio |
| Pod de exportação | 1 vCPU e 2 GiB; probes com folga para não matar o scheduler durante picos |
| Banco de metadados | RDS PostgreSQL, `db.t4g.small` desde novembro de 2026 |
| Imagem | ECR; tag imutável por SHA do commit; `pullPolicy: IfNotPresent` |
| Conexões | HashiCorp Vault, lidas pelo `VaultBackend` do Airflow |
| Segredos do chart | `ExternalSecret` lendo a Vault (chave do dbt, OAuth do login, webhook do Slack, senhas dos usuários de serviço da API) |
| Permissão do pod | IRSA com política mínima, versionada no repositório e aplicada pelo Crossplane: no pouso, o Airflow só grava no prefixo dele e não apaga |
| Login da UI | Google, restrito ao domínio da empresa; acesso pela VPN, atrás de um NLB interno |

Buckets por finalidade, criados por script idempotente:

| Bucket | Uso | Expiração |
|---|---|---|
| Pouso | arquivos que o COPY lê | 7 dias (30 no prefixo da plataforma de atendimento) |
| Logs | logs do Airflow | 90 dias |
| Saída | arquivos para outros sistemas (base de alunos, metas) | 7 dias |
| Artefatos | dbt docs e linhagem | sem expiração |
| Arquivo | bruto da conta antiga | Object Lock por 36 meses |

Topologia de implantação:

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
  vpn(["Time de dados pela VPN"]) --> nlb["NLB interno"]
  subgraph k_eks["Cluster EKS compartilhado do time de dados   "]
    argo["ArgoCD: chart oficial 1.22.0 como guarda-chuva"]
    subgraph k_ns["Namespace do Airflow, NodePool dedicado (Karpenter, m6a)   "]
      sch["scheduler: LocalExecutor + KubernetesExecutor"]
      web["api-server, dag-processor, triggerer"]
      pods["pods de tarefa: exportar, build_core, Chromium"]
    end
    eso["External Secrets"]
  end
  rds[("RDS PostgreSQL db.t4g.small: metadados")]
  ecr[("ECR: tag imutável por SHA")]
  vault["HashiCorp Vault: conexões e segredos"]
  irsa["IRSA mínimo, aplicado pelo Crossplane"]
  s3[("S3: pouso, logs, saída, artefatos e arquivo")]
  snow[("Snowflake: chave RSA")]
  goog["Login Google do domínio da empresa"]

  nlb --> web
  argo -->|"sync"| k_ns
  ecr -->|"imagem por SHA"| sch & pods
  sch & web --> rds
  sch -->|"VaultBackend"| vault
  eso --> vault
  irsa --> pods
  pods -->|"grava só no prefixo, sem apagar"| s3
  pods --> snow
  web --> goog

  class vpn canal
  class nlb,argo,ecr infra
  class sch destaque
  class web,pods app
  class eso,vault,irsa,goog seg
  class rds,s3,snow dados
    style k_eks fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style k_ns fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

### Por que EKS, e não ECS ou MWAA

O primeiro desenho previa um Airflow em ECS Fargate. Ele chegou a rodar, mas cada banco de produção exigiria uma nova
regra de rede e uma nova credencial na conta do ECS. No EKS do time, a rede para os bancos e a Vault já existiam: esse
foi o argumento decisivo. O MWAA (o Airflow gerenciado da AWS) também não resolvia o acesso aos bancos, e a menor
classe já traria um custo fixo próprio só pelo orquestrador, sem aproveitar o cluster existente. A virada do ECS para o EKS herdou o
banco de metadados para manter o histórico, com uma regra: nunca dois schedulers ligados no mesmo banco.

## A imagem

| Peça | Versão | Por quê |
|---|---|---|
| Airflow | 3.3.2, Python 3.13 | Task SDK e Assets; Apache 2.0 |
| dbt Core | 1.12.5 + dbt-snowflake 1.12.1, em virtualenv próprio | linha 1.x estável; a distribuição Fusion (licença ELv2) não é usada em lugar nenhum |
| astronomer-cosmos | 1.15.1 | dbt dentro do Airflow |
| Manifest do dbt | gerado no build da imagem | deixar o Cosmos rodar `dbt parse` a cada varredura de DAGs faria do scheduler o gargalo |
| Playwright | 1.63, com o Chromium headless | sondas do checkout e das contas, e renderização dos cards |
| Dependências | travadas em `uv.lock` e num arquivo de constraints do dbt | a mesma versão na imagem, no `make instalar` e no CI |

## CI/CD

Sete workflows do GitHub Actions:

| Workflow | Gatilho | O que faz |
|---|---|---|
| CI | pull request e fila de merge | gates, pytest em quatro fatias paralelas, build da imagem na PR e, na fila de merge, o dbt contra o Snowflake no schema da PR |
| Método | pull request | gate "a spec cobre o diff" e as baterias de mutação das tabelas tocadas, em até 16 fatias |
| Publicar imagem | push no `main` | publica a imagem `:<sha>` no ECR por OIDC, sem chave de longa duração |
| Implantar Airflow | chamado pela publicação, por cron diário e à mão | grava o chart e a tag no branch `deploy` |
| Aplicar DDL | manual | plano sem segredo, com hash SHA-256; aplicação num environment protegido, o único com a chave do usuário de DDL |
| Cache da imagem | push no `main` | mantém o cache de camadas para PRs mais rápidas |
| Publicar site | push no `main` | regenera o site de documentação privado |

### O deploy automático

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
  M["merge no main"] --> P["publica a imagem :sha no ECR"]
  P --> Q{"está na janela das cargas (00:15 a 08:30)?"}
  Q -->|não| D["commit no branch deploy: chart do commit + tag"]
  Q -->|sim| PE["marca como pendente"]
  PE --> CR["cron das 08:37 implanta o pendente"] --> D
  D --> A["ArgoCD vê o branch e sincroniza"]
  A --> H["hooks: migração do banco e criação de pools e usuários"]
  H --> R["rollout: todos os pods no mesmo SHA"]

    class M destaque
    class P,D,CR,A infra
    class Q seg
    class PE obs
    class H,R app
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

- Do merge aos pods, cerca de 15 minutos.
- O branch `deploy` é linear e só anda para a frente: o script recusa commit que não descende do `main` e
  reexecução de workflow antigo. Até o rollback é um avanço (um commit novo apontando para a versão anterior).
- Merge na janela das cargas não reinicia o scheduler: o build do dbt é tarefa pesada, e reiniciar no meio mataria a
  madrugada inteira. Há uma opção explícita para forçar, que mata o que estiver rodando.
- O deploy automático substituiu o Sync e o Restart manuais no ArgoCD, e a tag imutável em todos os pods garante
  scheduler e pods de tarefa sempre na mesma versão do código.

### DDL governado

- Todo DDL da conta é um arquivo numerado em `infra/snowflake/`, com a primeira linha dizendo quando foi aplicado.
  Mais de 200 arquivos em novembro de 2026.
- Depois de aplicado, o arquivo é imutável: um gate reprova editar ou apagar arquivo que já estava aplicado na base do
  diff. Conserto é arquivo novo.
- Cada arquivo declara o que pode criar e apagar; testes conferem o DDL contra o `architecture.yml`.
- A PR mostra o plano do DDL no resumo do job.

## Ambientes

| Ambiente | Onde | Para quê |
|---|---|---|
| Produção | `LAKE`, `TRANSFORM`, `ANALYTICS`, `PLATFORM` | o que roda todo dia |
| Desenvolvimento | `ANALYTICS_DEV`, um schema por pessoa | dbt no VS Code, papel `DEV_ANALYTICS`, `WH_DEV` |
| CI | `ANALYTICS_CI`, um schema por PR | build do que a PR muda, apagado com ela |
| Local | Docker Compose: Airflow, MinIO e Aurora falso | contrato de origem e gates, sem warehouse |

O ambiente local diz o que prova e o que não prova: cobre o contrato de origem e os gates; não cobre COPY nem
`dbt build` contra dado real, que é trabalho do job de dbt na fila de merge.

## Otimização de custo

O custo de infraestrutura ficou bem abaixo da média de mercado para uma ferramenta desse tipo. As técnicas usadas:

| Técnica | Onde | Efeito |
|---|---|---|
| Teto de consumo e cota por finalidade | conta Snowflake e seis warehouses no `architecture.yml`; monitores de recurso que avisam sem suspender | gasto previsível sem derrubar o produto quando uma cota estoura |
| Warehouses pequenos e auto-suspend | seis warehouses Gen1 X-Small; o do conector do Claude suspende em 1 s | compute pequeno, cobrado pelo tempo em uso |
| Atribuição por finalidade e por unidade de negócio | warehouse por finalidade, tags `BU` e `PURPOSE`, `QUERY_TAG` em JSON | a medição que achou o CI consumindo quase metade do compute e levou à correção |
| CI seletivo | `state:modified+` contra o último build verde de produção, `--defer` e clone só dos incrementais tocados ([08](08-qualidade-e-engenharia.md)) | o dbt da PR deixou de reconstruir a linhagem inteira |
| Nada de camada extra sem ganho | transacional direto no Snowflake, sem lake separado no S3 ([09](09-decisoes-e-aprendizados.md)) | uma camada e um catálogo a menos para operar |
| Reaproveitar o cluster do time | Airflow no EKS compartilhado, NodePool dedicado do Karpenter, RDS `db.t4g.small` | sem orquestrador gerenciado com custo fixo próprio |
| Ferramenta aberta no lugar de SaaS | Elementary com resultados no próprio warehouse | sem licença de observabilidade de dados |
| Expiração por bucket | pouso e saída em 7 dias, logs em 90 dias | armazenamento sem crescer indefinidamente |
| Rateio da AWS em cascata | tag `Workload`, NodePool do Karpenter, tag `Application`, infraestrutura comum por regra de serviço | custo por projeto visível no card diário |
| Monitoramento enxuto | lista fechada de métricas no agente do CloudWatch, Inspector com escopo fechado, efêmeros fora do Config ([07](07-observabilidade-e-operacao.md)) | observabilidade completa por uma fração do custo do Container Insights |

A meta de custo do projeto, definida no início, era reduzir o gasto em relação ao warehouse legado. O documento de
decisão registra que a meta se alcança **desligando o legado**, não otimizando a plataforma nova, cujo consumo diário
era pequeno quando foi medido.
