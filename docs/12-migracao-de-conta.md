# 12 — Migração de conta e desligamento do legado

A plataforma nasceu ao lado da conta Snowflake antiga e, em dois meses, passou a ter conta própria, arquitetura nova
e o legado desligado para todas as unidades de negócio menos uma, que permaneceu na conta antiga.

## Linha do tempo

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
  A["Setembro de 2026: levantamento do legado medido"] --> B["Setembro de 2026: decisões, construção e primeiras cargas"]
  B --> C["Outubro de 2026: troca para a conta Snowflake nova"]
  C --> D["Dias depois: corte para a arquitetura LAKE, ANALYTICS e PLATFORM"]
  D --> E["Semana seguinte: banco antigo removido da conta nova"]
  E --> F["Na mesma semana: planilhas e relatórios trocam de fonte"]
  F --> G["Ainda em outubro: decisão de desligar o legado até o fim do mês"]
  G --> H["Fim de outubro e início de novembro: desligamento em ondas"]

    class A obs
    class B,D app
    class C destaque
    class E dados
    class F canal
    class G seg
    class H ext
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

## 1. Medir antes de mover

O primeiro passo foi um catálogo da conta antiga, extraído por scripts só de leitura (Snowflake, BigQuery, os três
Airflows, linhagem declarada e consumo de 30 dias). Todo número da plataforma aponta para um arquivo desse catálogo.
Ele mostrou, por exemplo, que três tabelas de ferramentas SaaS que sairiam do ecossistema sustentavam 92% das saídas
afetadas, o que virou a pauta do contrato de origem do CRM próprio.

## 2. A troca de conta (outubro de 2026, numa janela de 90 minutos)

| Passo | Detalhe |
|---|---|
| Pausa | DAGs pausadas pela API do Airflow |
| Cópia | refresh da réplica e cópia das 882 tabelas de estado em cerca de 20 minutos, com o warehouse de carga temporariamente maior |
| Aquecimento | 134 COPY e 134 DELETE para o histórico de carga da conta nova reconhecer os arquivos já lidos |
| Conferência | estrutura com zero diferença; contagem e `HASH_AGG` iguais nas 882 tabelas (cerca de 2 bilhões de linhas de cada lado); zero dependência bloqueante |
| Segredos | troca do segredo e das variáveis do GitHub |
| Airflow | o merge do `values.yaml` com a conta nova; o ArgoCD sincronizou e reiniciou sozinho |
| Validação depois | comparação diária entre as contas verde; carga do CRM sem duplicar o arquivo da madrugada; build completo com o mesmo resultado de testes da conta antiga |

O bucket de pouso também mudou de conta AWS sem cópia: como é pouso de poucos dias, bastou criar o novo, trocar os
escritores um a um, apontar as integrações do Snowflake e deixar o antigo esvaziar sozinho. O registro é o Snowflake,
não o S3.

### O que a troca ensinou

- O primeiro dbt na conta nova reconstrói o staging e o núcleo inteiros: 11 minutos num X-Small. Se o expurgo do bruto
  tiver apagado o que os incrementais guardam, é preciso clonar essas tabelas antes do primeiro build.
- A transferência de posse não leva views nem procedures: a posse delas precisa ser reatribuída explicitamente ao
  papel do dbt para que ele possa recriá-las.
- O histórico de COPY do `ACCOUNT_USAGE` atrasa; o `LOAD_HISTORY` é em tempo real.
- Integração de notificação e segredo do Slack não vêm no bootstrap (o inventário não leva segredo, por desenho).
- O app SAML do SSO muda junto com a conta, porque o endereço leva o nome dela.
- A integração de armazenamento da conta nova traz outro usuário IAM e outro external ID.

## 3. O corte para a arquitetura nova (outubro de 2026, dias depois da troca)

- **Carga:** o bruto passou a pousar no `LAKE`, com o histórico copiado e conferido tabela a tabela. A marca d'água
  atravessou o corte lendo também o nome antigo do objeto e da DAG.
- **O corte rodou duas vezes:** na segunda, trouxe as cargas da manhã que o pipeline anterior ainda tinha gravado no
  lugar antigo e deixou de fora as que as DAGs novas já tinham carregado pela própria marca d'água (copiar duplicaria).
  Depois dele, o LAKE ficou igual ao bruto anterior em 35 tabelas e cerca de 106 milhões de linhas.
- **dbt:** as 121 tabelas do produto nasceram por `CLONE` das anteriores, para o incremental seguir da marca d'água.
- **Primeiro build contra o último antigo,** em linhas por dia: 22 de 27 fatos iguais; as cinco diferenças foram
  explicadas uma a uma (foto legada que terminava antes, dado mais novo, correção de e-mail).
- **Resultado de teste no Elementary:** em vez de uma view por teste reprovado (eram mais de mil objetos desse tipo),
  o resultado de cada teste fica no Elementary, e só o teste crítico grava a falha.
- **Saída do banco antigo (outubro de 2026):** depois de copiar o que só existia lá e conferir que nada escrevia nele desde o
  corte, o banco foi removido, com a janela de `UNDROP` de 24 horas registrada.

## 4. Trocar a fonte das entregas, com conferência

| Entrega | Como trocou |
|---|---|
| Mídia paga | dual-run entre o conector antigo e o dlt; critério de aceite escrito antes: linha do lado antigo com custo, impressão e clique zerados não conta; numa plataforma, tolerância de centavos por dia; o resto, exato, só em dias fora da janela de releitura |
| Planilhas de relatório | o SQL de cada export conferido contra o SQL de dentro de cada task antiga; a diferença explicada (regra corrigida, atribuição nova); escrita de produção e suspensão da task antiga no mesmo dia |
| Realizado e campanhas | conferência das colunas nos dias do ano antes do merge |
| Resumo diário no Slack | refeito sobre um fato do produto, com cards renderizados |
| ERP | modo sombra antes da virada; a primeira madrugada só pela plataforma nova fechou sem erro de retorno |

Em meados de outubro de 2026, a conta antiga não escrevia mais em nenhuma planilha: 61 tasks suspensas.

## 5. A régua da validação

> O que vale como validação é o número **igual ao do modelo antigo**: as views da conta legada que os painéis leem, na
> mesma hora, chave a chave. Não vale comparar a plataforma nova com uma versão anterior dela mesma, nem recortar no
> próprio BI.

- Um script de comparação lê uma referência congelada das métricas da conta antiga e compara com os fatos novos.
- Cada medida fica registrada num documento com data, recorte e explicação da diferença (por exemplo, quando a fonte
  de leads mudou de ferramenta e a definição mudou junto, a diferença é medida semana a semana e o corte é decidido).
- Quando a atribuição nova muda um número, a exportação sai com a conferência coluna a coluna e a diferença medida na
  spec.

## 6. O desligamento em ondas

A decisão, ainda em outubro de 2026: tudo o que não fosse da unidade de negócio que permaneceu sairia da conta antiga
até o fim do mês. O método:

1. **Medir quem ainda lê.** `QUERY_HISTORY` de 30 dias da conta antiga: 405 objetos com leitor recorrente (lidos em
   três dias ou mais, ou pelo Power BI), classificados por frente e por situação (já existe, parcial, troca de fonte,
   falta, fica).
2. **Medir o que ainda roda.** No início do desligamento: 180 tasks no Snowflake e 264 DAGs ativas nos três Airflows
   antigos, peça a peça em CSV.
3. **Sair em ondas,** cada carga depois do seu substituto e com o leitor atendido. No primeiro dia saíram 78 tasks e
   93 DAGs em quatro ondas; nos dias seguintes, mais DAGs de réplica, de ERP e de integrações.
4. **Registrar** cada pausa com horário e motivo, num arquivo versionado.

No início de novembro de 2026 ficavam ligadas na conta antiga só as tasks da unidade que permaneceu lá e as que
servem a todas as unidades.

## 7. Os painéis do Power BI

As views da conta antiga lidas pelos painéis de soluções corporativas (B2B) foram classificadas em caixas, uma a uma,
a partir do que cada painel lia em 30 dias:

| Caixa | Views | O que fazer com os painéis que as leem |
|---|---:|---|
| Congelar | 70 | desligar o refresh; o dado também fica numa foto no `LAKE.LEGACY` e, sem e-mail, num fato do produto |
| Migrar | 38 | repontar para o produto, recortando por parceiro e métrica |
| Depende da unidade que ficou | 15 | só a parte corporativa vem |
| Fora do escopo | 10 | ficam com o dono atual |
| Desligar | 9 | sem leitura em 30 dias |

Para cada família de view antiga, um mapa diz a fonte nova e o recorte (por exemplo, "aula consumida" é a aula
concluída, como na conta antiga; contar vídeo assistido seria mudança de definição e fica registrado no fato, fora da
conta, até a área decidir).

Os dados e tabelas de que esses painéis precisavam para a migração foram entregues pelo Bruno. A migração dos
relatórios em si (inventário, download, repontar dataflows e modelos, comparar medidas) está em
`power-bi-cli-e-migracao`, neste portfólio.

## 8. Ferramentas

| Ferramenta | O que faz |
|---|---|
| Bootstrap gerado | a configuração da conta nova (papéis, warehouses, grants) gerada a partir da antiga |
| Script de migração | a cópia e a conferência por contagem e `HASH_AGG` |
| Comparação contra o legado | referência congelada das métricas antigas contra os fatos novos |
| Catálogo de leitores e de tasks | CSVs versionados com o que ainda roda e quem lê |

Um ponto registrado: a ferramenta de troca de conta foi feita para o desenho anterior ao corte de arquitetura; uma nova
troca de conta pediria adaptá-la, não só mudar parâmetros.
