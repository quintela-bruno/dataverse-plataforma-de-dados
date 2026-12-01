# 07 — Observabilidade e operação

## O que fica registrado

A edição Standard do Snowflake não tem `ACCESS_HISTORY`. Por isso a plataforma registra a própria operação em
tabelas do `PLATFORM`:

| Tabela ou fonte | Responde |
|---|---|
| `PLATFORM.OPS.INGESTION_RUNS` | cada carga: objeto, janela, linhas exportadas e carregadas, status (`ok`, `vazio`, `divergente`), chave da pasta da tentativa |
| `PLATFORM.OPS.DBT_RUNS` | cada build do dbt, com o SHA do código: "o que rodou, quando e com qual versão" |
| `PLATFORM.OPS.LAKE_FRESHNESS` | o frescor de cada tabela do LAKE |
| `PLATFORM.OPS.RECONCILIATIONS` | conferências entre fontes |
| `PLATFORM.OPS.ERASURE_RUNS` | cada anonimização, por tabela, sem valor |
| Tabela de falhas do teste crítico | a falha do teste marcado `critical`, lida pela `transform_dbt` para alertar |
| `PLATFORM.ELEMENTARY` | resultado de cada modelo e de cada teste, com histórico ("desde quando este teste falha") |
| `QUERY_TAG` em JSON | quem gastou crédito: origem (dbt ou Airflow), alvo, modelo ou DAG e task, unidade de negócio |

O Elementary substitui uma ferramenta paga de observabilidade de dados: os resultados ficam no próprio warehouse.

## Frescor: parado não é o mesmo que vazio

| Estado | Significa |
|---|---|
| `ATRASADO` | o COPY não rodou: o relógio parou |
| `RODANDO_VAZIO` | o COPY rodou todo dia, com sucesso, e trouxe zero linha |

O segundo é o mais sutil, e é essa distinção que pega uma fonte que parou de mandar dados: um append de zero linha
atualiza o `LAST_ALTERED` e parece saudável. A manutenção só alerta o `RODANDO_VAZIO` de tabelas que trouxeram linha
em pelo menos metade dos dias antes da última semana; tabelas de catálogo que mudam pouco vão para o log, para não
deixar a DAG vermelha todo dia.

## Alertas das DAGs

- Toda DAG tem callback de falha; um teste do pytest reprova DAG sem alerta.
- O alerta sai pelo SNS (e-mail) e pelo Slack do time, fora do Snowflake.
- Às segundas, um alerta de teste prova que o caminho funciona.

## Custo

| Camada | Onde | O que diz |
|---|---|---|
| Tags de objeto `BU` e `PURPOSE` | warehouses e usuários de serviço | a finalidade (carga, transformação, BI, CI, DDL, MCP) e a unidade de negócio |
| `QUERY_TAG` | toda consulta do dbt e do Airflow | a unidade de negócio da consulta, mais modelo ou DAG e task |
| Cotas por warehouse | `architecture.yml` e monitores de recurso | o teto de cada finalidade |
| Cards diários no Slack | DAG de entregas | o custo dos dados e da infraestrutura, com o dia, a semana fechada e o mês |

O card da AWS rateia o custo da conta por projeto em cascata: primeiro a tag `Workload`; sem ela, o NodePool do
Karpenter (o nó vai para o dono do pool); sem os dois, a tag `Application`; e o que fica sem tag nenhuma vai para a
infraestrutura comum por regra de serviço (CloudWatch, Config, Route 53, Transit Gateway, IPv4 público). Crédito,
reembolso e imposto saem à parte, e o fechamento mostra a cobertura do rateio.

## Observabilidade da conta AWS

Em outubro de 2026, com cinco sistemas e uma infraestrutura comum dividindo a mesma conta AWS, o time decidiu ter
uma linguagem única de alerta, auditoria e atribuição de custo. O padrão abaixo, desenhado e implantado pelo Bruno e
versionado neste repositório como scripts idempotentes, vale para todos os projetos da conta (n8n, DescoFlow, Desco
Business, Zé Spot, o Airflow e o cluster), com CloudTrail, AWS Config, AWS Backup e Inspector como base comum e tags
de dono em todos os recursos.

### O caminho do alerta

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
  CW["alarme do CloudWatch"] --> T["tópico SNS do projeto"]
  EV["eventos de cache e falha de backup"] --> F
  CFG["regra de segurança do AWS Config"] --> F
  INS["CVE crítico do Inspector"] --> F
  AG["agendas: lembrete e revisão quinzenal"] --> F
  T --> F["Lambda formatadora"]
  F --> SL["thread no canal de alertas do Slack"]
  F -->|"só crítico"| EM["e-mail dos responsáveis"]
  F <--> DY[("DynamoDB: estado de cada thread")]
  F -.->|"falha da própria Lambda"| EM

    class CW,EV,AG,F obs
    class CFG,INS seg
    class T infra
    class SL,EM canal
    class DY dados
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
```

- **O texto mora no alarme, não no código.** A descrição tem uma linha por campo (problema, fato com valor e limite,
  impacto, ação, unidade). A tag `Gravidade` decide se vai e-mail; a tag `Application` diz de que projeto é. Alarme novo
  não exige mexer na Lambda.
- **Dois níveis, sem alerta informativo:** crítico (parou ou perde dado em minutos: Slack e e-mail) e atenção (vai
  parar se ninguém agir: só Slack).
- **Sustentação, não pico:** três períodos de cinco minutos, salvo "fora do ar", "fila travada" e "falhou".
- **Uma thread por problema:** o "resolvido" chega na própria thread com a duração; alarme que volta em até uma hora
  reabre a mesma thread, sem novo e-mail; crítico aberto há 30 minutos recebe um único lembrete.
- **Uma causa, uma mensagem:** uma tag de supressão cala o alarme filho enquanto a causa está aberta (por exemplo,
  "fila travada" calada enquanto "Redis fora do ar" dispara).
- **Mensagem curta, com link e pista:** alarme de Lambda já traz a primeira linha de erro do log e o Request ID, e toda
  mensagem termina com uma frase pronta para pedir a investigação a um agente de IA.
- **Revisão quinzenal automática:** alarmes que tocaram três vezes ou mais, alarmes presos em "sem dados", recursos
  sem tags obrigatórias, vulnerabilidades por projeto (Inspector e Dependabot) e o custo do próprio monitoramento.

### Cobertura por projeto

| Projeto | Alarmes |
|---|---|
| n8n | 17 de infraestrutura, 3 de pod, 2 de erro 5xx, 2 de certificado |
| DescoFlow | 7 de banco e Redis, 2 de pod, 1 de 5xx, 1 de certificado |
| Desco Business | 7 de banco e Redis, 2 de pod, 1 de 5xx, 1 de certificado |
| Zé Spot | 65 (banco, APIs, Firehose, agendas e alarme de erro para 46 funções Lambda) |
| Airflow | 5 de banco, 4 de pod, 1 de 5xx, 1 de certificado |
| Cluster | nó fora do ar, agente parado, ingress, reinícios, falha de backup e, desde novembro de 2026, 8 de NLB por zona |

### Métricas do cluster

O agente do CloudWatch roda com Pod Identity e publica uma lista fechada de cerca de 30 métricas (réplicas por
deployment, reinícios por namespace, nós por condição, requisições por host e classe, vencimento de certificado). O
Container Insights foi descartado: com a lista fechada de métricas, o mesmo resultado sai por uma fração do custo.

### Auditoria, conformidade e backup

- **CloudTrail:** eventos de escrita de gerenciamento, multirregião, 90 dias. Como primeira cópia dos eventos de
  gerenciamento, não tem custo de eventos na AWS.
- **AWS Config:** 31 tipos de recurso (instâncias efêmeras do Karpenter ficam fora de propósito, porque cada mudança
  custa); regras de tags obrigatórias, proteção contra exclusão e acesso público no RDS, leitura pública no S3 e SSH
  fechado. Só a passagem de conforme para não conforme vai ao canal.
- **AWS Backup:** plano diário com 35 dias de retenção para os bancos dos projetos da conta.
- **Amazon Inspector:** escopo fechado por custo (imagens de um projeto e as funções expostas à internet), com aviso
  só de CVE crítico, novo, com correção ou exploit público, uma mensagem por recurso por dia.

O monitoramento foi desenhado para custar pouco: métricas escolhidas uma a uma, recursos efêmeros fora do Config,
Inspector com escopo fechado e o próprio custo do monitoramento na revisão quinzenal.

## Rotina de operação

| Horário (Brasília) | O que acontece |
|---|---|
| 00:30 a 01:25 | cargas dos sistemas transacionais, do CRM, do atendimento, das planilhas e do GA4 |
| 00:30 em diante | o dbt espera as cargas e constrói; em dia normal, pronto antes das 04:05 |
| 03:30 | carga de mídia paga; entregas para Sheets e Slack assim que o dbt termina |
| segundas, ~04:05 | varredura LGPD |
| 05:15 e 08:15 | entregas diárias para o CRM |
| 05:30 | frescor, expurgo, deriva e custo |
| 08:37 | cron do deploy pendente da madrugada |
| de hora em hora e de 10 em 10 min | gasto de mídia ao CRM, realizado nas planilhas, sondas do produto |

O "café da manhã" de quem opera são três consultas: tabelas fora do frescor, cargas de hoje com status diferente de
`ok` e builds do dbt de hoje.

## Runbooks documentados

| Situação | O que fazer |
|---|---|
| Reprocessar uma carga dentro do prazo do pouso | COPY da pasta da tentativa registrada no `INGESTION_RUNS` |
| Trazer um histórico | DAG `backfill_lake` com objeto, coluna de corte e janela; ela não move a marca d'água do diário |
| Evento novo fora do contrato do CRM | separar o que já é lido por outra view, reaplicar a view de contrato, trazer o atraso por uma view temporária e catalogar o evento no seed antes do próximo build |
| Implantar fora da janela ou voltar uma versão | disparo manual do workflow de implantação, com opção de forçar ou de rollback |
| Investigar um alarme da AWS | roteiro em cinco passos para pessoa ou agente: o alarme, a janela, o erro (log com Request ID), o que mudou (deploy e CloudTrail) e a proposta de correção como PR |
| Anonimização sob demanda que falhou | o motivo vem no resultado; o registro da execução mostra o que foi trocado |

## Regras de operação

- **Entrega degradada em vez de entrega ausente.** Quando uma plataforma de mídia não entrega todos os dias da janela,
  o resumo diário sai com um aviso de dias faltantes por plataforma, e as demais plataformas seguem.
- **Uma versão em todos os pods.** O deploy automático com tag imutável garante scheduler e pods de tarefa sempre na
  mesma versão.
- **Ingress com mais de uma réplica (novembro de 2026).** Escalar o controlador de ingress no cluster compartilhado
  depende de rede entre os nós e de balanceamento entre zonas. O ajuste ligou o balanceamento entre zonas, alinhou as
  portas entre os nós e criou oito alarmes de "zona do balanceador sem alvo saudável"; validar o ingress depois de
  qualquer mudança no cluster virou regra escrita do projeto.
- **Alerta fora do warehouse.** Na conta antiga, o monitoramento rodava como task dentro do Snowflake e pesava no
  consumo; na nova, o alerta é externo e testado toda semana.
