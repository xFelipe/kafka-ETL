# b3-pipeline

Pipeline de coleta, armazenamento e análise de dados intraday de ações da **B3**.

Projeto de estudos com foco equilibrado em três frentes:

- **Infra:** Kubernetes (CronJob, ConfigMap, StatefulSet, observabilidade)
- **Dados:** ETL em Python, TimescaleDB, particionamento, retenção hot/cold
- **Análise:** consultas sobre séries temporais, agregações, visualização

## Status

🚧 **Fase de validação.** Nenhum código de produção escrito ainda — o próximo passo é a
[spike de validação da fonte de dados](docs/spikes/001-fonte-dados-intraday.md), que é o
risco que pode derrubar a spec atual.

## Stack pretendida

| Camada | Tecnologia |
|---|---|
| Coleta | Python 3.12+ |
| Storage quente | PostgreSQL + TimescaleDB |
| Storage frio (futuro) | Parquet |
| Orquestração | Kubernetes (CronJob) |
| Dev local | kind |

## Documentação

Este projeto segue **Spec-Driven Development**: nada é implementado antes de existir uma spec,
e nenhuma decisão de arquitetura é tomada sem um ADR.

```
docs/
├── specs/     # o QUE construir e POR QUÊ (sem "como")
├── adr/       # decisões de arquitetura, com contexto e consequências
└── spikes/    # investigações time-boxed para reduzir incerteza
```

Comece por:

1. [`CLAUDE.md`](CLAUDE.md) — a constituição do projeto (regras que valem sempre)
2. [`docs/specs/001-coleta-intraday-b3.md`](docs/specs/001-coleta-intraday-b3.md) — spec do MVP
3. [`docs/adr/`](docs/adr/) — decisões já tomadas

## Fluxo de trabalho

```
spec → spike (se houver incerteza) → adr → plan → implement → verify
```

## Setup local

> A ser preenchido após a spike de validação. Não escreva setup para uma stack que ainda
> pode mudar.
