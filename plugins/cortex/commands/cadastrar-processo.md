---
description: "Processo cadastrado a partir da página aberta, de um PDF ou de um texto, com aprovação."
argument-hint: "[origem]"
disable-model-invocation: true
---

<!-- Gerado do comando pronto cadastrar_processo do app Cortex. Uma versão nova do plugin substitui este arquivo; mudanças feitas aqui se perdem. -->

Rode o comando pronto **Cadastrar processo** (`cadastrar_processo`) do Cortex com as ferramentas do servidor MCP `cortex` (no Claude Code, `mcp__cortex__*`): o app Cortex neste computador ou o conector remoto da plataforma, o que estiver conectado. Se nenhuma ferramenta do `cortex` aparecer, diga ao usuário para abrir o app Cortex e conectar a plataforma, ou para adicionar o conector remoto, e pare.

O que veio depois do comando: $ARGUMENTS

Leia como:

- `{origem}` (Origem), opcional: De onde tirar os dados; sem ela, a página aberta no navegador.

Este comando altera dados na plataforma. Com o app Cortex, cada gravação pede a aprovação do usuário na janela do Cortex. Pelo conector remoto, ele só funciona num cliente que mostra o formulário de confirmação do MCP (elicitação), e cada gravação é confirmada nesse formulário; sem ele, as ferramentas que gravam não aparecem: diga isso ao usuário e pare.

## Com o app Cortex

Quando a ferramenta `cortex_status` do servidor `cortex` aparece, o Cortex é o app neste computador:

Cadastre um processo a partir de {origem}. Leia a origem (browser_current_page para a página aberta; ou o arquivo ou o texto que eu der). Chame process_form para os ids e os rótulos dos campos adicionais, confira com process_search pelo número se o processo já existe e só então chame process_create com os campos encontrados. Eu aprovo na janela do Cortex. Não invente campos que a origem não traz.

Sem o argumento `{origem}`, use "a página aberta no navegador" no lugar dele.

## Pelo conector remoto

Sem a ferramenta `cortex_status`, o Cortex é o conector remoto da plataforma:

Cadastre um processo a partir de {origem}. Chame process_form para os ids e os rótulos dos campos adicionais, confira com process_search pelo número se o processo já existe e só então chame process_create com os campos encontrados. Eu confirmo no formulário que aparece na conversa. Não invente campos que a origem não traz.

Sem o argumento `{origem}`, use "o arquivo ou o texto que eu mandar nesta conversa" no lugar dele.
