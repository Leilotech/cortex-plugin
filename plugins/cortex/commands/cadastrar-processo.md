---
description: "Processo cadastrado a partir da página aberta, de um PDF ou de um texto, com aprovação."
argument-hint: "[origem]"
disable-model-invocation: true
---

<!-- Gerado do comando pronto cadastrar_processo do app Cortex. Uma versão nova do plugin substitui este arquivo; mudanças feitas aqui se perdem. -->

Rode o comando pronto **Cadastrar processo** (`cadastrar_processo`) do Cortex com as ferramentas do servidor MCP `cortex` (no Claude Code, `mcp__cortex__*`), do app Cortex neste computador. Se nenhuma ferramenta do `cortex` aparecer, diga ao usuário para abrir o app Cortex e conectar a plataforma, e pare.

O que veio depois do comando: $ARGUMENTS

Leia como:

- `{origem}` (Origem), opcional: De onde tirar os dados; sem ela, a página aberta no navegador.

Este comando altera dados na plataforma: cada gravação pede a aprovação do usuário na janela do Cortex.

## Pedido

Cadastre um processo a partir de {origem}. Leia a origem (browser_current_page para a página aberta; ou o arquivo ou o texto que eu der). Chame process_form para os ids e os rótulos dos campos adicionais, confira com process_search pelo número se o processo já existe e só então chame process_create com os campos encontrados. Eu aprovo na janela do Cortex. Não invente campos que a origem não traz.

Sem o argumento `{origem}`, use "a página aberta no navegador" no lugar dele.
