# Spec 001 — Coleta intraday de ações da B3

- **Status:** Rascunho (bloqueada pela spike 001)
- **Autor:** Felipe Gomes Duarte
- **Depende de:** [Spike 001 — fonte de dados intraday](../spikes/001-fonte-dados-intraday.md)

---

## 1. Contexto

Não existe hoje, neste projeto, nenhuma base histórica de preços de ações da B3 em granularidade
fina. Sem essa base, qualquer análise de série temporal fica limitada a consultar APIs sob demanda
— o que impede backtests, agregações próprias e estudo de retenção de dados.

Este é também um projeto de estudos: a coleta recorrente é o caso de uso que justifica exercitar
CronJob no Kubernetes, modelagem de série temporal e políticas de retenção em um cenário real.

## 2. Problema

Preciso de uma base local, confiável e continuamente atualizada de candles intraday de ações da
B3, consultável via SQL, que cresça sem intervenção manual e sem degradar com o tempo.

## 3. Escopo

### Dentro do escopo

- Coleta recorrente de candles intraday (granularidade de 1 minuto, ou a menor disponível na
  fonte escolhida) para um conjunto configurável de tickers da B3.
- Persistência idempotente em TimescaleDB.
- Consulta dos dados via SQL, com pelo menos uma agregação derivada (ex: candle de 1 hora a
  partir do de 1 minuto).
- Execução automatizada em Kubernetes, sem passo manual.
- Observabilidade mínima: é possível responder "a última coleta funcionou?" sem ler log cru.

### Fora do escopo

| Item | Vai para |
|---|---|
| Indicadores macro (Selic, IPCA, câmbio) | Spec futura |
| Mercados globais, cripto | Spec futura |
| Camada fria em Parquet + FDW | Spec futura (decisão já registrada no ADR 0003) |
| Modelos de ML / previsão | Spec futura |
| Dashboard / frontend | Spec futura |
| Dados tick-by-tick (negócio a negócio) | Fora do projeto |

## 4. Requisitos

### Funcionais

- **RF01** — O conjunto de tickers coletados é configurável sem alterar código.
- **RF02** — A coleta roda automaticamente em intervalos definidos, apenas em dias e horários
  de pregão.
- **RF03** — Reexecutar a coleta para uma janela já coletada não gera duplicidade.
- **RF04** — Uma janela que falhou é identificável e reprocessável.
- **RF05** — Os dados são consultáveis por ticker e por intervalo de tempo.

### Não funcionais

- **RNF01** — Timestamps armazenados em UTC.
- **RNF02** — Preços armazenados com precisão decimal exata (sem ponto flutuante).
- **RNF03** — O crescimento da base não degrada consultas recentes: particionamento por tempo
  desde o início.
- **RNF04** — Existe política de retenção definida (o que fica em 1 min, o que é agregado,
  o que é descartado ou arquivado).
- **RNF05** — O processo de coleta encerra de forma graciosa ao receber `SIGTERM`.

## 5. Suposições e riscos

| # | Risco / suposição | Impacto | Mitigação |
|---|---|---|---|
| R1 | **Fonte de dado intraday gratuita e confiável para B3 pode não existir.** | Alto — invalida a granularidade da spec | Spike 001, antes de qualquer código |
| R2 | A fonte pode impor rate limit que inviabilize cobrir muitos tickers por minuto | Médio | Spike 001 mede; se necessário, reduzir universo de tickers |
| R3 | Dados intraday podem chegar com atraso ou sofrer correção posterior | Médio | Upsert por chave natural já cobre correção |

> **Se R1 se confirmar negativo**, o fallback é reduzir o MVP para granularidade diária
> (fonte abundante e gratuita). O restante da arquitetura permanece válido — só muda o volume.

## 6. Volume estimado

| Cenário | Linhas/dia | Linhas/ano | Storage/ano (Postgres) |
|---|---|---|---|
| Intraday 1 min, ~450 tickers | ~175 mil | ~44 milhões | ~5–8 GB |
| Fallback diário | ~450 | ~112 mil | poucos MB |

Ambos estão folgadamente dentro dos limites do PostgreSQL. O particionamento existe por razões
de manutenção e performance de consulta, não por limite de espaço.

## 7. Critérios de aceite

- [ ] A coleta roda sozinha por 5 dias úteis consecutivos sem intervenção manual.
- [ ] Reexecutar a coleta de um dia já coletado mantém a contagem de registros idêntica.
- [ ] Existe uma consulta SQL que retorna candles de 1 hora derivados dos de 1 minuto.
- [ ] É possível verificar o resultado da última execução sem inspecionar log bruto.
- [ ] Existe política de retenção aplicada e documentada.

## 8. Métrica de sucesso do estudo

Ao final, devo conseguir explicar sem consultar material: como um CronJob se comporta quando a
execução anterior não terminou, por que particionar uma hypertable por tempo, e o que quebra em
um ETL que não é idempotente.
