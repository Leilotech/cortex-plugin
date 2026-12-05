---
description: "Editais, matrículas, avaliações e fotos de um processo, leilão ou lote, com download."
argument-hint: "<alvo>"
disable-model-invocation: true
---

<!-- Gerado do comando pronto documentos do app Cortex. Uma versão nova do plugin substitui este arquivo; mudanças feitas aqui se perdem. -->

Rode o comando pronto **Documentos** (`documentos`) do Cortex com as ferramentas do servidor MCP `cortex` (no Claude Code, `mcp__cortex__*`), do app Cortex neste computador. Se nenhuma ferramenta do `cortex` aparecer, diga ao usuário para abrir o app Cortex e conectar a plataforma, e pare.

O que veio depois do comando: $ARGUMENTS

Leia como:

- `{alvo}` (Processo, leilão ou lote), obrigatório: Por exemplo: leilão #412, lote 12 do leilão 412 ou o número do processo.

Se faltar um argumento obrigatório, pergunte antes de começar.

## Pedido

Liste os documentos de {alvo} (document_search com exatamente um entre process_id, auction_id ou lot_id): editais, matrículas, avaliações, fotos e documentos gerados, com nome, tipo, data e link. Se eu pedir um arquivo, baixe com document_download e diga onde ficou; para entregar a alguém, use drive_save.
