---
description: "Praças, lotes, lances, vendas, habilitações e cobranças de um leilão, com links, planilha e cópia no Drive."
argument-hint: "<leilao>"
disable-model-invocation: true
---

<!-- Gerado do comando pronto relatorio_leilao do app Cortex. Uma versão nova do plugin substitui este arquivo; mudanças feitas aqui se perdem. -->

Rode o comando pronto **Relatório do leilão** (`relatorio_leilao`) do Cortex com as ferramentas do servidor MCP `cortex` (no Claude Code, `mcp__cortex__*`): o app Cortex neste computador ou o conector remoto da plataforma, o que estiver conectado. Se nenhuma ferramenta do `cortex` aparecer, diga ao usuário para abrir o app Cortex e conectar a plataforma, ou para adicionar o conector remoto, e pare.

O que veio depois do comando: $ARGUMENTS

Leia como:

- `{leilao}` (Leilão), obrigatório: Número (#id) ou nome do leilão.

Se faltar um argumento obrigatório, pergunte antes de começar.

## Com o app Cortex

Quando a ferramenta `cortex_status` do servidor `cortex` aparece, o Cortex é o app neste computador:

Monte o relatório do leilão {leilao}. Ache o leilão com auction_get pelo id (com um nome, use auction_search antes). Traga as praças com datas e situação, o comitente e o leiloeiro; os lotes com lot_search (auction_id): total, vendidos e sem lance; os lances por lote com bid_search; as vendas com arrematante e valor com sale_search; as habilitações por situação com qualification_search; e as cobranças por situação com charge_search, se a área abrir. Para totais use analytics_views e analytics_query. Cite o id e o link (links.panel) de cada registro. Acima de 200 linhas, gere a planilha com dataset_export e ofereça salvá-la no Drive com drive_save.

## Pelo conector remoto

Sem a ferramenta `cortex_status`, o Cortex é o conector remoto da plataforma:

Monte o relatório do leilão {leilao}. Ache o leilão com auction_get pelo id (com um nome, use auction_search antes). Traga as praças com datas e situação, o comitente e o leiloeiro; os lotes com lot_search (auction_id): total, vendidos e sem lance; os lances por lote com bid_search; as vendas com arrematante e valor com sale_search; as habilitações por situação com qualification_search; e as cobranças por situação com charge_search, se a área abrir. Para totais use analytics_views e analytics_query. Cite o id e o link (links.panel) de cada registro. Acima de 200 linhas, gere a planilha com dataset_export e entregue o link dela, que vale 1 hora.
