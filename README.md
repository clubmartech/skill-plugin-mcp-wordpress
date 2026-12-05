# plugin-mcp-wordpress

> Skill para agentes de IA (Claude Code, Codex, Antigravity e outros que leem `SKILL.md`) · grupo **Web e WordPress**
> Autor: **Dionatha Rodrigues - Club Martech** · licença MIT

Manter um plugin WordPress que expõe um servidor MCP: desenhar tool sem inchar o `tools/list`, o contrato de erro com código estável, superfície pública versus infraestrutura interna, os invariantes de segurança (chave com hash, capability por objeto, Origin, SQL preparado) e o portão de verificação antes de qualquer release.

**Quando usar.** Use para "acrescenta uma tool", "renomeia a tool", "o erro volta como texto solto", "posso subir essa versão", "que ações essa tool aceita", "libera o page builder X", "mexer no plugin MCP".

**Quando não usar.** NÃO use para *operar* um site pelo MCP já pronto (`site-wordpress`), escrever o conteúdo (`redacao-editorial`) nem servidor MCP fora do WordPress (`mcp-builder`).

Funciona para qualquer empresa, nicho, mercado e país: o que é do seu negócio vem da configuração abaixo,
não do texto da skill.

## Como usar

1. Abra o agente na pasta do plugin e informe a versão atual e a mudança desejada.
2. Peça a alteração de uma tool (nova ação, renomeação, erro padronizado) descrevendo o comportamento esperado.
3. Rode o portão de verificação antes de gerar a release.

## Exemplo

**Pedido ao agente:**

> Preciso acrescentar a ação de agendar post à tool de conteúdo sem inchar a lista de tools.

**O que você recebe:**

Proposta de ação nova dentro da tool existente, com parâmetros, checagem de capability por objeto, SQL preparado, erros com código estável (por exemplo DATA_INVALIDA) e testes a rodar. Lista do portão de verificação para a release.

## O que vem no repositório

```
SKILL.md
references/
  contexto-do-projeto.md
  interface.md
```

## Configuração

## Contexto do projeto

A skill se adapta ao seu negócio, mercado e país pelo arquivo `CONTEXTO-DO-PROJETO.md` na raiz do projeto
(ou o caminho em `CONTEXTO_PROJETO`). O modelo completo vem neste repositório
(`CONTEXTO-DO-PROJETO.modelo.md`); a skill lê só os campos abaixo. Se faltar algum, o agente pergunta só o que
a tarefa precisa e oferece gravar — nunca inventa.

| Campo | O que é / exemplo |
| --- | --- |
| `canais.cms` | ex.: WordPress, Webflow, Ghost, Shopify, site estático |
| `canais.cms_conector` | nome do conector MCP ou API do CMS, se houver |
| `operacao.plugin_mcp_repositorio` | ver `references/contexto-do-projeto.md` da skill |
| `operacao.plugin_mcp_suite` | ver `references/contexto-do-projeto.md` da skill |
| `operacao.plugin_mcp_destino` | ver `references/contexto-do-projeto.md` da skill |
| `operacao.plugin_mcp_prefixo` | ver `references/contexto-do-projeto.md` da skill |
| `operacao.regras_do_projeto` | arquivo de regras/guardrails do projeto, se houver |

Detalhes, exemplos e o que acontece sem cada campo: `references/contexto-do-projeto.md` dentro da skill.

### Variáveis de ambiente

Esta skill **não lê variável de ambiente**.

## Requisitos

Nenhum programa extra: a skill é método em Markdown que o agente lê e aplica.

## Instalação

```bash
gh repo clone clubmartech/skill-plugin-mcp-wordpress
cd skill-plugin-mcp-wordpress
./instalar.sh                                  # Claude Code, para você (~/.claude/skills)
./instalar.sh claude --projeto ~/meu-projeto   # só num projeto (recomendado: já prepara o contexto)
```

Outros agentes: `./instalar.sh codex` (`~/.agents/skills`), `./instalar.sh antigravity`
(`~/.antigravity/skills`) ou `./instalar.sh todos`. Qualquer agente que leia `SKILL.md` com frontmatter
`name` + `description` funciona: copie a pasta da skill para onde ele procura skills.

Versão já instalada é guardada ao lado como `.<nome>.antes-<data>`; nada é apagado.

Com `--projeto`, o instalador também cria no projeto o `CONTEXTO-DO-PROJETO.md` (a partir do modelo) e o
`marca.json` (a partir do exemplo), **só se ainda não existirem**. Preencha os dois com os dados do seu negócio.

Depois, abra uma sessão nova do agente.

## Como conferir

1. Abra uma sessão nova e peça algo que case com "Quando usar".
2. O agente deve carregar a skill `plugin-mcp-wordpress` (no Claude Code, `/skills` lista as instaladas).


## Skills relacionadas

Da mesma suíte (cada uma tem repositório próprio e todas estão em [`Skills`](https://github.com/clubmartech/Skills)). Sem elas, esta skill funciona e só não encaminha:

- [`governanca-e-privacidade`](https://github.com/clubmartech/skill-governanca-e-privacidade)
- [`infra-web`](https://github.com/clubmartech/skill-infra-web)
- [`redacao-editorial`](https://github.com/clubmartech/skill-redacao-editorial)
- [`roteador-de-skills`](https://github.com/clubmartech/skill-roteador-de-skills)
- [`seo-e-geo`](https://github.com/clubmartech/skill-seo-e-geo)
- [`site-wordpress`](https://github.com/clubmartech/skill-site-wordpress)

---

**Autor:** Dionatha Rodrigues - Club Martech · [clubmartech.com.br](https://clubmartech.com.br) · Licença [MIT](LICENSE): use, adapte e redistribua mantendo o aviso de copyright.
