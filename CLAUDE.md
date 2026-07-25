# CLAUDE.md — Constituição do projeto b3-pipeline

Regras que valem para **toda** interação neste repositório. Em caso de conflito entre uma
instrução pontual e este documento, este documento vence — e o conflito deve ser apontado.

---

## 1. Propósito do projeto

Pipeline de coleta e análise de dados intraday da B3, construído como **projeto de estudos**.

Consequência prática importante: **aprendizado tem prioridade sobre velocidade de entrega.**
Não sugira atalhos que escondam o funcionamento de uma camada (ex: um SaaS que resolva a
orquestração inteira) quando a camada em questão é justamente o objeto de estudo.

## 2. Processo (Spec-Driven Development)

O fluxo é sempre:

```
spec → spike (se houver incerteza) → adr → plan → implement → verify
```

Regras:

- **Não escreva código de implementação sem uma spec aprovada** em `docs/specs/`.
  Se pedirem código sem spec, pergunte qual spec cobre aquilo ou proponha escrever a spec primeiro.
- **Toda decisão de arquitetura vira um ADR** em `docs/adr/`, usando `docs/adr/template.md`.
  Decisão de arquitetura = escolha difícil de reverter depois (banco, formato de storage,
  fronteira entre módulos, protocolo de comunicação).
- **Incerteza técnica vira spike, não vira palpite.** Se a resposta for "não sei se essa API
  tem free tier", o próximo artefato é uma spike time-boxed, não código.
- Specs descrevem **o quê** e **por quê**. Nunca **como**. O "como" mora no plan e nos ADRs.

## 3. Padrões de código

- Python 3.12+, com type hints em toda função pública.
- Formatação e lint: `ruff`. Type checking: `mypy` em modo estrito nos módulos de domínio.
- Gerenciamento de dependências e ambiente: `uv`.
- Estrutura em camadas, com dependências apontando para dentro:
  - `domain/` — entidades e regras de negócio. **Zero import de I/O, ORM, HTTP ou SDK.**
  - `application/` — casos de uso, orquestração das regras.
  - `infrastructure/` — adaptadores concretos (cliente HTTP, repositório Postgres, etc).
- Toda dependência externa é acessada por uma interface definida na camada de dentro
  (Protocol/ABC), nunca importada diretamente pelo caso de uso.
- Configuração vem de variáveis de ambiente via Pydantic Settings. **Nunca hardcode**
  credencial, host ou URL de API.

## 4. Dados e ETL

- Coleta é **idempotente**: rodar o mesmo job duas vezes para a mesma janela não duplica dado.
  Use upsert com chave natural (`ticker` + `timestamp`).
- Todo timestamp é armazenado em **UTC**, com o timezone explícito no tipo. Conversão para
  `America/Sao_Paulo` acontece só na borda de apresentação.
- Valores monetários **nunca** em `float`. Use `Decimal` no Python e `numeric` no Postgres.
- Falha parcial não invalida o lote inteiro: registre o que falhou, persista o que funcionou,
  e deixe a janela marcada para reprocessamento.
- Todo script de coleta trata `SIGTERM` com shutdown graceful — o Kubernetes vai mandar esse
  sinal, e finalizar no meio de uma transação não é aceitável.

## 5. Testes

- Regra de domínio sem teste unitário não entra.
- Cliente de API externa é testado com resposta gravada (fixture), nunca chamando a rede real
  na suíte de testes.
- Camada de repositório é testada contra um Postgres real (testcontainers), não contra mock —
  o objetivo inclui aprender o comportamento real do banco.

## 6. Infraestrutura

- Todo manifest do Kubernetes é versionado em `k8s/`. Nada de recurso criado à mão via
  `kubectl run` e esquecido.
- Todo Job/CronJob declara `resources.requests` e `resources.limits`. Sem exceção.
- Segredos via `Secret`, nunca via `ConfigMap` nem embutidos na imagem.
- `imagePullPolicy` e tag de imagem explícitas. Nunca `:latest`.

## 7. Como interagir comigo (contexto pessoal)

- Responda em **português do Brasil**.
- Prefiro **incrementos pequenos e verificáveis** a entregas grandes. Se a tarefa tem mais de
  uns 3 passos, quebre e confirme o primeiro antes de seguir.
- Explique o **porquê** de uma escolha técnica, não só o comando a rodar.
- Se eu pedir algo que contraria este documento, **aponte o conflito** antes de executar.
- Não gere blocos gigantes de código de uma vez. Um arquivo ou uma camada por vez.
