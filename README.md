# Architecture Decision Records

Registro das decisões de arquitetura do projeto. ADRs são **imutáveis**: uma decisão que muda não
é editada, é substituída por um novo ADR que referencia o anterior.

Use [`template.md`](template.md) para criar novos.

| # | Decisão | Status |
|---|---|---|
| [0001](0001-timescaledb-como-storage-primario.md) | TimescaleDB como storage primário | Aceito |
| [0002](0002-kubernetes-cronjob-como-orquestrador.md) | Kubernetes CronJob como orquestrador da coleta | Aceito |
| [0003](0003-arquitetura-hot-cold-com-parquet.md) | Arquitetura hot/cold com Parquet como camada fria | Proposto |
| 0004 | Fonte de dados de mercado | ⏳ Pendente da [Spike 001](../spikes/001-fonte-dados-intraday.md) |

## O que merece um ADR

Decisões **difíceis de reverter**: escolha de banco, formato de storage, fronteira entre módulos,
protocolo de comunicação, estratégia de deploy.

## O que não merece

Escolha de biblioteca de formatação, nome de variável, estrutura de pasta interna. Isso é padrão
de código e mora no [`CLAUDE.md`](../../CLAUDE.md).


## Diagrama feito manualmente
 - https://drive.google.com/file/d/1GNCZloeEbftE5DkBbpCfFwsFF7n-csUV/view?usp=sharing