# Plug and Consume — Braço B (Time Agents2AI)

Repositório público do **Braço B** do benchmark Plug and Consume: a mesma iniciativa construída pela equipe de agentes especializados da Agents2AI, para comparar resultados com o Braço A.

> **Benchmark:** Braço A = baseline, saída do prompt-mestre por um LLM generalista. Braço B = time Agents2AI (agentes especializados). Os dois são avaliados pelo mesmo scorecard (fatos corretos, pipeline que roda, cobertura de escopo, arquitetura Control × Data Plane, docs/ADRs, tempo até algo utilizável, qualidade comercial).

## O que é

Mini plataforma de dados "plug-and-consume": pipeline determinístico guiado por manifesto, Control Plane de IA para descobrir e plugar APIs novas, e uma interface de negócio que pergunta em português e devolve SQL auditável.

- **Objetivo primário:** portfólio e geração de leads (build in public).
- **Monetização:** acesso antecipado / versão adaptada pela Agents2AI, de forma sutil e sem preço fixo nas peças públicas.

## Estado

- **Fase 0 - fundação:** repositório, prompt-mestre v2 e fatos verificados das APIs.
- **Fase 1 - design:** System Design & SDD e 9 ADRs (no repositório privado).
- **Fase 2 - catálogo:** 7 épicos, 25 tasks e 88 subtasks (77h) espelhados no Jira PACT (no repositório privado).
- **Fase 3 - construção (primeira rodada, no repositório privado):** Data Plane determinístico (motor `dlt rest_api` por manifesto, BCB SGS 432, DuckDB, dbt, `ops_pipeline_runs`), Control Plane de descoberta com evals offline (Câmara e BCB) e núcleo NLP→SQL com guarda `SELECT` em duas camadas e teto FinOps de 1 GiB. Validação: 127 testes verdes, `dbt build` 3/3, eval offline Câmara 9/9 e BCB 7/7. Decisões D-03, D-05 e D-06; parecer de segurança D-04 e revisão da Fase 3 (aprovada com condições).
- **Próximos passos:** Épicos 3 (GCP/BigQuery/CISA KEV), 4 (ingestão de arquivos) e 6 (drift/demo/lançamento); demo single-operator completa; Fases 4 (comercial) e 5 (scorecard comparativo).

## Estrutura

- `docs/prompts/PROMPT-MESTRE.md` - especificação-mestre (v2)
- `docs/fatos.md` - fonte viva dos fatos verificados das APIs (data + método)
- `README.md` - este resumo público

## Braço A (baseline, intocável)

- `agents2ai-plug-and-consume` (público)
- `agents2ai-plug-and-consume-private` (privado)
