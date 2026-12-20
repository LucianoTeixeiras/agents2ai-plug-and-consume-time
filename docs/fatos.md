# Fatos verificados das APIs — Plug and Consume (fonte viva)

> Este arquivo é a **fonte viva** dos fatos sobre as APIs do projeto. O `PROMPT-MESTRE.md` aponta para cá em vez de congelar os fatos no corpo do prompt. Cada linha tem **data de verificação** e **como foi verificada**. Antes de usar qualquer fato, confira a data; se estiver desatualizado, re-verifique e atualize esta tabela (não extrapole a partir de um snapshot antigo).

## Snapshot atual

| Fonte | Fato verificado | Data da verificação | Como verificar novamente | Status |
|---|---|---|---|---|
| BCB SGS (série 432, Selic) | `/dados/ultimos/5` devolve datas futuras (jan/2027); pedir 2010–2026 retorna HTTP 406 (limite ~10 anos por chamada); datas em `dd/mm/aaaa` | 19/12/2026 | Chamar `https://api.bcb.gov.br/dados/serie/432/dados?formato=json&dataInicial=01/01/2020&dataFinal=31/12/2020` e observar código/intervalo | superado — ver linha de 20/12/2026 (caminho correto é `bcdata.sgs.432`) |
| BCB SGS série 432 — caminho e formato (correção) | O código da série no caminho precisa do prefixo `bcdata.sgs.`: `GET https://api.bcb.gov.br/dados/serie/bcdata.sgs.432/dados?formato=json&dataInicial=02/01/2024&dataFinal=08/01/2024` → HTTP 200, corpo `[{"data":"02/01/2024","valor":"11.75"}, ...]` (7 registros, todos os dias do intervalo, inclusive fins de semana). `data` em `dd/mm/aaaa`; `valor` é string decimal com **ponto** (`"11.75"`). O caminho numérico `/dados/serie/432/dados` (e `/dados/serie/432/dados/ultimos/5`) retorna HTTP 404 com corpo `O nome do plugin e invalido!`. Com o caminho `bcdata.sgs.432`, `/dados/ultimos/5` → HTTP 200 com datas futuras (23–27/01/2027); `01/01/2010..31/12/2026` → HTTP 406 ("janela de consulta de, no máximo, 10 anos em séries de periodicidade diária"); `01/01/2017..31/12/2026` (3652 dias) → HTTP 200. | 20/12/2026 | `curl.exe -sS -m 25 "https://api.bcb.gov.br/dados/serie/bcdata.sgs.432/dados?formato=json&dataInicial=02/01/2024&dataFinal=08/01/2024"` e comparar com o caminho numérico `/dados/serie/432/dados` (404) | verificado |
| Câmara dos Deputados | OpenAPI 3.0.1 em `/api/v2/api-docs`; envelope `dados` + `links`; paginação via header `Link` | 19/12/2026 | `GET https://dadosabertos.camara.leg.br/api/v2/api-docs` e inspecionar `paths` e headers | válido |
| CISA KEV | Catálogo de vulnerabilidades exploradas, ~2 MB, 1.861 registros (18/12/2026), com ETag/Last-Modified | 19/12/2026 | `GET https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json` e ler ETag/Last-Modified | válido |
| Senado Federal | Aceita data ISO `2026-12-01`; formato antigo `20261201` retorna HTTP 400; avisos de descontinuação em metadados | 19/12/2026 | Chamar o endpoint com as duas formas de data e comparar códigos | válido (caso real de *schema drift*) |
| Portal da Transparência | Exige chave (HTTP 401) | 19/12/2026 | Tentar chamada sem chave e observar 401 | descartado do MVP |
| FMI (API) | Bloqueou (HTTP 403) | 19/12/2026 | Tentar chamada e observar 403 | descartado do MVP |

## Plataforma — ferramentas e custos (verificados em 20/12/2026)

| Fonte | Fato verificado | Data da verificação | Como verificar novamente | Status |
|---|---|---|---|---|
| dlt `rest_api` (docs oficiais, v1.33.0) | Config: `client` (base_url, auth, headers, paginator) + `resources` + `resource_defaults`; `endpoint` aceita `path`, `method`, `params`, `data_selector`, `paginator`, `incremental`. Paginadores disponíveis: `json_link` (`next_url_path`), `header_link` (`links_next_key`, default "next"), `header_cursor`, `offset`, `page_number`. Modo recomendado de incremental: placeholder `{incremental.start_value}` em `params` + `incremental: {cursor_path, initial_value}`; os modos antigos (`params` com `type: incremental` e `incremental.start_param`) estão DEPRECATED. Paginação só para GET (exceto `JSONResponseCursorPaginator`). | 20/12/2026 | https://dlthub.com/docs/dlt-ecosystem/verified-sources/rest_api/basic (versão 1.33.0) | verificado |
| BigQuery — pricing (Google Cloud) | On-demand: primeiros **1 TiB** de dados consultados por mês são grátis (por conta); acima disso US$ 6,25/TiB. Armazenamento lógico: primeiros **10 GiB** grátis por mês (ativo e de longo prazo). | 20/12/2026 | https://cloud.google.com/bigquery/pricing | verificado |

## Regras de uso

1. **Não extrapole:** use cada fato só no contexto em que foi verificado.
2. **Ao re-verificar**, atualize a data e a coluna "Como verificar novamente" se o método mudou.
3. **API nova entra aqui primeiro:** antes de plugar uma fonte, registre os fatos dela (ponto de entrada, paginação, limites, formato de data, autenticação) com data e método.
4. **Mudança de comportamento = novo fato**, não edição silenciosa do antigo: mantenha o histórico marcando o item como "superado — ver nova linha".