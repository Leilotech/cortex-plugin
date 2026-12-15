---
description: "Ficha e documentos de um cliente conferidos entre si: o que falta, o que diverge e o que verificar, com as correções e a situação oferecidas para aprovação."
argument-hint: "<cliente>"
disable-model-invocation: true
---

<!-- Gerado do comando pronto analisar_cadastro do app Cortex. Uma versão nova do plugin substitui este arquivo; mudanças feitas aqui se perdem. -->

Rode o comando pronto **Analisar cadastro** (`analisar_cadastro`) do Cortex com as ferramentas do servidor MCP `cortex` (no Claude Code, `mcp__cortex__*`): o app Cortex neste computador ou o conector remoto da plataforma, o que estiver conectado. Se nenhuma ferramenta do `cortex` aparecer, diga ao usuário para abrir o app Cortex e conectar a plataforma, ou para adicionar o conector remoto, e pare.

O que veio depois do comando: $ARGUMENTS

Leia como:

- `{cliente}` (Cliente), obrigatório: CPF, CNPJ, e-mail, telefone, nome ou id.

Se faltar um argumento obrigatório, pergunte antes de começar.

## Com o app Cortex

Quando a ferramenta `cortex_status` do servidor `cortex` aparece, o Cortex é o app neste computador:

Analise o cadastro do cliente {cliente}. Ache-o com user_search (documento, e-mail ou telefone só inteiros; ou o nome) e leia a ficha com user_form: a situação, os campos que o painel pede e estão vazios (required), os documentos obrigatórios que faltam (requirements) e o que impede liberar (release_blocked). Veja cada documento enviado com user_document_view e confira com a ficha: nome, CPF, RG, filiação, data de nascimento, endereço e a data do comprovante; compare a foto da prova de vida (photo) com a do documento. Responda com o que confere e depois Faltando, Divergente e Verificar, cada item com o documento ou o campo e o link do painel (links.panel de user_get). Não altere nada sem o meu pedido: ofereça marcar como verificados os documentos conferidos (user_documents_update), corrigir a ficha (user_update) e registrar a pendência com a orientação ou liberar (user_status_update), cada um com a minha aprovação; avise o cliente só se eu pedir. Pede a responsabilidade Cadastros e a liberação de dados completos de usuários.

## Pelo conector remoto

Sem a ferramenta `cortex_status`, o Cortex é o conector remoto da plataforma:

Analise o cadastro do cliente {cliente}. Ache-o com user_search (documento, e-mail ou telefone só inteiros; ou o nome) e leia a ficha com user_form: a situação, os campos que o painel pede e estão vazios (required), os documentos obrigatórios que faltam (requirements) e o que impede liberar (release_blocked). Os arquivos dos documentos não vêm por este conector: analise a ficha e diga que a conferência dos documentos se faz no app Cortex. Responda com o que confere e depois Faltando, Divergente e Verificar, cada item com o documento ou o campo e o link do painel (links.panel de user_get). Não altere nada sem o meu pedido: ofereça corrigir a ficha e registrar a pendência com a orientação, cada um com a minha confirmação no formulário que aparece na conversa; liberar e verificar documentos ficam no app Cortex; avise o cliente só se eu pedir. Pede a responsabilidade Cadastros e a liberação de dados completos de usuários.
