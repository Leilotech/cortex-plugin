---
description: "Lotes de um loteamento criados ou completados a partir de planilha, documento ou página, com aprovação."
argument-hint: "<loteamento> [origem]"
disable-model-invocation: true
---

<!-- Gerado do comando pronto lotear do app Cortex. Uma versão nova do plugin substitui este arquivo; mudanças feitas aqui se perdem. -->

Rode o comando pronto **Lotear** (`lotear`) do Cortex com as ferramentas do servidor MCP `cortex` (no Claude Code, `mcp__cortex__*`), do app Cortex neste computador. Se nenhuma ferramenta do `cortex` aparecer, diga ao usuário para abrir o app Cortex e conectar a plataforma, e pare.

O que veio depois do comando: $ARGUMENTS

Leia como:

- `{loteamento}` (Loteamento), obrigatório: Id do loteamento.
- `{origem}` (Origem), opcional: De onde tirar os lotes; sem ela, a página aberta no navegador.

Se faltar um argumento obrigatório, pergunte antes de começar.

Este comando altera dados na plataforma: cada gravação pede a aprovação do usuário na janela do Cortex.

## Pedido

Monte os lotes do loteamento {loteamento} a partir de {origem}. Veja o loteamento com lotting_get (situação e o que falta) e o formulário de lote com lotting_lot_get. Leia a origem (browser_current_page, ou o arquivo). Salve em grupos de até 50 com lotting_lots_save: modo complementar para só preencher o que falta, atualizar para substituir. Eu aprovo a tabela na janela do Cortex. Fotos não vão por aqui.

Sem o argumento `{origem}`, use "a página aberta no navegador" no lugar dele.
