# ADR 0001 — TimescaleDB como storage primário

- **Status:** Aceito
- **Data:** 2026-07-25
- **Contexto relacionado:** [Spec 001](../specs/001-coleta-intraday-b3.md)

## Contexto

O projeto precisa armazenar candles de ações com granularidade fina, de forma que os dados sejam
consultáveis via SQL, sirvam a uma futura API e permitam agregações derivadas (1 min → 1 h → 1 dia).

Volume projetado: ~44 milhões de linhas/ano no cenário intraday, ~5–8 GB/ano em PostgreSQL sem
otimização. Isso está longe de qualquer limite técnico do PostgreSQL — o desafio real é
manutenção e política de retenção, não capacidade.

Restrição relevante: já tenho domínio de SQL e PostgreSQL. A curva de aprendizado disponível
neste projeto deve ser gasta em Kubernetes e modelagem de séries temporais, não em aprender um
motor de storage novo do zero.

## Decisão

Usar **PostgreSQL com a extensão TimescaleDB** como storage primário ("quente") dos candles,
com hypertable particionada por tempo desde a primeira migration.

## Alternativas consideradas

| Alternativa | Por que não foi escolhida |
|---|---|
| PostgreSQL puro | Funcionaria no volume atual, mas eu perderia de graça continuous aggregates, compressão nativa de série temporal e política de retenção declarativa — que são exatamente os conceitos que quero estudar |
| Parquet como storage principal | Excelente para análise em lote, ruim para o que o MVP precisa: upsert (correção de candle), lookup pontual e servir consulta viva. Fica como camada fria — ver ADR 0003 |
| InfluxDB / ClickHouse | Melhor fit teórico para série temporal pura, mas exigiria aprender query language e operação novas, competindo com o orçamento de aprendizado reservado ao Kubernetes |

## Consequências

### Positivas

- SQL familiar: o esforço vai para modelagem, não para sintaxe.
- Continuous aggregates resolvem o rollup 1 min → 1 h de forma declarativa.
- Upsert nativo permite corrigir candle revisado pela fonte sem reescrever arquivo.
- Compressão nativa reduz o storage de série temporal em ordem de grandeza.
- Retenção declarativa (`drop_chunks`) em vez de script manual de limpeza.

### Negativas / custos aceitos

- Um serviço com estado rodando 24/7 no cluster (StatefulSet + PVC + backup), em vez de apenas
  arquivos em um bucket. É mais coisa para operar — mas operar isso também é parte do estudo.
- Em consultas analíticas de varredura ampla sobre todo o histórico, um formato colunar seria
  mais rápido. Aceito, porque esse caso é endereçado pelo ADR 0003.

### Reversibilidade

Alta. O dado nasce tabular com schema fixo, então exportar para Parquet é praticamente uma linha
(via DuckDB, `pg_parquet` ou `polars`). A decisão não aprisiona os dados — o que reduz o custo de errar aqui.
