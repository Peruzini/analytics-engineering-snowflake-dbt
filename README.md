# Analytics Engineering — Snowflake + dbt

**Portfólio técnico de Analytics Engineering:** dados sintéticos, dbt, testes SQL, Snowflake como integração final e DuckDB para execução local sem créditos.

> **Status MVP-04D (19/10/2026):** projeto de e-commerce com 12 meses de dados sintéticos, 7 marts e PBIP versionado. Em 13/10, o responsável informou que a validação local completa terminou verde, **sem publicar o log verificável no Git**. O Power BI Desktop detectou uma incompatibilidade de PBIR (`sortDefinition`) corrigida no [commit 7734f16](https://github.com/Peruzini/analytics-engineering-snowflake-dbt/commit/7734f16fd3f1412cfcaf374ebce425823f42d3ca); **a reabertura e o round-trip ainda não foram confirmados**. O baseline anterior do Snowflake teve 88 testes PASS, mas não certifica a fixture atual.

## Case de portfólio — E-commerce Analytics

### Vitrine interativa — 4 dashboards HTML

[![Receita e performance — dashboard HTML](labs/ecommerce-analytics/gallery/executiva.png)](https://peruzini.github.io/analytics-engineering-snowflake-dbt/labs/ecommerce-analytics/)

**[Abrir os quatro dashboards interativos ↗](https://peruzini.github.io/analytics-engineering-snowflake-dbt/labs/ecommerce-analytics/)** · [Galeria de capturas](labs/ecommerce-analytics/README.md) · [Código da aplicação HTML](labs/ecommerce-analytics/index.html)

A vitrine HTML UX-04A reaproveita os CSVs versionados e o motor analítico do laboratório. São 14 gráficos, filtros contextuais e exportações CSV/PNG. É uma implementação independente do PBIP, não uma nova homologação do Power BI Desktop. Para experimentar localmente, execute \`python -m http.server 8081 --bind 127.0.0.1\` na raiz e abra \`http://127.0.0.1:8081/labs/ecommerce-analytics/\`.



**Dados sintéticos → engenharia de dados testável → narrativa visual para tomada de decisão.**

| Pedidos | Receita sintética | DAX | Dashboards |
| ---: | ---: | ---: | ---: |
| **4.200** | **R$ 2.699.981,55** | **39 medidas** | **4 páginas / 50 visuais** |

**Comece aqui:** [Estudo de caso](docs/PORTFOLIO_CASE_STUDY.md) · [Projeto PBIP editável](powerbi/EcommerceAnalytics.pbip) · [Gates de validação e evidências](docs/MVP04D_RELEASE.md) · [Auditoria estática](docs/MVP04D_AUDITORIA_ESTATICA.md) · [DAX](powerbi/dax/CATALOGO.md).

**Status: pré-release.** A execução local foi informada como verde, ainda sem evidência publicada. O round-trip visual do Power BI Desktop e as capturas reais continuam pendentes.

## Problema de negócio

Uma operação de e-commerce recebe dados de clientes, produtos, campanhas, pedidos, itens e pagamentos. Antes de calcular receita, margem, ticket médio, recompra ou aquisição, é necessário padronizar chaves, estados, datas e valores e garantir integridade referencial.

O MVP-01 entregou staging; o **MVP-02** acrescentou 2 modelos intermediate e 7 modelos analíticos. O **MVP-03** acrescenta controle incremental, histórico de clientes, testes SQL e execução Snowflake manual, preservando a regra de receita de pedidos concluídos.

## Arquitetura

```text
Synthetic CSV data (versioned seeds)
             |
             v
dbt seed -> Snowflake target_schema_raw
             |
             v
dbt staging -> Snowflake target_schema_staging
             |
             v
2 intermediate models (target_schema_intermediate)
             |
             v
7 dimensions, facts and marts (target_schema_analytics)
             |
             v
MVP-03: MERGE incremental + customer snapshot + SQL reconciliation
             |
             v
Optional manual Snowflake integration (no automatic run)
             |
             v
MVP-04: Power BI on analytics marts
```

O padrão `target_schema_<custom_schema>` é o comportamento padrão de schema customizado do dbt. Não há necessidade de credenciais para gerar dados sintéticos nem para validar sintaxe localmente.

## Evidências dos MVPs 01–03

- **6 fontes CSV sintéticas** e gerador determinístico com Python (stdlib).
- **6 modelos staging, 2 intermediate e 7 modelos analíticos**, usando `source()`, `ref()`, contratos, grãos explícitos e status preservados.
- **Testes dbt** para unicidade, obrigatoriedade, integridade referencial e domínios, além de **6 testes SQL singulares** para conciliação de métricas.
- **Testes Python** para integridade dos CSVs, reprodutibilidade e reconciliação matemática offline de receita entre dia, cliente e canal.
- **MVP-03:** MERGE incremental de `fct_orders`, snapshot SCD2 de clientes e workflow manual `dbt seed/run/snapshot/test` (executado manualmente com PASS no baseline).
- **Validação no PC** com Python, YAML, `dbt parse` offline e execução SQL completa no DuckDB (pendente de PASS no Windows).
- Documentação de arquitetura, dicionário de dados e decisões técnicas.

## Como executar no seu PC (Git Bash)

```bash
git clone https://github.com/Peruzini/analytics-engineering-snowflake-dbt.git
cd analytics-engineering-snowflake-dbt
python -m venv .venv
source .venv/Scripts/activate
python -m pip install -r requirements.txt
python scripts/local_ci.py --quick
python scripts/local_ci.py --full
```

O modo `--full` executa dbt com DuckDB local temporário (seed, run, incremental, snapshot, test), faz parse de Snowflake offline com placeholders **e valida a paridade dos 7 CSVs contra o mesmo banco DuckDB**, sem duplicar o pipeline. **Sem consumo de Actions hospedado nem consultas Snowflake.** O resultado verificável fica em `.local-evidence/latest.json`. Para preparar evidência revisável no Git, após commitar o código: `python scripts/local_ci.py --full --publish`.

**Execução GitHub Actions:** ambos workflows agora são somente manuais e usam runner Windows self-hosted `ae-local`, que ainda precisa ser registrado neste repositório. A execução direta via Git Bash dispensa esse runner. O Snowflake real permanece uma validação excepcional, confirmada, com créditos.

Veja [política de execução local](docs/LOCAL_EXECUTION_POLICY.md), [guia Windows](docs/LOCAL_SETUP_WINDOWS.md) e [Snowflake operações](docs/mvp03-operations.md).


## Estrutura

- `seeds/` — dados sintéticos controlados;
- `scripts/` — geração determinística;
- `models/staging/` — 6 modelos staging;
- `models/intermediate/` — agregações financeiras por pedido e regra de receita;
- `models/marts/` — 2 dimensões, 2 fatos e 3 marts analíticos, com `fct_orders` incremental;
- `models/staging/_sources.yml` — definições das seis fontes;
- `models/staging/_models.yml` — testes e documentação;
- `snapshots/` — snapshot SCD2 de clientes;
- `tests/dbt/` — seis testes SQL (cinco conciliações e atribuição de canal);
- `tests/` — testes Python de qualidade e reprodução;
- `docs/` — arquitetura, contratos, linhagem e decisões;
- `.github/workflows/ci.yml` — execução somente manual em runner próprio;
- `.github/workflows/snowflake-integration.yml` — integração Snowflake futura em runner próprio; baseline anterior já teve integração real PASS.

## MVP-04 — Power BI desenvolvido no Git

**Dados MVP-04A atualizados:** 4.200 pedidos, 8.400 itens, 420 clientes, 40 produtos e 365 dias de 2025-10 a 2026-09. Receita sintética reconciliada na geração: R$ 2.699.981,55. [Cenário, regras e gates](docs/MVP04A_DATASET.md).

O projeto editável está em [powerbi/EcommerceAnalytics.pbip](powerbi/EcommerceAnalytics.pbip), com formato PBIR, 4 páginas, **50 visuais**, modelo tabular, **39 medidas DAX** e 7 CSVs sintéticos versionados. A sequência reproduz o [Fleet Analytics](https://github.com/Peruzini/bi-analytics-portfolio/tree/main/powerbi/fleet): **preparar tudo no Git, validar dados/código e só depois abrir no Power BI Desktop**.

O **MVP-04B** acrescentou canal no grão do pedido e medidas de MoM, receita/dia, cancelamento, descontos e recompra. A página **Canais e Pedidos** agora filtra períodos. [Análise e evidências](docs/MVP04B_ANALISE.md). Os relatórios leem os CSVs públicos do próprio repositório por Power Query M; não precisam do Snowflake. A paridade com dbt atual é parte de `python scripts/local_ci.py --full` (gate `duckdb-powerbi-parity`); ainda falta executar esse gate e validar o round-trip no Desktop.

**MVP-04C:** experiência visual padronizada para leitura executiva, quatro histórias e comparação por categoria. [UX e storytelling](docs/MVP04C_UX_STORYTELLING.md).

Auditoria histórica (dataset anterior): [AUDITORIA_MVP04_2026-10-12](docs/AUDITORIA_MVP04_2026-10-12.md).

Detalhes: [MVP04_POWERBI](docs/MVP04_POWERBI.md) · [Catálogo DAX](powerbi/dax/CATALOGO.md) · [Projeto PBIP](powerbi/README.md).

## Próximos marcos

1. **Revalidar a nova fixture no Windows:** `LOCAL_FULL_PASS` e paridade CSV↔dbt para o **novo dataset**; preservar a [integração real apenas do baseline anterior](docs/SNOWFLAKE_INTEGRATION_BASELINE_2026-10-12.md).
2. **MVP-04D:** [executar gates de aceite](docs/MVP04D_RELEASE.md), conferir paridade CSV↔dbt, depois fazer round-trip no Desktop e anexar capturas reais ao [case](docs/PORTFOLIO_CASE_STUDY.md).

Importante: o orçamento de campanhas é **planejado**, não gasto real. Não há base suficiente para calcular ROAS, CAC ou margem.

Dados e marcas são fictícios. Este repositório não inclui informações de clientes ou empregadores.
