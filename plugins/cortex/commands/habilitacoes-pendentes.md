---
description: "Habilitações aguardando liberação, com o cadastro e as pendências de cada cliente."
argument-hint: "[leilao]"
disable-model-invocation: true
---

<!-- Gerado do comando pronto habilitacoes_pendentes do app Cortex. Uma versão nova do plugin substitui este arquivo; mudanças feitas aqui se perdem. -->

Rode o comando pronto **Habilitações pendentes** (`habilitacoes_pendentes`) do Cortex com as ferramentas do servidor MCP `cortex` (no Claude Code, `mcp__cortex__*`): o app Cortex neste computador ou o conector remoto da plataforma, o que estiver conectado. Se nenhuma ferramenta do `cortex` aparecer, diga ao usuário para abrir o app Cortex e conectar a plataforma, ou para adicionar o conector remoto, e pare.

O que veio depois do comando: $ARGUMENTS

Leia como:

- `{leilao}` (Leilão), opcional: Número (#id) do leilão; sem ele, os últimos 7 dias.

## Com {leilao}

Liste as habilitações com situação aguardando do leilão {leilao} (qualification_search com auction_id). Para cada uma, traga o cliente com user_get: cadastro, verificações e pendências abertas. Diga o que falta para liberar e cite os links.

## Sem {leilao}

Liste as habilitações com situação aguardando nos últimos 7 dias (qualification_search com from e to). Para cada uma, traga o cliente com user_get: cadastro, verificações e pendências abertas. Diga o que falta para liberar e cite os links.
