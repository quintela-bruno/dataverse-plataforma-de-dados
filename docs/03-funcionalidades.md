# 03 — Funcionalidades

Catálogo do que a plataforma faz, por capacidade. A lista DAG a DAG, com horário, está em
[10 — Catálogo de DAGs](10-catalogo-de-dags.md).

## 1. Ingestão padronizada

Todo objeto ingerido passa pelo mesmo grupo de quatro tarefas, escrito uma vez num módulo compartilhado:

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
  J["janela: lê a marca d'água no PLATFORM.OPS"] --> E["exportar: SELECT incremental, partes gzip no S3"]
  E --> C["copiar: COPY da pasta da tentativa"]
  C --> F{"confirmar: carregadas = exportadas?"}
  F -->|sim| OK["registra ok e avança a marca d'água"]
  F -->|não| DV["registra divergente e falha a task"]

    class J,E,C app
    class F seg
    class OK dados
    class DV obs
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
```

| Característica | Detalhe |
|---|---|
| Janela | do último fim confirmado até o fim do intervalo lógico da execução; a primeira execução de um objeto é carga completa |
| Exportação | o Airflow lê em lotes e grava partes de um milhão de linhas, gzip nível 1 (4,5× de compressão a 145 MB/s numa amostra medida) |
| Pasta por tentativa | cada tentativa grava numa pasta própria; o COPY lê só ela, então parte de tentativa que caiu nunca entra |
| Confirmação | contagem da execução no LAKE contra a contagem informada pela origem, com tolerância zero |
| Registro | toda execução vira linha em `PLATFORM.OPS.INGESTION_RUNS`, inclusive a divergente, que não move a marca d'água |
| Pools de origem | cada servidor de origem tem um pool de vagas no Airflow, para duas DAGs não somarem carga no mesmo banco |

Variações sobre o mesmo padrão:

- **Banco transacional (SQL Server):** as tabelas são descobertas na hora da carga; o dbt tipa cada uma num modelo
  `base_`.
- **CRM próprio:** o próprio Aurora exporta para o S3 pela extensão `aws_s3`, a partir de views de contrato; o dado
  nunca atravessa o worker.
- **Plataforma de atendimento:** o sistema de origem empurra os arquivos; a DAG lê os manifestos antes do COPY e
  compara a soma de linhas declarada com o que entrou.
- **APIs (dlt):** mídia paga relê os últimos 28 dias todo dia, porque as plataformas corrigem dado retroativo.

## 2. Transformação

| Etapa | O que faz |
|---|---|
| `wait_for_loads` | uma espera por carga do dia, até as 05:00; a que vence avisa e deixa o build seguir sem ela |
| `build_lake` | constrói o staging gerado das réplicas, numa única task |
| `build_core` | um `dbt build` só (staging, intermediate e marts, com os testes na ordem do grafo), num pod próprio |
| `rerun_core` | se o `build_core` cai, dispara uma rodada nova uma única vez |
| Documentação | publica o dbt docs e a linhagem coluna a coluna no menu do Airflow |
| Teste crítico | a falha de um teste marcado `critical` vira linha no `PLATFORM.OPS` e gera alerta |

## 3. Entregas para fora (reverse ETL)

| Destino | O que recebe | Cadência |
|---|---|---|
| Zé Spot | gasto de mídia de hoje e de ontem por plataforma e conta, em envelopes assinados com HMAC; o total diário do warehouse para reconciliação; base de alunos; metas | de hora em hora e em horários fixos |
| Google Sheets | dez abas de relatório (mídia, budget, metas hora a hora, realizado) | assim que o dbt do dia termina, e de hora em hora para o realizado |
| Slack | resumo diário de KPIs por unidade de negócio, com cards em imagem renderizados no Chromium; mudanças nas contas de anúncio; cards de custo dos dados e da infraestrutura | diário e na hora |
| ERP | cliente e linha de recebível das vendas | diário, com reenvio por parâmetro |

Regras comuns às entregas:

- a entrega espera o dbt do dia (`wait_for_dbt`); a espera vencida falha e avisa, e a entrega não sai com dado velho;
- uma plataforma que falha não segura as outras; o destino mantém o último envio bom;
- postar no Slack não tem nova tentativa automática, para a mensagem não sair duas vezes.

## 4. Manutenção da plataforma

A DAG `maintain_platform` roda todo dia:

| Tarefa | O que faz |
|---|---|
| Frescor | distingue `ATRASADO` (o COPY não rodou) de `RODANDO_VAZIO` (rodou com sucesso e trouxe zero linha); só alerta o segundo para tabelas que costumam ter dado |
| Expurgo | apaga do LAKE de carga completa o que passou de 30 dias, sempre guardando a última carga |
| Deriva | compara a conta com o `architecture.yml` |
| Custo | compara o consumo de cada warehouse com a cota declarada |
| Teste do alerta | às segundas, dispara um alerta de teste para provar que o caminho funciona |
| LGPD | às segundas, logo depois do dbt, roda a varredura de anonimização dos pedidos registrados |

## 5. LGPD: anonimização semanal e sob demanda

- **Semanal:** toda segunda, todos os pedidos não retidos são reaplicados no LAKE e nos bancos do dbt, porque a origem
  pode trazer a pessoa de volta.
- **Sob demanda:** a DAG `maintain_erasure_request`, disparada pelo fluxo LGPD do n8n pela API do Airflow com o
  identificador do pedido, anonimiza só aquele pedido, na hora.

O desenho completo está em [06 — Segurança e privacidade](06-seguranca-e-privacidade.md).

## 6. Monitoramento do produto

Sondas sintéticas que saíram do CI dos repositórios de produto e viraram uma DAG (`monitor_product`, de 10 em 10
minutos), com um grupo por área:

| Área | O que confere |
|---|---|
| Pagamento | recusa por código e por gateway, aprovação por pessoa, meio de pagamento parado, contra as quatro semanas anteriores |
| Checkout | serviços, a tela de cada unidade de negócio (verde até 4 s, amarelo até 8 s, vermelho acima) e o clique vindo de anúncio |
| Contas | telas de login e cadastro, senha errada recusada, login social abrindo sem erro |
| Landing pages | status 200, botão de compra com plano válido, mídia servida pelo CDN, sitemap indexável, captação de lead chegando ao CRM |
| Blog | home, um post e a mídia de todo o sitemap |

O aviso tem memória por tarefa: avisa na segunda rodada ruim seguida nas sondas de 10 minutos, lembra a cada 2 ou 6
horas, avisa quando piora e quando volta, com a duração. A sonda de pagamento olha o resultado do pagamento, e não só
a disponibilidade da página, porque é o resultado que importa para o negócio.

## 7. Modelos de machine learning

| Modelo | O que entrega | Como é servido |
|---|---|---|
| Score de lead | posição, faixa e probabilidade de compra em 14 dias por pessoa e unidade de negócio; LightGBM em duas unidades, cartão de pontos portado do legado na terceira | tabela do produto refeita toda madrugada; artefatos do modelo versionados com card e manifest |
| Monitor do score | PSI da probabilidade e das features, calibração, tamanho da base, comparação com o cartão de regras | DAG diária `monitor_lead_score` |
| Nota de renovação | probabilidade de recompra por contrato; AUC de 0,80 em validação fora do tempo | tabela do produto, diária |
| Mix de mídia (MMM) | custo por venda de cada canal e proposta de verba na margem | notebooks de análise, com a entrada semanal montada em modelo dbt |

Os modelos de ML são validados sempre fora do tempo (sem sorteio aleatório, que vazaria sazonalidade para o treino).

## 8. Conector do Claude (MCP)

O Claude (web, desktop e celular) consulta a conta pelo servidor MCP gerenciado do Snowflake:

- uma ferramenta só, SQL com `read_only: true`, até 300 s;
- OAuth com PKCE e login individual por SSO; a integração só aceita o papel `MCP_READER`;
- o papel lê só o produto e quatro tabelas de operação; nenhum dado pessoal;
- warehouse próprio (`WH_MCP`, X-Small, suspende em 1 s) com cota mensal própria, para o custo sair separado.

## 9. Linhagem e documentação geradas do código

- **Linhagem coluna a coluna**, da tabela no sistema de origem até o mart, montada sem warehouse em cerca de 25 s:
  os contratos das DAGs dizem qual coluna da origem vira qual chave do `PAYLOAD`; o `sqlglot` resolve cada coluna de
  saída dos modelos. A interface é a do dbt-colibri (MIT), num HTML que abre offline, mais CSVs de arestas e
  dicionário.
- **Site de documentação privado**, regenerado a cada merge: o desenho da arquitetura, a agenda da madrugada, as DAGs
  e a fila de tarefas saem do código.
- Uma apresentação de 46 slides com gerador próprio, para explicar a plataforma de ponta a ponta.

## 10. Ferramentas de engenharia

O `Makefile` concentra o fluxo de trabalho:

| Alvo | O que faz |
|---|---|
| `make instalar` | dependências travadas (`uv`), o virtualenv do dbt e o hook de pre-push |
| `make pronto` | antes de todo push (~1 min): rebase, numeração do DDL, ruff, gates do diff, pytest e mutantes do que mudou |
| `make verificar` | tudo o que roda sem warehouse: regras, gates, sintaxe, colunas, gerados, dado pessoal, lint, `dbt parse`, pytest |
| `make subir` | Airflow, MinIO e um Aurora falso com o contrato de origem aplicado, na máquina local |
| `make contrato` | as views de contrato do CRM contra o Aurora falso, caso a caso |
| `make linhagem` | a linhagem coluna a coluna |
| `make arquitetura`, `make nomes`, `make regras` | os gates de arquitetura, nomenclatura e regras de modelagem |
| `make mutantes` | as baterias de mutação das specs |
| `make fila` | lista as tarefas em aberto, por frente |
| `make arquivar` | regenera os requisitos vigentes a partir dos deltas das specs |
| `make k8s-render` | renderiza e valida o chart do Airflow para duas versões de Kubernetes |
| `make site` | gera o site de documentação localmente |
