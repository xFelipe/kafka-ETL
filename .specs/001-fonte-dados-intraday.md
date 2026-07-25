# Spike 001 — Fonte de dados intraday para ações da B3

- **Status:** Aberta
- **Time-box:** 4 horas (2 sessões de 2h). Ao esgotar, decide-se com o que houver.
- **Bloqueia:** [Spec 001](../specs/001-coleta-intraday-b3.md)

---

## Pergunta a responder

Existe uma fonte de dados intraday (candles de 1 minuto ou similar) de ações da B3 que seja
gratuita ou de custo aceitável, confiável e com rate limit compatível com coleta recorrente?

## Por que isso é uma spike, e não uma tarefa

A resposta muda a granularidade do MVP inteiro. Escrever o coletor antes de saber isso é
construir sobre uma suposição não verificada — e é exatamente o tipo de retrabalho que o
processo existe para evitar.

## Candidatos a investigar

| Fonte | Tipo | O que verificar |
|---|---|---|
| brapi.dev | API brasileira | Granularidade mínima, free tier, rate limit |
| yfinance | Biblioteca (Yahoo) | Se cobre tickers `.SA` em intraday e por quanto tempo retroage |
| B3 (arquivos oficiais) | Download de arquivo | Se há arquivo intraday ou só o COTAHIST diário |
| Provedores pagos | API comercial | Custo mensal mínimo, só para ter uma referência de preço |

> Não pare no primeiro que funcionar. Comparar dois ou três dá base para o ADR.

## Critérios de avaliação

Para cada candidato, registrar:

1. **Granularidade mínima** disponível (1 min? 5 min? só diário?)
2. **Profundidade histórica** — retroage quanto tempo?
3. **Cobertura** — quantos tickers da B3 estão disponíveis?
4. **Rate limit** — requisições por minuto/dia, e quantos tickers isso permite cobrir
5. **Custo** — gratuito, free tier com teto, ou pago
6. **Confiabilidade aparente** — dado tem furos? Feriado/leilão aparecem como o quê?
7. **Termos de uso** — o uso pretendido é permitido?

## Método

1. Escolher **um único ticker** conhecido e líquido para todos os testes.
2. Para cada candidato, fazer uma requisição de uma janela intraday de um dia de pregão recente.
3. Inspecionar a resposta crua: campos, timezone, tipo numérico, presença de furos.
4. Preencher a tabela de resultados abaixo.

> Não escreva abstração, camada nem classe nesta spike. Script solto e descartável.
> O código da spike **não vai para o projeto** — só as conclusões vão.

## Resultados

*(preencher durante a execução)*

| Fonte | Granularidade | Histórico | Rate limit | Custo | Veredito |
|---|---|---|---|---|---|
| | | | | | |

## Conclusão

*(preencher ao final)*

- **Fonte escolhida:**
- **Granularidade viável para o MVP:**
- **Universo de tickers viável dado o rate limit:**
- **A Spec 001 permanece válida como está?** ( ) Sim ( ) Precisa de ajuste ( ) Precisa do fallback diário

## Próximo passo após concluir

Registrar a escolha como **ADR 0004 — Fonte de dados de mercado**, ajustar a Spec 001 se
necessário, e só então iniciar a fase de plan.
