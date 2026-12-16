---
description: "Licitações de um mês de acompanhamento por etapa e resultado, com totais por UF, modalidade e leiloeiro, no Drive."
argument-hint: "[mes]"
disable-model-invocation: true
---

<!-- Gerado do comando pronto relatorio_mensal_licitacoes do app Cortex. Uma versão nova do plugin substitui este arquivo; mudanças feitas aqui se perdem. -->

Rode o comando pronto **Relatório mensal de licitações** (`relatorio_mensal_licitacoes`) do Cortex com as ferramentas do servidor MCP `cortex` (no Claude Code, `mcp__cortex__*`): o app Cortex neste computador ou o conector remoto da plataforma, o que estiver conectado. Se nenhuma ferramenta do `cortex` aparecer, diga ao usuário para abrir o app Cortex e conectar a plataforma, ou para adicionar o conector remoto, e pare.

O que veio depois do comando: $ARGUMENTS

Leia como:

- `{mes}` (Mês), opcional: Mês de acompanhamento (AAAA-MM); sem ele, o mês passado.

## Com o app Cortex

Quando a ferramenta `cortex_status` do servidor `cortex` aparece, o Cortex é o app neste computador:

Monte o relatório mensal de licitações de {mes}, pelo mês de acompanhamento. Liste as licitações desse mês com tender_search (month em AAAA-MM e todas as etapas em stages, inclusive descartada e arquivada; limit 200 e page até pages). Agrupe por etapa e por resultado (result.type), com os totais por UF, por modalidade e por leiloeiro (auctioneers), e traga as licitações com resultado: órgão, UF, resultado, vencedor, id e links.cortex. Abra com tender_get só as que precisarem de detalhe. Entregue o relatório pronto no Drive com drive_save e diga onde ficou.

Sem o argumento `{mes}`, use "o mês passado" no lugar dele.

## Pelo conector remoto

Sem a ferramenta `cortex_status`, o Cortex é o conector remoto da plataforma:

Monte o relatório mensal de licitações de {mes}, pelo mês de acompanhamento. Liste as licitações desse mês com tender_search (month em AAAA-MM e todas as etapas em stages, inclusive descartada e arquivada; limit 200 e page até pages). Agrupe por etapa e por resultado (result.type), com os totais por UF, por modalidade e por leiloeiro (auctioneers), e traga as licitações com resultado: órgão, UF, resultado, vencedor, id e links.cortex. Abra com tender_get só as que precisarem de detalhe. Entregue o relatório pronto nesta conversa, com as ferramentas deste cliente.

Sem o argumento `{mes}`, use "o mês passado" no lugar dele.
