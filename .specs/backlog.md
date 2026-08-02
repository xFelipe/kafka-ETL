# Backlog — pendências e decisões adiadas

Lista viva (sem numeração, ao contrário de ADR/spec). Serve como índice rápido de coisas que
precisam ser feitas ou que foram conscientemente adiadas — o contexto completo de cada decisão
mora no ADR/spec de origem, aqui fica só o resumo e o gatilho de revisão.

## Bloqueantes

*(nenhum no momento)*

## Adiado conscientemente

- **Kafka: 1 broker (RF 1) agora → RF 3 quando houver recurso disponível.**
  Motivo do adiamento: cluster kind local não comporta confortavelmente 3 brokers agora; RF 1
  não exercita tolerância a falha do Kafka, mas é reversível (RF é mudável depois, ao contrário
  do número de partições).
  Gatilho de revisão: ambiente ganhar mais capacidade (troca de máquina, cluster remoto, etc).

- **Schema do evento Kafka em JSON/Pydantic agora → considerar Avro + Schema Registry depois.**
  Motivo do adiamento: Avro + Schema Registry adiciona infra nova (mais um serviço no k8s) e
  outro conceito de aprendizado (regras de compatibilidade); não é dependência do primeiro fluxo.
  Gatilho de revisão: aparecer dor real de evolução de schema entre producer e consumer.

- **Dedupe do consumer de alerta via guarda simples (TTL) → solução mais robusta se necessário.**
  Motivo do adiamento: duplicata ocasional de alerta é custo aceito (efeito colateral é só uma
  notificação repetida, não corrupção de dado).
  Gatilho de revisão: o mesmo padrão de dedupe for necessário em outro consumer, ou a guarda com
  TTL se mostrar insuficiente na prática.

## Pesquisa / estudo

- **Orientação a objetos aplicada a processo de ETL.**
  Como padrões de OOP (Strategy, Template Method, etc.) se aplicam a modelar extract/transform/
  load. Caso concreto já em andamento: os adaptadores `BrapiAdapter` e `YFinanceAdapter`,
  duas implementações intercambiáveis da mesma interface `FonteDadosIntraday` (Protocol),
  injetadas no caso de uso do coletor sem que ele conheça a biblioteca concreta de cada uma.
  Exemplos concretos a investigar:
  - Contrato de erro comum entre adaptadores de fontes diferentes — exceção de domínio própria
    (ex: `FonteIndisponivel`) vs. valor de retorno vazio, e como isso afeta quem consome a
    interface sem precisar saber qual adaptador está por trás.
  - Chamada em lote vs. por ticker — atualizado pela Spike 001: as duas fontes aceitam lote
    nativo (`yfinance` com lista de tickers, brapi.dev com `/quote/PETR4,VALE3,ITUB4`), ao
    contrário do que se supunha aqui antes da spike. Ainda vale estudar como cada adaptador decide
    o tamanho do lote internamente sem vazar detalhe de uma fonte na assinatura pensada pra outra.

- **Novo item, origem Spike 001 (2026-07-26):** brapi.dev sem token só libera uma allowlist
  pequena de tickers (4 de 8 testados; blue-chips como PETR4/VALE3/ITUB4 passam, BBAS3/AZUL4/
  TASA4/CVCB3 pedem token). Cobrir os ~450 tickers do MVP provavelmente exige plano pago — decisão
  fica para o ADR 0004.

- **Novo item, origem Spike 001 (2026-07-26):** brapi.dev está sistematicamente ~16 min atrasado
  em relação ao yfinance para o mesmo ticker/janela (não é ruído de preço, é defasagem temporal).
  Vira insumo direto para a política de reconciliação, se/quando ela for retomada — ver conclusão
  da [Spike 001](001-fonte-dados-intraday.md).
