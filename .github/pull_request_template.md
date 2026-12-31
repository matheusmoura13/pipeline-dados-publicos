<!--
  Template de Pull Request.
  O GitHub preenche a descrição de todo PR novo com este texto.
  Os comentários como este não aparecem no PR publicado. Preencha as seções. Seção que não se aplica: escreva "n/a".
-->

## O que muda

<!-- 1 a 3 frases: o que este PR faz e por quê. Ex.: "Adiciona a ingestão do IPCA via API SGS (série 433) para permitir o cálculo de preço real na gold." -->

Fecha #<!-- número da issue. Ex.: Fecha #12 (ao fazer o merge, a issue é fechada sozinha) -->

## Camada afetada

<!-- Marque com x as que este PR toca -->
- [ ] Ingestão / bronze (`ingestion/`, `sql/`)
- [ ] Silver (`dbt_combustiveis/models/staging/`)
- [ ] Gold (`dbt_combustiveis/models/marts/`)
- [ ] Orquestração / CI (`.github/workflows/`, Job do Databricks)
- [ ] Dashboard (Power BI)
- [ ] Documentação (`docs/`, README)

## Como testar

<!-- Passo a passo para o revisor rodar na máquina dele. Ex.:
1. `git checkout feat/ingestao-ipca`
2. `uv sync`
3. `python -m ingestion.run --desde 2026-09`
4. Conferir no Volume: `/Volumes/workspace/bronze/raw/bcb/ipca/`
-->

1.

## Resultado

<!-- Print, trecho de log ou contagem de linhas que mostra que funcionou. Ex.: "bronze.anp_precos: 1.204.331 linhas antes e depois da 2ª execução". -->

## Checklist do autor

- [ ] Rodei localmente e funcionou
- [ ] `ruff check` e `pytest` passam
- [ ] `dbt build` passa nos models alterados (se mexeu no dbt)
- [ ] Nenhum token, senha ou `profiles.yml` no diff
- [ ] README ou `docs/` atualizados, se mudou o jeito de rodar
- [ ] Decisão importante registrada em `docs/decisoes/` (ADR), se houve

## Pontos de atenção para o revisor

<!-- Onde você tem dúvida ou quer opinião. Ex.: "Não sei se o retry com 3 tentativas é suficiente." -->
