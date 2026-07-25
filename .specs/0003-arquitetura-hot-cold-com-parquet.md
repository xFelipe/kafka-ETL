# ADR 0003 — Arquitetura hot/cold com Parquet como camada fria

- **Status:** Proposto (implementação adiada para depois do MVP)
- **Data:** 2026-07-25
- **Contexto relacionado:** [ADR 0001](0001-timescaledb-como-storage-primario.md), [Spec 001](../specs/001-coleta-intraday-b3.md)

## Contexto

O TimescaleDB atende bem o dado recente e as consultas vivas (ADR 0001). Conforme o histórico
cresce, dois usos divergem:

- **Quente:** candles recentes, consultados pontualmente, servidos a API/dashboard, sujeitos a
  correção pela fonte.
- **Frio:** histórico antigo, imutável, consultado em varredura ampla (backtest, agregação de
  anos, treino de modelo).

Manter o histórico inteiro em granularidade de 1 minuto no banco quente infla índice e custo de
manutenção sem ganho de consulta — o dado antigo raramente é consultado no grão de minuto.

Registro esta decisão agora, ainda não implementada, para que o schema do MVP não crie obstáculos
a ela (particionamento por tempo desde o início, chave natural estável).

## Decisão

Adotar arquitetura em duas camadas: **TimescaleDB para o dado quente** e **Parquet particionado
por data para o dado frio**, com a transição feita por um job de arquivamento periódico.

Para consulta unificada, expor a camada fria ao PostgreSQL via **Foreign Data Wrapper**
(`parquet_fdw` ou `duckdb_fdw`), anexada como partição estrangeira da mesma tabela lógica — de
modo que uma consulta por intervalo de datas atinja a camada correta por partition pruning, sem
`UNION ALL` na aplicação.

## Alternativas consideradas

| Alternativa | Por que não foi escolhida |
|---|---|
| Manter tudo no TimescaleDB, só com compressão | Simples e provavelmente suficiente no volume real deste projeto — mas elimina a oportunidade de estudar arquitetura em camadas, que é objetivo declarado |
| Descartar o dado antigo por retenção | Barato, mas destrói a base histórica que justifica o projeto |
| Parquet acessado só por fora (DuckDB/Polars no notebook) | Mais simples, e é o fallback caso o FDW se mostre problemático. Perde a consulta unificada por SQL |
| `pg_parquet` para consulta | Serve para exportar/importar via `COPY`, não é motor de consulta sobre o arquivo — não atende consulta unificada |

## Consequências

### Positivas

- Storage frio de custo muito baixo e altamente comprimido.
- Formato aberto e portátil: integra direto com Spark, DuckDB, Polars e Athena.
- Consulta unificada por SQL: a aplicação não precisa saber onde o dado mora.
- Exercita hot/cold, particionamento e FDW — três conceitos de arquitetura de dados de peso real.

### Negativas / custos aceitos

- **Não é possível criar índice em foreign table** (`cannot create index on foreign table`) — é
  limitação do core do PostgreSQL, não da extensão. A performance na camada fria vem das
  estatísticas min/max de row group do Parquet, o que exige que os arquivos estejam particionados
  e ordenados por data para haver pruning eficaz.
- Lookup pontual no dado frio é lento por natureza. Se surgir esse caso de uso, a saída é
  materializar o recorte em tabela normal e indexá-la.
- Dado frio é efetivamente imutável: corrigir um candle antigo exige reescrever o arquivo.
- Uma peça a mais para operar (job de arquivamento, bucket/PVC, extensão no banco).

### Reversibilidade

Média. O caminho quente → frio é fácil e sem perda. O caminho de volta (frio → quente) é apenas
uma carga de dados. A parte com maior custo de reversão é a decisão de FDW: se ela se mostrar
frágil, o fallback é consultar o Parquet por fora, sem alterar o formato dos dados.

## Pré-condições para implementar

1. MVP da Spec 001 em operação estável.
2. Existir volume histórico que justifique a separação (não faz sentido arquivar 3 meses de dados).
3. Spec própria escrita para o job de arquivamento.
