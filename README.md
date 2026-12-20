# Plug and Consume — Braço B (Time Agents2AI)

Repositório público do **Braço B** do benchmark Plug and Consume: a mesma iniciativa construída pela equipe de agentes especializados da Agents2AI, para comparar resultados com o Braço A.

> **Benchmark:** Braço A = baseline, saída do prompt-mestre por um LLM generalista. Braço B = time Agents2AI (agentes especializados). Os dois são avaliados pelo mesmo scorecard (fatos corretos, pipeline que roda, cobertura de escopo, arquitetura Control × Data Plane, docs/ADRs, tempo até algo utilizável, qualidade comercial).

## O que é

Mini plataforma de dados "plug-and-consume": pipeline determinístico guiado por manifesto, Control Plane de IA para descobrir e plugar APIs novas, e uma interface de negócio que pergunta em português e devolve SQL auditável.

- **Objetivo primário:** portfólio e geração de leads (build in public).
- **Monetização:** acesso antecipado / versão adaptada pela Agents2AI, de forma sutil e sem preço fixo nas peças públicas.

## Estado

**Fase 0 — fundação:** repositório, prompt-mestre v2 e fatos verificados das APIs. As próximas fases (design, catálogo de issues, build) vêm em seguida.

## Estrutura

- `docs/prompts/PROMPT-MESTRE.md` — especificação-mestre (v2)
- `docs/fatos.md` — fonte viva dos fatos verificados das APIs (data + método)

## Braço A (baseline, intocável)

- `agents2ai-plug-and-consume` (público)
- `agents2ai-plug-and-consume-private` (privado)
