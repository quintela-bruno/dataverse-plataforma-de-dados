# 06 — Segurança e privacidade

## Autenticação

| Quem | Como entra |
|---|---|
| Usuários de serviço do Snowflake | par de chaves RSA; a conta não aceita senha; a chave privada fica na Vault e nunca no repositório |
| Pessoas no Snowflake | SSO SAML com o Google Workspace da empresa |
| Pessoas na UI do Airflow | login Google restrito ao domínio da empresa, acessível só pela VPN |
| Sistemas que acionam o Airflow | usuários de serviço da API, criados e mantidos pelo próprio chart a cada sync; cada um com o menor papel que resolve |
| Claude (MCP) | OAuth com PKCE e login individual por SSO; a integração aceita um único papel e bloqueia os papéis administrativos |

Os usuários de serviço da API do Airflow são um bom exemplo do princípio do menor privilégio:

- o usuário do n8n só dispara e lê uma DAG (a anonimização sob demanda);
- o usuário da sessão de agente de IA de uma pessoa do time dispara e acompanha DAGs, com uma regra escrita na spec:
  dispara só a pedido explícito, diz antes a DAG e os parâmetros, e nunca pausa nem cria backfill (o modelo de
  permissões do Airflow não separa essas ações do disparo, então a trava é de processo e está documentada).

## Rede

- No Snowflake, uma *network policy* aceita os usuários de serviço só a partir do IP de saída do cluster EKS.
- A UI e a API do Airflow ficam atrás de um NLB interno, alcançável pela VPN.
- Dentro do cluster, o n8n chama a API do Airflow pelo serviço interno do Kubernetes, sem sair da rede.

## Autorização: RBAC com um escritor por banco

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
  subgraph Escritores["Escritores   "]
    SL["SVC_LOAD (carga)"]
    ST["SVC_TRANSFORM (dbt de produção)"]
    DV["DEV_ANALYTICS (pessoas)"]
    CI["CI_ANALYTICS (CI)"]
  end
  subgraph Bancos["Bancos   "]
    LK[("LAKE")]
    TR[("TRANSFORM")]
    AN[("ANALYTICS: produto")]
    PII[("ANALYTICS.PII")]
    PL[("PLATFORM")]
    ADEV[("ANALYTICS_DEV")]
    ACI[("ANALYTICS_CI")]
  end
  subgraph Leitores["Leitores   "]
    BI["BI_READER"]
    MCP["MCP_READER"]
    DB["DESCO_BUSINESS_READER"]
    GR["GROWTH_READER"]
    N8["N8N_READER"]
  end
  SL -->|escreve| LK
  SL -->|escreve| PL
  ST -->|escreve| TR
  ST -->|escreve| AN
  ST -->|escreve| PII
  DV -->|escreve| ADEV
  CI -->|escreve| ACI
  AN --> BI & MCP & DB
  AN -->|"3 etapas"| GR
  PII -->|"2 views, por objeto"| BI
  PII -->|"2 views, por objeto"| N8
  PL -->|"4 tabelas de operação"| MCP
  PL -->|"registro da anonimização"| N8

    class SL,ST,DV,CI,PII seg
    class LK,TR,AN,PL,ADEV,ACI dados
    class BI,MCP,DB,GR,N8 canal
    style Escritores fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
    style Bancos fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    style Leitores fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
```

| Regra | Como é garantida |
|---|---|
| Um escritor por banco | grants versionados no DDL; testes conferem o DDL contra o `architecture.yml` |
| Todo schema é `MANAGED ACCESS`, com o `DATAVERSE_ADMIN` como dono | o dono do objeto não pode repassar grant; só o dono do schema concede |
| Só um papel cria schema | o `DDL_APPLY`, usado pelo workflow de DDL num environment protegido |
| Leitura por objeto | `object_readers` no `architecture.yml`: o papel lê aquela view e não herda o schema nem os grants futuros |
| Hierarquia | todo papel do projeto sobe para o `ACCOUNTADMIN`; subir para o `SYSADMIN` ampliaria o acesso além do time na conta de origem, e por isso a hierarquia vai direto ao topo |

A anonimização sob demanda usa um papel de leitura dedicado ao n8n, declarado no DDL versionado, que lê três objetos
e mais nada, sem herdar schema nem grants futuros.

## Segredos

| Segredo | Onde mora |
|---|---|
| Conexões do Airflow (bancos, APIs, Snowflake) | HashiCorp Vault, lidas pelo `VaultBackend` |
| Segredos dos pods (chave do dbt, OAuth, senhas dos usuários da API) | Vault, entregues como `ExternalSecret` |
| Webhooks do Slack usados pelo Snowflake | objetos `SECRET` do próprio Snowflake, lidos por integrações de notificação |
| Credencial local de uma pessoa | cofre do sistema operacional (keyring) |
| Token de leitura para alertas do Dependabot | SSM Parameter Store, como `SecureString` |

O `.gitignore` cobre chaves e credenciais, e um gate do CI reprova e-mail de aluno ou CPF em claro em qualquer
modelo, seed ou catálogo.

## Privacidade e LGPD

### Dado pessoal isolado

- **CPF não entra no LAKE:** a carga o remove antes do pouso.
- **O que tem e-mail ou telefone vai para o schema `PII`**, a tabela inteira.
- **O Power BI não lê dado pessoal**, com uma exceção decidida e versionada: duas views do `PII` liberadas por
  objeto, com o e-mail do aluno de contratos corporativos e o responsável comercial do convênio.
- **O Claude não lê dado pessoal.**
- **Identidade:** um "cofre" no intermediate atribui um `person_id` a cada pessoa a partir de e-mail e telefone
  normalizados; os marts fora do `PII` usam o `person_id`.

### Histórico mascarado antes de entrar no repositório

O repositório do levantamento da conta antiga entrou no projeto por *subtree merge*, preservando os commits. Como o
catálogo guarda o texto de objetos de produção, um script aplicou mascaramento de dado pessoal a **todos** os commits
antes do merge (mascarar só o último não bastaria, porque o git guarda o histórico), e um gate impede que uma nova
medição traga endereço em claro. O hash preserva o join e a forma do SQL: a regra continua legível; o endereço, não.

### A regra de retenção

A obrigação legal de guarda decide quem não pode ser anonimizado: alunos com contrato aberto ou encerrado há menos de
cinco anos, e alunos da pós-graduação. A regra mora num lugar só, a dimensão `dim_erasure_retentions` (um hash de
e-mail por linha, com motivo, unidade de negócio e data até quando fica), que a varredura semanal, a DAG sob demanda e o
n8n leem. O pedido retido fica registrado com o motivo e entra no dia em que a retenção vence.

### A varredura semanal

Toda segunda, logo depois do dbt, a `maintain_platform` chama duas procedures:

1. **No LAKE**, como o papel da carga: acha a linha da pessoa pelo e-mail de identidade (inclusive dentro de JSON) ou
   pelo contato do CRM ligado ao e-mail; troca e-mail, telefone e nome por um pseudônimo. Fora da linha da pessoa,
   troca só o e-mail ou o telefone que são dela.
2. **Nos bancos do dbt**, como o papel do dbt (o dono das tabelas; ninguém mais ganhou escrita): a mesma regra, coluna
   a coluna, com o mesmo pseudônimo, para os joins continuarem batendo.

Depois, a retenção de Time Travel de cada tabela tocada vai a zero e volta. O registro (`PLATFORM.OPS.ERASURE_RUNS`)
guarda tabela, caminho e contagens, nunca o valor. Todo pedido não retido volta toda segunda, sem prazo, porque a
origem pode trazer a pessoa de novo.

### A anonimização sob demanda

Construída pelo Bruno, liga a plataforma à automação LGPD em n8n (ver `n8n-lgpd-anonimizacao` neste portfólio).

```mermaid
sequenceDiagram
  autonumber
  box rgb(245,245,244) Automação LGPD
    participant N as n8n (fluxo LGPD)
  end
  box rgb(220,252,231) Airflow
    participant A as API do Airflow
    participant D as maintain_erasure_request
  end
  box rgb(254,243,199) Snowflake
    participant S as Snowflake (N8N_READER)
    participant P as Procedures de anonimização
  end
  box rgb(245,245,244) CRM
    participant Z as Aurora do CRM (leitura)
  end
  N->>N: SHA-256 de lower(trim(e-mail))
  N->>S: retenção pelo hash (com trava de frescor de 48 h)
  S-->>N: retido ou não
  N->>A: token e disparo com o identificador do pedido
  A->>D: execução enfileirada (pool de 1 vaga)
  D->>Z: lê o hash do pedido, mascarado no log
  D->>S: confere a retenção de novo (bind no servidor)
  D->>P: anonimiza LAKE e bancos do dbt, só aquele pedido
  D-->>A: resultado no XCom, sem hash nem e-mail
  N->>A: consulta o estado e lê o resultado
  N->>S: confere o registro da anonimização
```

Escolhas de desenho:

- **Só o identificador do pedido entra nos parâmetros.** Hash e e-mail nunca vão para a configuração da execução, que
  fica gravada no Airflow e aparece na tela. Identificador fora do formato é recusado antes de a execução nascer.
- **Dimensão vazia ou com mais de 48 horas recusa o pedido**, sem anonimizar: a troca não se desfaz, e "sem linha"
  numa tabela velha viraria um falso "pode apagar".
- **Uma anonimização por vez.** A DAG semanal e a sob demanda dividem uma tabela de alvos e um pool de uma vaga.
- **Sem nova tentativa automática.** O n8n redispara quando faz sentido; o resultado traz um motivo
  (`retained`, `request_not_found`, `retention_unavailable`, `erasure_failed`, entre outros).

O fluxo completo do lado do n8n (recepção do ticket, travas, resposta ao atendimento) está documentado em
`n8n-lgpd-anonimizacao`, neste portfólio.

### Próximos passos e escopo

A documentação do projeto registra o escopo da anonimização e a evolução planejada:

- o bruto da conta antiga, com Object Lock, é retenção legal: nenhum modelo o lê;
- enquanto a origem tiver a pessoa, a carga a traz de novo, e a varredura da segunda-feira seguinte a troca outra vez.

## Auditoria

| O quê | Onde |
|---|---|
| Cada carga, cada build do dbt (com o SHA do código) | `PLATFORM.OPS` |
| Cada anonimização, por tabela, sem valor | `PLATFORM.OPS.ERASURE_RUNS` |
| Quem gastou crédito | `QUERY_TAG` em JSON em toda consulta do dbt e do Airflow |
| Mudanças na conta AWS | CloudTrail de eventos de escrita, multirregião, 90 dias |
| Conformidade de recursos | AWS Config: tags obrigatórias, proteção contra exclusão e acesso público no RDS, leitura pública no S3, SSH fechado |
| Quem aplicou DDL | log do environment protegido do GitHub; alerta de login do usuário de DDL |

## Cadeia de suprimentos

- Dependências travadas (`uv.lock`, constraints do dbt); uma única versão de cada action do GitHub em todos os
  workflows, cobrada por teste; Dependabot abrindo as atualizações.
- Amazon Inspector nas imagens e funções expostas da conta (o Airflow fica fora, porque não recebe tráfego da
  internet).
- A distribuição do dbt com licença restritiva não é usada; a pilha inteira é Apache 2.0.

## Ameaças tratadas

| Ameaça | Mitigação |
|---|---|
| Dado pessoal vazando para painel ou assistente de IA | `PII` separado, leitura por objeto, papéis de leitura sem `PII` |
| Mudança de esquema na origem gravando valor na coluna errada | JSON em `PAYLOAD`, sem lista posicional de colunas |
| Carga incompleta não detectada | marca d'água só avança com contagem igual; `ABORT_STATEMENT`; frescor que distingue parado de vazio |
| DDL aplicado à mão, fora de revisão | arquivo numerado e imutável; environment protegido; gate de arquitetura |
| Credencial em código ou chat | Vault, `ExternalSecret`, keyring; gate de dado pessoal; segredos nunca impressos |
| Agente de IA com poder demais | MCP só leitura num papel sem `PII`; usuário de API com regras de uso; sessão sem DDL sem pedido explícito |
| Escrita acidental em produção de origem | a plataforma nunca escreve na origem, e um teste reprova a tentativa |
