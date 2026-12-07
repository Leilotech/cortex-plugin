# Plugins da Leilotech para o Claude Code

Marketplace do plugin `cortex`: os comandos prontos do Cortex com nome curto, como `/cortex:conferir-leilao 412` e `/cortex:relatorio-leilao 412`, e a skill `cortex`, que ensina o Claude a usar as plataformas de leilão da Leilotech.

O repositório é público porque só traz o texto dos comandos e a skill: nenhum domínio, token ou servidor. Instalar não pede conta no GitHub.

## Antes de instalar

O plugin não traz o servidor MCP. As ferramentas vêm de um destes, com o nome `cortex`:

- **App Cortex** neste computador: em Ajustes › Agentes de IA, conecte o Claude Code.
- **Conector remoto** da plataforma, sem o app: `claude mcp add --transport http cortex https://<domínio da plataforma>/mcp` e entre com o login da plataforma pelo `/mcp`. O passo a passo fica no painel, em APIs › Conector remoto.

Sem nenhum dos dois, o comando avisa e para.

## Instalar

No Claude Code:

```text
/plugin marketplace add Leilotech/cortex-plugin
/plugin install cortex@leilotech
```

Pelo terminal:

```bash
claude plugin marketplace add Leilotech/cortex-plugin
```

```bash
claude plugin install cortex@leilotech
```

Os comandos aparecem como `/cortex:<nome>`. Os que alteram dados (`/cortex:cadastrar-processo` e `/cortex:lotear`) pedem a sua aprovação na janela do Cortex ou, pelo conector remoto, no formulário de confirmação da conversa.

## Numa organização

O administrador deixa o marketplace e o plugin habilitados para todos nas configurações gerenciadas do Claude Code (no claude.ai, em Organização › Claude Code › Managed settings, ou no `managed-settings.json`):

```json
{
  "extraKnownMarketplaces": {
    "leilotech": {
      "source": { "source": "github", "repo": "Leilotech/cortex-plugin" },
      "autoUpdate": true
    }
  },
  "enabledPlugins": { "cortex@leilotech": true }
}
```

## Conteúdo

A pasta `plugins/cortex` é gerada pelo repositório do Cortex a cada versão (`wails3 task plugin`), a partir dos comandos prontos e da skill do app. Não edite à mão: a próxima geração substitui.
