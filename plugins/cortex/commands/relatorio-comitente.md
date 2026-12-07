---
description: "Leilões, vendas e cobranças de um comitente no período, com totais por mês."
argument-hint: "<comitente> [periodo]"
disable-model-invocation: true
---

<!-- Gerado do comando pronto relatorio_comitente do app Cortex. Uma versão nova do plugin substitui este arquivo; mudanças feitas aqui se perdem. -->

Rode o comando pronto **Relatório do comitente** (`relatorio_comitente`) do Cortex com as ferramentas do servidor MCP `cortex` (no Claude Code, `mcp__cortex__*`): o app Cortex neste computador ou o conector remoto da plataforma, o que estiver conectado. Se nenhuma ferramenta do `cortex` aparecer, diga ao usuário para abrir o app Cortex e conectar a plataforma, ou para adicionar o conector remoto, e pare.

O que veio depois do comando: $ARGUMENTS

Leia como:

- `{comitente}` (Comitente), obrigatório: Nome ou id do comitente.
- `{periodo}` (Período), opcional: Período do relatório; sem ele, este ano.

Se faltar um argumento obrigatório, pergunte antes de começar.

## Com o app Cortex

Quando a ferramenta `cortex_status` do servidor `cortex` aparece, o Cortex é o app neste computador:

Monte o relatório do comitente {comitente} no período {periodo}. Ache o comitente com consignor_search e consignor_get. Traga os leilões dele, as vendas (sale_search com consignor_id), as cobranças (charge_search com consignor_id) e os totais por mês com analytics_views e analytics_query, agrupando por comitente. Cite ids e links. Ofereça a planilha (dataset_export) e salvá-la no Drive (drive_save).

Sem o argumento `{periodo}`, use "deste ano" no lugar dele.

## Pelo conector remoto

Sem a ferramenta `cortex_status`, o Cortex é o conector remoto da plataforma:

Monte o relatório do comitente {comitente} no período {periodo}. Ache o comitente com consignor_search e consignor_get. Traga os leilões dele, as vendas (sale_search com consignor_id), as cobranças (charge_search com consignor_id) e os totais por mês com analytics_views e analytics_query, agrupando por comitente. Cite ids e links. Ofereça a planilha (dataset_export), que volta como um link de 1 hora.

Sem o argumento `{periodo}`, use "deste ano" no lugar dele.
