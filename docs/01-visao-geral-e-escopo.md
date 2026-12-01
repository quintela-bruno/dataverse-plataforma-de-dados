# 01 — Visão geral e escopo

> Retrato de novembro de 2026. Os números citados foram medidos pelo próprio projeto e vêm com a data da medição.

## Contexto

A edtech tinha um ecossistema de dados que cresceu junto com as unidades de negócio. Um levantamento feito em
setembro de 2026, só com leitura de metadados (catálogos do Snowflake, do BigQuery e dos orquestradores), mediu a
escala do que precisava ser migrado:

| O que existia | Medida (set/2026) |
|---|---|
| Orquestradores Airflow | 3 instâncias, 1.263 DAGs registradas, 406 ativas (32% de aproveitamento) |
| Snowflake Tasks | 893, sendo 664 ativas, com DDL fora de revisão de código |
| Procedures | 313 de 399 montavam SQL em tempo de execução |
| Lake | BigQuery, ligado ao Snowflake por uma ponte de arquivos acionada por 91 tasks ativas |
| Power BI | 180 vínculos de dataflows Gen1 |
| Notebooks de carga | 42 ativos, 81% terminando em Google Sheets |

O mesmo levantamento olhou as views lidas pelos painéis:

- entre o painel e a tabela física havia de **quatro a sete saltos**; 83 das 150 views atravessavam cinco ou mais
  objetos;
- **114 de 150** views tinham regra de negócio embutida (o conceito de "aluno ativo" existia em várias versões);
- **85%** aplicavam um filtro dentro da própria view;
- **42 de 150** tinham grão mais fino que a chave declarada, o que pede cuidado em qualquer agregação;
- o monitoramento rodava como task dentro do próprio Snowflake.

## O problema

Nessa escala, responder "de onde vem este número", "quanto custa produzi-lo" e "onde está o dado pessoal desta
pessoa" exigia investigação manual em DDL. O objetivo passou a ser um caminho único, declarado e verificável por
máquina, com custo atribuído e operação independente de pessoas ou máquinas específicas.

## Objetivos

1. **Um repositório, um orquestrador, um projeto dbt, uma conta Snowflake.**
2. **Arquitetura declarada e verificada por máquina**: o que não está declarado não entra (o CI reprova).
3. **Rastreabilidade coluna a coluna**, da tabela no sistema de origem até o mart.
4. **Custo com teto**: teto de consumo mensal no Snowflake, com cota por warehouse e custo atribuído por unidade de
   negócio.
5. **Nada fora de revisão**: toda transformação é modelo dbt versionado e testado; todo DDL é arquivo numerado,
   imutável depois de aplicado.
6. **Dado pessoal isolado e governado** (LGPD): schema próprio, leitura por objeto, retenção e anonimização.
7. **Validação contra a origem**: o número novo só substitui o antigo quando bate, ou quando a diferença está medida e
   explicada.

## Público

| Quem | Como usa |
|---|---|
| Time de dados (seis pessoas) | desenvolve no próprio schema de desenvolvimento, opera as DAGs, decide sobre o projeto |
| Áreas de negócio e analistas | painéis do Power BI e planilhas alimentadas pelos marts |
| Produtos internos | o CRM próprio (Zé Spot), a plataforma de atendimento (DescoFlow) e o portal de KPIs (Desco Business) leem e recebem dados |
| Automações | fluxos do n8n (LGPD) e automações de growth, cada uma com papel de leitura próprio |
| Assistente de IA | o Claude consulta o produto por um servidor MCP gerenciado, só leitura e sem dado pessoal |

## Escopo

### Dentro

- Ingestão diária e horária de cerca de vinte sistemas: CRM próprio, plataforma de atendimento, banco transacional
  central (SQL Server), réplicas Postgres de produtos, sistema acadêmico da pós-graduação, ERP, gateway de pagamento,
  lojas de aplicativo, plataformas de mídia paga, redes sociais, busca orgânica, GA4, Google Sheets e séries do Banco
  Central.
- Transformação em camadas (staging, intermediate, marts) com dbt, testes de dados e linhagem.
- Entregas para fora (reverse ETL): o CRM, o Google Sheets, o Slack e o ERP.
- Manutenção automática: frescor, expurgo, deriva da conta contra a arquitetura, custo e LGPD.
- Monitoramento sintético do produto (pagamento, checkout, contas, landing pages e blog).
- Modelos de machine learning servidos como tabelas do produto (score de lead e nota de renovação).
- A migração da conta Snowflake legada para a conta nova.

### Fora, por decisão

- **Uma unidade de negócio** permaneceu na conta legada.
- **Snowflake Tasks e Dynamic Tables**: guardam lógica no banco, fora de PR.
- **Notebook em produção**: análise, sim; carga, não.
- **Planilha no meio do pipeline**: planilha é ponta (destino) ou origem declarada, nunca etapa intermediária.
- **Escrita em banco de produção**: nem para marca d'água.
- **Ferramentas SaaS de CRM e analytics de produto anteriores**: entram só como histórico congelado.

## Requisitos não funcionais

| Requisito | Como o projeto atende |
|---|---|
| Frescor | as cargas rodam de madrugada; o dbt espera cada carga do dia e, em dia normal, termina antes das 04:05 (horário de Brasília) |
| Integridade da carga | a marca d'água só avança quando a contagem carregada bate com a contagem que a origem informou, com tolerância zero |
| Idempotência | janela de carga definida pelo intervalo lógico da execução, nunca pelo relógio; reprocessar não duplica |
| Custo | teto de consumo mensal e seis warehouses X-Small com cota; a `maintain_platform` compara o consumo com a cota |
| Governança | `architecture.yml` como fonte única; gate no CI e comparação diária com a conta |
| Privacidade | schema `PII` separado, leitura por objeto, varredura semanal de anonimização e anonimização sob demanda |
| Disponibilidade das entregas | deploy automático que não reinicia o orquestrador durante a janela das cargas e entregas |
| Auditabilidade | todo DDL numerado e imutável; registro de cada carga, de cada dbt e de cada anonimização em tabelas de operação |
