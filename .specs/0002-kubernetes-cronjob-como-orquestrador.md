# ADR 0002 — Kubernetes CronJob como orquestrador da coleta

- **Status:** Aceito
- **Data:** 2026-07-25
- **Contexto relacionado:** [Spec 001](../specs/001-coleta-intraday-b3.md)

## Contexto

A coleta precisa rodar de forma recorrente, sem intervenção manual, apenas em horário de pregão,
e precisa ser observável (saber se a última execução funcionou).

Além do requisito funcional, existe um requisito de aprendizado explícito: Kubernetes é uma das
três frentes de estudo do projeto, e é a tecnologia que estou usando profissionalmente em
contexto de OSS/BSS. Praticar aqui tem retorno direto.

## Decisão

Usar **Kubernetes CronJob** como mecanismo de agendamento e execução da coleta, com o cluster
local em **kind** para desenvolvimento.

## Alternativas consideradas

| Alternativa | Por que não foi escolhida |
|---|---|
| `cron` do sistema operacional | Mais simples e suficiente funcionalmente, mas anula uma das três frentes de estudo do projeto |
| Celery Beat | Já domino (usei no Minsait) — pouco aprendizado novo, e traz broker + worker para um problema que é batch agendado, não fila de tarefas |
| Airflow / Dagster | Ferramenta certa para DAGs com dependências entre tarefas. Aqui há um único passo recorrente: complexidade sem retorno neste estágio |
| Argo Workflows | Interessante e roda em K8s, mas adiciona uma abstração em cima do que eu quero justamente aprender na base primeiro |

## Consequências

### Positivas

- Exercita diretamente CronJob, Job, ConfigMap, Secret, requests/limits e o ciclo de
  reconciliação — o conteúdo que estou estudando.
- `concurrencyPolicy` e `backoffLimit` forçam o enfrentamento de perguntas reais: o que fazer
  quando a execução anterior não terminou, quantas vezes retentar.
- O mesmo manifest roda em kind local e em qualquer cluster real, sem reescrita.

### Negativas / custos aceitos

- Overhead evidente para o tamanho do problema. Aceito conscientemente: o overhead **é** o
  objeto de estudo.
- O agendamento em `schedule` é UTC por padrão — fonte clássica de erro com pregão em horário
  de Brasília. Precisa de atenção explícita e teste.
- CronJob não sabe o que é dia útil nem feriado da B3. A lógica de "hoje tem pregão?" terá que
  viver na aplicação, não no agendador.

### Reversibilidade

Alta. O coletor é um processo que roda e termina, sem acoplamento com o agendador. Trocar para
`cron`, Celery Beat ou Airflow depois significa trocar quem invoca o comando — não reescrever o
coletor.
