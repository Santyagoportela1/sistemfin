# Painel de Indicadores Econômicos

Painel da linha editorial **Cultura Econômica** com Selic, IPCA, dólar e desemprego, atualizado automaticamente todos os dias com dados do Banco Central do Brasil (SGS), que inclui séries do IBGE.

## Como funciona

1. Todo dia às 19h17 (horário de Brasília), o GitHub Actions roda `scripts/atualizar.py`.
2. O script busca os últimos 10 anos de cada série na API do Banco Central e grava `data/indicadores.json`.
3. A página `index.html`, publicada pelo GitHub Pages, lê esse arquivo e desenha os cartões e os gráficos.

Se a API do Banco Central falhar num dia, o painel mantém os dados anteriores e mostra um aviso.

## Séries

| Indicador | Código SGS | Frequência |
|---|---|---|
| Selic (meta) | 432 | diária |
| IPCA acumulado em 12 meses | 13522 | mensal |
| IPCA mensal | 433 | mensal |
| Dólar PTAX (venda) | 1 | diária |
| Taxa de desocupação (PNAD Contínua) | 24369 | trimestre móvel |

Para incluir outra série, acrescente um item na lista `SERIES` em `scripts/atualizar.py` com o código do [SGS](https://www3.bcb.gov.br/sgspub/).

## Atualizar agora

Aba **Actions** → **Atualizar indicadores** → **Run workflow**.
