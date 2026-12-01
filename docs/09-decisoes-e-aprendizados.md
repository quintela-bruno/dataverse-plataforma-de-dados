# 09 — Decisões e aprendizados

## Decisões de arquitetura (ADRs resumidos)

| # | Decisão | Alternativa considerada | Por quê |
|---|---|---|---|
| 1 | **Reconstruir o núcleo, não migrar o warehouse** | levantar e mover as views e tasks | o desenho legado (regra dentro de views, grão implícito, DDL fora de PR) não atendia aos objetivos; mover levaria o desenho junto |
| 2 | **Snowflake, conta nova, edição Standard** | Redshift com zero-ETL | a decisão mudou de lado duas vezes. O zero-ETL replicaria os bancos do CRM sem pipeline, mas o processo de escrita em segundo plano não deixa o Redshift Serverless pausar: com o CRM escrevendo o dia todo, a conta ficaria numa faixa larga e não testada. O auto-suspend do Snowflake funciona igual, como quer que o dado chegue. Ficou registrado o que reabriria a decisão |
| 3 | **dbt para toda transformação; zero Snowflake Tasks e Dynamic Tables** | migrar as 893 tasks | tasks e Dynamic Tables guardam lógica no DDL do banco, fora de PR |
| 4 | **Transacional direto no Snowflake**, sem lake separado no S3 | lake em S3 com Iceberg e catálogo no Glue | medido: 155 GB custam o mesmo no Snowflake e no S3 Standard; a economia seria desprezível, contra uma camada e um catálogo a mais para operar |
| 5 | **O LAKE em Iceberg v3 com catálogo do Snowflake** (revisão de outubro) | tabela nativa | formato aberto sem catálogo externo: outro motor lê sem cópia |
| 6 | **Airflow no EKS do time** | ECS Fargate (chegou a rodar), MWAA | rede para os bancos e Vault já existiam no EKS; no ECS, cada banco pediria nova rota e nova credencial |
| 7 | **O Airflow extrai, não o banco** (exceto no CRM próprio) | cada banco exporta para o S3 | o desenho anterior dependia de o dono de cada banco instalar views e extensão; com credencial só de leitura isso não acontece, e o SQL Server nem tem a extensão |
| 8 | **Marca d'água no Snowflake, não na origem** | tabela de controle no banco de origem | o usuário de leitura é somente leitura; escrever num banco de produção para controlar carga analítica pediria uma conexão ao primário |
| 9 | **JSON dentro de CSV** no export do CRM | CSV com colunas posicionais | a extensão não exporta Parquet; lista posicional entre dois repositórios é frágil |
| 10 | **Staging como tabela incremental por chave** | view sobre o bruto | um achado de revisão: o expurgo do bruto apagaria registros que não mudavam havia 30 dias de dimensões reconstruídas a partir dele |
| 11 | **Três camadas com papel exclusivo** | duas ou cinco | cada pergunta tem um único lugar onde a resposta pode estar: "de onde vem" (staging), "como é calculado" (intermediate), "por que o painel mostra isso" (mart, só projeção) |
| 12 | **A unidade de negócio é coluna e tag**, nunca banco, schema ou pasta | um schema por unidade | evita duplicar regra; desacoplar uma unidade vira seleção por tag |
| 13 | **`dbt build`, não `run` + `test`** | rodar e testar separado | com o build, nada a jusante começa se o teste do modelo falha; separado, o mart fica com dado quebrado por minutos |
| 14 | **Incremental reprocessa 7 dias** (30 em vendas) | só ontem | origem que corrige dado retroativo é a regra; olhar só ontem congela o erro |
| 15 | **`LEFT JOIN` com a dimensão de canal, mais um teste de 5%** | `INNER JOIN` | dimensão incompleta apagaria tráfego em silêncio |
| 16 | **Alerta fora do warehouse** | task no Snowflake chamando webhook | um monitor dentro do warehouse consome crédito e depende do próprio warehouse |
| 17 | **Elementary** | ferramenta SaaS de observabilidade de dados | resultado de testes no próprio warehouse, sem custo de licença |
| 18 | **dbt Core 1.x, Apache 2.0** | a distribuição Fusion | licença ELv2 e recursos atrás de login; nenhuma peça depende de conta em fornecedor |
| 19 | **Deploy por branch `deploy` lido pelo ArgoCD** | Sync e Restart manuais | imagem nova não mudava manifesto, então o ArgoCD não via o que aplicar; tag imutável no branch muda o manifesto e dispara os hooks |
| 20 | **Uma DAG por sistema** | uma DAG por horário ou destino | horário e destino viram tarefas; menos DAGs para operar |

## Trade-offs aceitos

- **`dbt test` contra dado real roda na fila de merge**, não na PR: na PR o job conta como pulado, e a fila de merge é
  o portão que barra a mudança.
- **Monitores de recurso só avisam:** preferiu-se estourar a cota a derrubar o produto de madrugada.
- **O pouso não tem versionamento:** o Snowflake e a origem já são a cópia; reprocessar depois de sete dias exige
  reabrir a janela na origem.

## Problemas de engenharia resolvidos

| Problema | Solução | Resultado |
|---|---|---|
| Detectar fonte que parou de mandar dados mesmo com a task concluindo | marca d'água só avança com contagem igual à da origem; frescor que separa "parado" de "rodando vazio" | parada vira alerta no dia |
| Regras de negócio em views de quatro a sete saltos | três camadas com gates de regra, grão e projeção | a métrica é calculada num lugar só e testada |
| Isolar cada tentativa de carga no pouso | pasta própria por tentativa, montada e conferida por uma função; gate que acha toda escrita no S3 | nova tentativa nunca lê partes de outra |
| Exportação pesada disputando recursos com o scheduler | exportação em pod próprio, probes com folga, prioridade para o COPY | o scheduler fica dedicado a agendar |
| CI do dbt chegando a 44% do compute da conta com o crescimento do projeto | seleção pelo último build verde de produção e `--defer` | builds de 2 a 4,7 minutos num warehouse X-Small |
| Trazer o histórico do levantamento para o monorepo sem dado pessoal | mascaramento em todos os commits antes do merge e gate contra a volta | histórico preservado, sem dado pessoal |
| Exclusão de dados pessoais por pedido, sem esperar a varredura semanal | DAG sob demanda acionada pelo n8n, com a regra de retenção num lugar só | o ticket é respondido na hora, e a segunda-feira segue como segunda checagem |
| Atribuir o custo da conta AWS a cada projeto | tags padronizadas e rateio em cascata (carga, pool de nós, aplicação, infraestrutura comum) | custo por projeto visível no card diário |

## Lições registradas

O projeto mantém um arquivo de armadilhas técnicas. Algumas, em forma de regra:

1. **`PAYLOAD:campo_inexistente` devolve NULL, não erro.** Modelo escrito contra um schema imaginado passa em tudo.
2. **Gate que passa não prova nada** até alguém tentar enganá-lo: por isso o autoteste com defeito injetado.
3. **Medir a menção em vez da chamada** é armadilha clássica de gate (o `grep` que reprovou o próprio comentário).
4. **Versão pinada tem que existir no índice de pacotes.** Uma versão "2.0" do dbt Core citada no plano não existia.
5. **No Airflow 3, `logical_date` não vem em execução manual**, e várias APIs mudaram de módulo.
6. **O ArgoCD não conhece a janela de carga**: quem protege a madrugada é o script de deploy.
7. **Um `ExternalSecret` sem uma das chaves na Vault não cria o Secret** inteiro.
8. **`COPY GRANTS` tira o grant futuro do objeto novo**, e mover tabela para schema `MANAGED ACCESS` de outro dono
   falha.
9. **Expressão válida no motor de teste local pode ser erro de sintaxe no Snowflake.**
10. **Ingress com mais de uma réplica exige rede entre nós e balanceamento entre zonas**; valide o ingress depois de
    qualquer mudança no cluster.
11. **Projete a carga para o pico antes de mudar um job que lê o banco do CRM.**
12. **A régua de uma migração é a view de origem da conta antiga na mesma hora, chave a chave**, nunca o modelo do
    painel nem um recorte calculado no próprio BI.

## Próximos passos documentados

- `dbt test` contra dado real também na PR.
- Política de expurgo para as fotos inteiras (atendimento, planilhas, relatórios de mídia).
- Releitura do grupo de controle da régua de renovação com a janela de 90 dias fechada.
- Novas fontes (NPS, eventos de produto) pelo CRM próprio.
