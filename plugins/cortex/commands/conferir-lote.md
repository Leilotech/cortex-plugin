---
description: "Cadastro de um lote conferido contra o edital do leilão: anexos, valores por praça, incremento, comissão, impostos e texto, com quem cadastrou cada ponto."
argument-hint: "<lote>"
disable-model-invocation: true
---

<!-- Gerado do comando pronto conferir_lote do app Cortex. Uma versão nova do plugin substitui este arquivo; mudanças feitas aqui se perdem. -->

Rode o comando pronto **Conferir lote** (`conferir_lote`) do Cortex com as ferramentas do servidor MCP `cortex` (no Claude Code, `mcp__cortex__*`), do app Cortex neste computador. Se nenhuma ferramenta do `cortex` aparecer, diga ao usuário para abrir o app Cortex e conectar a plataforma, e pare.

O que veio depois do comando: $ARGUMENTS

Leia como:

- `{lote}` (Lote), obrigatório: Id do lote, ou o leilão e o número do lote.

Se faltar um argumento obrigatório, pergunte antes de começar.

## Pedido

Confira o cadastro do lote {lote} contra o edital do leilão dele. Com o leilão e o número, ache o lote com lot_search (auction_id e number). Abra o lote com lot_get e lot_form (lot_id, os valores atuais com rótulos), o leilão com auction_get (praças, leiloeiro, comitente) e o processo com process_get. Busque os documentos com document_search pelo lot_id e pelo auction_id do leilão. Leia o edital: document_get traz o texto de um edital sem arquivo; um edital em arquivo, baixe com document_download e leia o arquivo. Se não conseguir lê-lo, diga e confira o resto. Confira: (1) edital contra cadastro: datas e horários de cada praça, avaliação e lance mínimo de cada praça com o percentual que o edital manda, leiloeiro e registro (matrícula e junta), comitente, número do processo, vara e partes, comissão, taxas, ICMS e outros impostos, incremento, entrada e parcelas, ônus e débitos, prazo e regras de habilitação, venda condicional e a descrição do bem; (2) anexos: fotos, edital no leilão, matrícula, avaliação ou laudo; (3) coerência: lote, leilão e processo descrevem o mesmo bem (matrícula, endereço, área), praças em ordem e no futuro, valores coerentes entre as praças, praça sem data de liberação de lances, lote inativo ou marcado como teste; (4) campos vazios que não são obrigatórios mas costumam ser preenchidos, como o termo de aceite; (5) texto: ortografia, gramática, digitação e números divergentes no título e na descrição. Para cada problema, traga quem cadastrou ou alterou aquele campo e quando, com change_search (entity auction, lot ou process e entity_id); isso pede a responsabilidade Auditoria: sem ela, diga e siga sem os nomes. Responda primeiro com o que confere e depois com os problemas em três níveis: Erro (diverge do edital ou de outro registro), Faltando (anexo ou campo vazio que costuma ser preenchido) e Verificar (pode ser intencional), cada um com o valor do cadastro, o do edital, o id e o link (links.panel) para ajustar. Não altere nada; no fim, ofereça corrigir os erros, com a minha aprovação na janela do Cortex.
