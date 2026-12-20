# Fatos verificados das APIs — Plug and Consume (fonte viva)

> Este arquivo é a **fonte viva** dos fatos sobre as APIs do projeto. O `PROMPT-MESTRE.md` aponta para cá em vez de congelar os fatos no corpo do prompt. Cada linha tem **data de verificação** e **como foi verificada**. Antes de usar qualquer fato, confira a data; se estiver desatualizado, re-verifique e atualize esta tabela (não extrapole a partir de um snapshot antigo).

## Snapshot atual

| Fonte | Fato verificado | Data da verificação | Como verificar novamente | Status |
|---|---|---|---|---|
| BCB SGS (série 432, Selic) | `/dados/ultimos/5` devolve datas futuras (jan/2027); pedir 2010–2026 retorna HTTP 406 (limite ~10 anos por chamada); datas em `dd/mm/aaaa` | 19/12/2026 | Chamar `https://api.bcb.gov.br/dados/serie/432/dados?formato=json&dataInicial=01/01/2020&dataFinal=31/12/2020` e observar código/intervalo | válido |
| Câmara dos Deputados | OpenAPI 3.0.1 em `/api/v2/api-docs`; envelope `dados` + `links`; paginação via header `Link` | 19/12/2026 | `GET https://dadosabertos.camara.leg.br/api/v2/api-docs` e inspecionar `paths` e headers | válido |
| CISA KEV | Catálogo de vulnerabilidades exploradas, ~2 MB, 1.861 registros (18/12/2026), com ETag/Last-Modified | 19/12/2026 | `GET https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json` e ler ETag/Last-Modified | válido |
| Senado Federal | Aceita data ISO `2026-12-01`; formato antigo `20261201` retorna HTTP 400; avisos de descontinuação em metadados | 19/12/2026 | Chamar o endpoint com as duas formas de data e comparar códigos | válido (caso real de *schema drift*) |
| Portal da Transparência | Exige chave (HTTP 401) | 19/12/2026 | Tentar chamada sem chave e observar 401 | descartado do MVP |
| FMI (API) | Bloqueou (HTTP 403) | 19/12/2026 | Tentar chamada e observar 403 | descartado do MVP |

## Regras de uso

1. **Não extrapole:** use cada fato só no contexto em que foi verificado.
2. **Ao re-verificar**, atualize a data e a coluna "Como verificar novamente" se o método mudou.
3. **API nova entra aqui primeiro:** antes de plugar uma fonte, registre os fatos dela (ponto de entrada, paginação, limites, formato de data, autenticação) com data e método.
4. **Mudança de comportamento = novo fato**, não edição silenciosa do antigo: mantenha o histórico marcando o item como "superado — ver nova linha".