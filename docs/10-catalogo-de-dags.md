# 10 — Catálogo de DAGs

Retrato de novembro de 2026: 29 DAGs declaradas no `architecture.yml`. Toda DAG tem nome `<verbo>_<sistema>`, com um
de sete verbos (`ingest`, `transform`, `export`, `maintain`, `backfill`, `inventory`, `monitor`), mora num arquivo com
o nome dela, declara uma tag de unidade de negócio e tem callback de falha. As DAGs de ingestão rodam uma execução por
vez e nunca escrevem na origem. Horários no fuso de Brasília.

Onde o nome real da DAG carrega o nome interno de um sistema de outro time ou de um fornecedor, ele aparece aqui como
`<descrição funcional>`.

## Agenda da madrugada

```mermaid
gantt
  title Madrugada típica (horário de Brasília)
  dateFormat HH:mm
  axisFormat %H:%M
  section Cargas
  Réplicas Postgres e SQL Server     :00:30, 30m
  CRM próprio                        :01:00, 25m
  Social, busca, atendimento, Sheets, GA4 :01:05, 30m
  ERP, câmbio, tickets               :01:30, 25m
  Mídia paga                         :03:30, 30m
  section Transformação
  Espera das cargas                  :00:30, 180m
  build_lake e build_core            :03:15, 50m
  section Entregas
  Sheets e Slack                     :04:05, 20m
  LGPD (segundas)                    :04:05, 10m
  CRM — bookings e base de alunos    :05:15, 15m
  Manutenção                         :05:30, 20m
  CRM — total diário                 :08:15, 15m
```

O gráfico é ilustrativo: as cargas começam nos horários indicados, mas o dbt e as entregas são disparados por espera,
não por relógio.

## Ingestão (`ingest_*`)

| DAG | Horário | Origem (descrição funcional) | Mecanismo |
|---|---|---|---|
| `ingest_postgres` | 00:30 | réplicas Postgres de produtos (simulados e questões, correção de redação, vestibular, pagamentos) | um grupo por réplica; o Airflow extrai e faz COPY; objetos gerados a partir do catálogo |
| `ingest_<banco transacional>` | 00:46 | banco transacional central (SQL Server) | descobre as tabelas na hora; o dbt tipa cada uma num `base_` |
| `ingest_<sistema acadêmico>` | 00:50 | sistema acadêmico da pós-graduação | API |
| `ingest_zespot` | 01:00 | CRM próprio (Aurora) e o histórico de eventos | o Aurora exporta as views de contrato; uma tarefa avisa quando surge evento fora do contrato |
| `ingest_social` | 01:05 | Instagram, Facebook, LinkedIn, YouTube | dlt |
| `ingest_search_platforms` | 01:10 | Search Console e Bing Webmaster | dlt |
| `ingest_descoflow` | 01:15 | plataforma de atendimento | COPY dos arquivos que ela empurra, conferido pelos manifestos |
| `ingest_sheets` | 01:20 | 16 abas do Google Sheets | API, uma tarefa por aba |
| `ingest_ga4` | 01:25 | GA4 (três propriedades) | dlt |
| `ingest_<gateway de pagamento>` | 01:30 | gateway de pagamento: previsão e contabilidade | relatórios; relê dias |
| `ingest_<ERP>` | 01:35 | ERP: vendas e planejamento orçamentário | relatórios; relê dias |
| `ingest_bcb` | 01:40 | Banco Central: câmbio de venda do dólar | API; fora da espera do dbt |
| `ingest_<tickets do atendimento>` | 01:45 | tickets do atendimento ao aluno | API |
| `ingest_ad_platforms` | 03:30 | Google Ads, Meta, Bing e OpenAI Ads | dlt; um grupo por plataforma, uma tarefa por conta; relê 28 dias |
| `ingest_app_store` | 10:00 | relatórios de venda da App Store | API; fora da espera do dbt (conciliação) |
| `ingest_google_play` | 10:05 | relatórios de venda do Google Play | API; fora da espera do dbt |

## Transformação

| DAG | Horário | O que faz |
|---|---|---|
| `transform_dbt` | 00:30, e espera | uma espera por carga do dia (até 05:00) → `build_lake` → `build_core` (um `dbt build`, pod próprio) → `rerun_core` uma vez se cair → dbt docs, linhagem e alerta do teste crítico |

## Entregas (`export_*`)

| DAG | Horário | Destino | O que entrega |
|---|---|---|---|
| `export_zespot` | de hora em hora (:15) e 05:15, 08:15, 20:15 | CRM próprio | gasto de mídia de hoje e ontem por conta (envelopes assinados com HMAC, um por plataforma, conta e dia); total diário para reconciliação; bookings, base de alunos, matrículas corporativas e metas |
| `export_sheets` | 03:30, e espera o dbt | Google Sheets | dez abas de relatório, uma tarefa por aba |
| `export_sheets_hourly` | de hora em hora (:05) | Google Sheets | o realizado do dia (tráfego, leads, vendas) a partir do funil ao vivo do CRM |
| `export_slack` | 03:30, e espera o dbt | Slack | resumo diário de KPIs por unidade de negócio, com cards renderizados; mudanças nas contas de anúncio; cards de custo dos dados e da infraestrutura |
| `export_<ERP>` | 01:04 | ERP | cliente e linha de recebível; reenvio de uma transação por parâmetro |

## Manutenção (`maintain_*`)

| DAG | Horário | O que faz |
|---|---|---|
| `maintain_platform` | 03:30, e espera o dbt | às segundas, a varredura LGPD logo depois do dbt; às 05:30, frescor, expurgo, deriva contra o `architecture.yml`, custo dos warehouses e, às segundas, o teste do alerta |
| `maintain_erasure_request` | sem agenda | anonimização LGPD de um pedido, disparada pelo n8n pela API; pool de uma vaga compartilhado com a varredura semanal |
| `maintain_<oferta combinada>` | sem agenda | troca de uma oferta combinada numa landing page, manual e em etapas (diff, confirmação, verificação) |

## Monitoramento (`monitor_*`)

| DAG | Horário | O que faz |
|---|---|---|
| `monitor_product` | de 10 em 10 minutos | pagamento (:10), checkout e contas (a cada 10 min), landing pages (:20), blog (:40); não lê nem escreve no Snowflake |
| `monitor_lead_score` | 07:50 | o score do dia saiu, comparação com o cartão de regras, PSI, calibração e hora de retreinar |

## Uso manual

| DAG | O que faz |
|---|---|
| `backfill_lake` | carga histórica de qualquer origem em janelas mensais, com parâmetros; não move a marca d'água do diário |
| `inventory_sources` | inventário das origens, ocupando o mesmo pool do servidor de origem |

## Módulos compartilhados

As DAGs são finas; a lógica mora em módulos com prefixo `_`, cada um com teste:

| Módulo | Responsabilidade |
|---|---|
| ingestão | o grupo de quatro tarefas, a montagem e a conferência da chave do pouso, a janela por tentativa |
| extrator | leitura em lotes e gravação de partes gzip |
| agenda | horários da madrugada, pools por servidor de origem, prazo das cargas e início das entregas |
| esperas | espera por carga e por dbt, com a data lógica certa |
| compartilhado | configuração comum, tag de unidade de negócio e publicação de alerta |
| monitoramento | memória do aviso por tarefa, sondas web e de navegador |
| anonimização | o código comum à varredura semanal e ao pedido sob demanda |
| acesso à API | os usuários de serviço da API do Airflow e os papéis de cada um |
| custo | `QUERY_TAG`, custo do Snowflake e rateio da AWS, cards de custo |
| arquitetura | leitura do `architecture.yml` e cálculo da deriva |
| lake gerado | objetos das réplicas, gerados a partir do catálogo (não se editam à mão) |

## Testes que guardam as DAGs

- O DagBag real carrega sem erro, e toda DAG declara uma unidade de negócio.
- Toda DAG tem alerta de falha; toda DAG de ingestão roda uma por vez e não escreve na origem.
- O encaixe entre a agenda, o horário de cada DAG e a data lógica da espera é testado.
- A lista de escritas no S3 está no teste do pouso: escrita nova muda a lista, à vista do diff.
