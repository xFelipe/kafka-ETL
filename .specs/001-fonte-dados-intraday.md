# Spike 001 — Fonte de dados intraday para ações da B3

- **Status:** Concluída (2026-07-26)
- **Time-box:** 4 horas (2 sessões de 2h). Ao esgotar, decide-se com o que houver.
- **Bloqueia:** [Spec 001](../specs/001-coleta-intraday-b3.md)

---

## Pergunta a responder

Como caracterizar brapi.dev (sandbox) e yfinance como duas fontes de candles intraday da B3
usadas **em paralelo, deliberadamente** — cada uma populando sua própria tabela, sem
reconciliação entre elas — incluindo o padrão de divergência observado entre as duas para o
mesmo ticker e a mesma janela de tempo?

> Decisão já tomada (2026-07-25): as duas fontes serão usadas, cobrindo os mesmos tickers
> (sobrepostas). Esta spike não escolhe entre elas — caracteriza cada uma e observa como
> divergem, para embasar o ADR 0004.

## Por que isso é uma spike, e não uma tarefa

A resposta muda a granularidade do MVP inteiro, e agora também o desenho dos dois adaptadores
(schema de cada resposta, autenticação, rate limit) e a futura política de reconciliação entre
as fontes (adiada por ora, mas que precisa ser informada pelo padrão de divergência real, não
por suposição). Escrever os dois coletores antes de saber isso é construir sobre suposições não
verificadas — e é exatamente o tipo de retrabalho que o processo existe para evitar.

## Fontes a caracterizar

Decisão já tomada: usar as duas fontes, não escolher uma. B3 (arquivos oficiais) e provedores
pagos foram considerados e ficam fora de escopo por ora — candidatos a uma spike futura, só se
as duas fontes atuais se mostrarem insuficientes.

| Fonte | Tipo | O que verificar |
|---|---|---|
| brapi.dev (sandbox) | API brasileira | Granularidade mínima, rate limit, autenticação, se o ambiente sandbox retorna dado real ou mockado |
| yfinance | Biblioteca (Yahoo) | Cobertura de tickers `.SA` em intraday, profundidade histórica, comportamento de erro (retorna vazio silenciosamente ou levanta exceção?) |

## Critérios de avaliação

Para cada candidato, registrar:

1. **Granularidade mínima** disponível (1 min? 5 min? só diário?)
2. **Profundidade histórica** — retroage quanto tempo?
3. **Cobertura** — quantos tickers da B3 estão disponíveis?
4. **Rate limit** — requisições por minuto/dia, e quantos tickers isso permite cobrir
5. **Custo** — gratuito, free tier com teto, ou pago
6. **Confiabilidade aparente** — dado tem furos? Feriado/leilão aparecem como o quê?
7. **Termos de uso** — o uso pretendido é permitido?
8. **Padrão de divergência entre as duas fontes** — para o mesmo ticker e mesma janela: os
   preços batem? Há atraso de uma fonte em relação à outra? Alguma reporta valor ajustado por
   proventos/split e a outra não?
9. **Convenção de ticker da fonte** — formato exato do código aceito (ex: sufixo `.SA` no
   yfinance) — necessário para o adaptador normalizar antes de publicar no Kafka.

## Método

1. Escolher **um único ticker** conhecido e líquido para todos os testes.
2. Para cada fonte, fazer uma requisição de uma janela intraday de um dia de pregão recente,
   para o mesmo ticker e a mesma janela de tempo.
3. Inspecionar a resposta crua de cada fonte: campos, timezone, tipo numérico, presença de
   furos, formato do ticker.
4. **Diffar as duas respostas** candle a candle, na janela coletada: mesmo timestamp, mesmo
   preço? Registrar qualquer divergência encontrada (valor, atraso, candle ausente numa das
   fontes).
5. Preencher a tabela de resultados abaixo.

> Não escreva abstração, camada nem classe nesta spike. Script solto e descartável.
> O código da spike **não vai para o projeto** — só as conclusões vão.

## Resultados

Método executado com ticker **PETR4** / **PETR4.SA**, janela de pregão de sexta-feira
**2026-07-24** (10:00–17:00 horário de São Paulo), granularidade de 1 minuto, via script
descartável (`uv run`, não versionado — ver conclusão do método).

| Fonte | Granularidade | Histórico | Rate limit | Custo | Formato do ticker | Observações |
|---|---|---|---|---|---|---|
| brapi.dev (sandbox) | 1 min (confirmado; API também aceita 2m/5m/15m/30m/60m/90m/1h/1d/5d/1wk/1mo/3mo) | `range=5d` retornou 4 pregões completos (1605 candles) sem token; `range=1d` retornou vazio no dia da spike (efeito colateral de "hoje" ser domingo, não testado em dia de pregão); profundidade máxima não determinada dentro do timebox | Header `ratelimit-limit: 20`, `retry-after: 60` → **20 requisições/min sem token**. Aceita múltiplos tickers em uma única chamada (`/quote/PETR4,VALE3,ITUB4`), contrariando a suposição registrada no backlog de que exigiria 1 chamada por ticker | Gratuito sem token, **mas cobertura restrita a uma allowlist pequena**: PETR4, VALE3, ITUB4, MGLU3 funcionaram sem token; BBAS3, AZUL4, TASA4, CVCB3 retornaram `MISSING_TOKEN` mesmo sendo tickers líquidos e válidos. Cobrir os ~450 tickers do MVP quase certamente exige token/plano pago (não testado — sem token cadastrado) | Sem sufixo (`PETR4`) | Dado parece coerente com movimento real de mercado (não claramente mockado), mas **defasado ~16 min** (ver divergência abaixo). `regularMarketTime` do endpoint de cotação simples mostrou horário de pregão mesmo consultado num domingo — indício de que esse campo específico não reflete "agora" com rigor |
| yfinance | 1 min (confirmado) | Erro explícito do Yahoo ao pedir dado de 30 dias atrás: *"1m data not available (...) must be within the last 30 days"*. Pedido de 8 dias atrás funcionou (412 candles) | Sem rate limit formal documentado nas ~20 chamadas feitas na spike; é scraping de endpoint não oficial do Yahoo, sujeito a bloqueio de IP sem aviso prévio. Suporta lote nativo de múltiplos tickers numa chamada só | Gratuito, sem token | `.SA` (`PETR4.SA`) | **Erro silencioso**: ticker inválido/sem dado não levanta exceção — retorna `DataFrame` vazio (`df.empty == True`), só loga warning no console. Adaptador precisa checar `.empty`, não `try/except`. Em lote com 8 tickers reais, `AZUL4.SA` voltou 404 "Quote not found" — cobertura não é garantida a 100%, especialmente após eventos corporativos (Azul passou por reestruturação societária) |

### Divergência observada (mesmo ticker, mesma janela)

Comparando os **mesmos timestamps** nas duas fontes (394 minutos em comum, de 402 candles no
brapi.dev e 410 no yfinance nessa janela):

| Timestamp | Close brapi.dev | Close yfinance | Diferença | Hipótese |
|---|---|---|---|---|
| 10:19 | 42.33 | 42.49 | -0.16 | Atraso sistemático (ver abaixo) |
| 10:24 | 42.35 | 42.42 | -0.07 | Atraso sistemático |
| 10:31 | 42.45 | 42.53 | -0.08 | Atraso sistemático |
| 10:35 | 42.50 | 42.67 | -0.17 | Atraso sistemático |
| 10:38 | 42.42 | 42.72 | -0.30 | Atraso sistemático |

Diferença média (mesmo timestamp, sem ajuste): ~R$ 0,065, com picos acima de R$ 0,30 — grande
demais para ser só ruído de arredondamento ou execução em corretoras diferentes.

**Achado principal:** ao deslocar a série do brapi.dev em **-16 minutos** (comparar
`brapi[t]` com `yfinance[t - 16min]`), o erro médio cai de ~R$ 0,065 para **~R$ 0,008** — uma
ordem de grandeza menor. Testado shift de -20 a +20 min; -16 é o mínimo claro e isolado (vizinhos
-15 e -17 já sobem para ~R$ 0,016 e ~R$ 0,019). Ou seja: **a divergência não é ruído de preço, é
atraso temporal do brapi.dev** — o timestamp que ele publica para um candle reflete o preço que o
yfinance já mostrava ~16 minutos antes. Isso é consistente com um "delayed quote" típico de fonte
gratuita (o padrão de mercado costuma ser 15 min; 16 aqui é o mínimo empírico, não confirmado como
constante exata pela documentação da brapi.dev).

Não foi possível observar diferença de ajuste por proventos/split no período (não houve evento
corporativo na janela testada) — fica em aberto para uma spike futura, se a política de
reconciliação for retomada.

## Conclusão

- **As duas fontes são viáveis para coleta recorrente?** brapi.dev (sandbox): **Sim, com
  ressalva** — funciona bem tecnicamente (1 min, upsert-friendly, lote), mas sem token a
  cobertura de tickers é pequena demais para o universo do MVP (~450 tickers); provavelmente
  exige assinatura paga para escalar. / yfinance: **Sim** — cobertura ampla nos tickers testados,
  sem custo, mas é scraping não oficial (sem SLA, sem rate limit conhecido e documentado, risco de
  bloqueio sem aviso) e cobertura não é garantida a 100% (falha observada em `AZUL4.SA`).
- **Granularidade viável para o MVP, por fonte:** 1 minuto nas duas — RF/RNF da Spec 001 seguem
  viáveis como estão nesse quesito.
- **Universo de tickers viável dado o rate limit, por fonte:** brapi.dev sem token: só a
  allowlist pequena observada (4 de 8 tickers testados) — **insuficiente para os ~450 tickers do
  MVP sem token pago**, que não foi testado nesta spike. yfinance: sem trava de rate limit
  observada e com chamada em lote nativa, parece viável para o universo completo, mas cobertura
  individual de cada ticker não é garantida (ver `AZUL4.SA`).
- **Padrão de divergência observado:** brapi.dev está sistematicamente ~16 min atrasado em
  relação ao yfinance para o mesmo ticker/janela; não é erro de preço, é defasagem temporal. Isso
  é o insumo principal para uma futura política de reconciliação (ver `.specs/backlog.md`): as
  duas fontes não devem ser tratadas como "deveriam bater" — divergem por desenho, não por bug.
- **A Spec 001 permanece válida como está?** (x) Precisa de ajuste — dois pontos a refletir na
  Spec 001 antes do plan: (1) cobertura do brapi.dev sem token não sustenta o universo de ~450
  tickers do RF01 — decisão de usar token pago ou reduzir escopo do brapi.dev precisa ir para o
  ADR 0004; (2) o atraso de ~16 min do brapi.dev é uma característica da fonte, não uma falha —
  vale documentar explicitamente para quem consultar a tabela dela no futuro, para não estranhar
  o "preço errado".

## Próximo passo após concluir

Registrar a caracterização das duas fontes e a decisão de mantê-las sem reconciliação como
**ADR 0004 — Fonte de dados de mercado**, ajustar a Spec 001 se necessário (tabelas separadas,
dois adaptadores), e só então iniciar a fase de plan.
