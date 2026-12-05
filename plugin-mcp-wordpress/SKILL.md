---
name: plugin-mcp-wordpress
description: >-
  Manter um plugin WordPress que expõe um servidor MCP: desenhar tool sem inchar o `tools/list`,
  o contrato de erro com código estável, superfície pública versus infraestrutura interna, os
  invariantes de segurança (chave com hash, capability por objeto, Origin, SQL preparado) e o
  portão de verificação antes de qualquer release. Use para "acrescenta uma tool", "renomeia a
  tool", "o erro volta como texto solto", "posso subir essa versão", "que ações essa tool aceita",
  "libera o page builder X", "mexer no plugin MCP". NÃO use para *operar* um site pelo MCP já
  pronto (`site-wordpress`), escrever o conteúdo (`redacao-editorial`) nem servidor MCP fora do
  WordPress (`mcp-builder`).
license: MIT
metadata:
  author: "Dionatha Rodrigues - Club Martech"
---

<!-- INTERFACE:BEGIN -->
## Interface de entrada e passagem

Consulte [o contrato desta skill](references/interface.md) quando precisar escolher contexto, formato ou encaminhar o resultado. Ele define entrada, saída, limites e relações; o método específico continua abaixo.
<!-- INTERFACE:END -->

## Antes de começar: contexto do projeto

Esta skill se adapta ao seu plugin pelo arquivo de contexto do projeto (`CONTEXTO-DO-PROJETO.md` na raiz
do projeto, ou o caminho em `CONTEXTO_PROJETO`). Campos que ela usa: `canais.cms`, `canais.cms_conector`,
`operacao.plugin_mcp_repositorio`, `operacao.plugin_mcp_suite`, `operacao.plugin_mcp_destino`,
`operacao.plugin_mcp_prefixo`, `operacao.regras_do_projeto`.
Se o arquivo não existir ou faltar um campo necessário, pergunte ao usuário só o que faltar para a tarefa
atual e ofereça gravar no arquivo (modelo em `references/contexto-do-projeto.md`). Nunca invente valores.

# Plugin MCP de WordPress — a superfície é contrato, o resto é implementação

Um plugin que expõe MCP tem dois públicos que não se parecem: **o agente**, que lê `tools/list`
e não perdoa ambiguidade, e **o site em produção**, que não perdoa escrita errada. Quase todo
erro de manutenção vem de tratar os dois como um só.

A pergunta que decide tudo: **isto é superfície pública ou implementação?** Nome de tool, nome de
ação, nome de parâmetro e código de erro são contrato — mudam com versão e nota. Namespace,
classe, arquivo e estrutura interna não são: renomeie à vontade.

## Antes de mexer: repositório e produção têm de bater

O código-fonte do plugin tem uma só origem (um repositório). Antes de editar, atualize-o (`git pull`); se o servidor de produção tiver algo que o repositório não tem, traga para o repositório antes de continuar — senão o próximo envio apaga uma correção feita direto no servidor. Fluxo seguro: editar no repositório → enviar ao servidor pelo método do projeto (cópia por SSH/SFTP, pipeline) → conferir no site → só então registrar a versão (commit, tag) quando o usuário pedir.

## Acrescentar uma tool

1. **Só se não couber numa existente.** O custo de uma tool nova é pago em *toda* sessão de todo
   cliente, porque `tools/list` inteiro entra no contexto. Ação nova numa tool existente custa uma
   linha; tool nova custa um bloco. Na dúvida, ação.
2. **Uma classe por tool, mesmo nome.** Renomeou a tool, renomeie classe e arquivo junto — a
   convenção é o que permite achar o código a partir do nome que o agente chamou.
3. **`action` com `enum`.** A lista de ações válidas mora no schema, não só na mensagem de erro.
   Sem `enum`, o agente descobre a ação errando.
4. **Toda ação declara o seu tipo** — leitura, criação, atualização ou exclusão — e o tipo é
   conferido contra a permissão da chave **antes** de executar. Tipo faltando é escrita liberada
   por engano.
5. **Degrade explicando.** Dependência ausente (plugin, extensão, tabela) devolve erro com código
   e diz o que falta. A tool continua listada: sumir do `tools/list` faz o agente concluir que a
   capacidade não existe.

## O contrato de erro

Falha sempre carrega **código estável**, mensagem legível e detalhes. O código é o contrato: a
mensagem pode ser reescrita ou traduzida, o código não.

- **Nunca texto solto.** Erro em prosa obriga o agente a adivinhar por substring, e a próxima
  tradução quebra o consumidor.
- **Distinga chamada errada de dado ausente.** Parâmetro com nome errado não é "não encontrado" —
  é parâmetro ausente. Confundir os dois faz o agente culpar o conteúdo por um bug dele.
- **Ação inválida devolve as válidas** nos detalhes. Erro que não ensina a próxima tentativa
  custa uma rodada inteira.
- **Um teste estrutural impede o padrão de voltar.** Regra de estilo sem teste é comentário.

## Segurança — os invariantes

Nenhum destes é opcional, e nenhum se verifica "no olho":

| Invariante | Por quê |
| --- | --- |
| Chave nunca em texto no banco — só hash | dump de banco não pode virar acesso de escrita |
| Permissão **por chave** (ler/criar/atualizar/apagar) | chave de leitura vazada não publica |
| Capability conferida **por objeto** em toda mutação | permissão global não autoriza este post |
| Validação de `Origin` | impede DNS rebinding a partir do navegador |
| Throttle por IP na autenticação | força bruta em endpoint público |
| SQL 100% preparado · AJAX 100% com nonce + capability | sem exceção "só nesta consulta" |
| Trilha de auditoria que sobrevive à exclusão da chave | apagar a chave não apaga o que ela fez |

**Opt-in que muda formato nasce desligado.** Quem liga sabe o que está ligando; quem atualiza não
deveria descobrir formato novo sozinho.

## Antes de qualquer release

O portão é a suíte de verificação, e ela roda **sem instalação de WordPress** (shims embutidos).
Release sem suíte verde não sai — nem "só uma renomeação".

1. Suíte verde, com o número total de checks anotado na nota de versão.
2. Versão bumpada **nos dois lugares** — cabeçalho do plugin e constante — e conferida.
3. Nota de versão que diz o que mudou **na superfície**: nome, ação, parâmetro, código de erro.
4. **Alias de compatibilidade é decisão, não reflexo.** Nome antigo com consumidor real: alias e
   prazo. Nome que nunca teve consumidor: sem alias, e a nota explica por quê — alias eterno para
   nome sem usuário é dívida de graça no `tools/list`.

## Referências

| Se a pergunta é… | Abra |
| --- | --- |
| como inventariar o seu plugin (tools e ações, page builders, códigos de erro, endpoints, repositório, comando da suíte, versão) e as lições de inventário que valem para qualquer plugin; os campos de contexto que a skill usa | [`references/contexto-do-projeto.md`](references/contexto-do-projeto.md) |

## Conecta com

| Quando o trabalho for… | Vá para |
| --- | --- |
| **Usar** o MCP para operar o site | [`site-wordpress`](../site-wordpress/SKILL.md) |
| Servidor MCP fora do WordPress | skill externa `mcp-builder` |
| Escrever o conteúdo que será publicado pelo plugin | [`redacao-editorial`](../redacao-editorial/SKILL.md) |
| Performance, DNS e servidor | [`infra-web`](../infra-web/SKILL.md) |
| Exposição do site a crawler e a IA | [`seo-e-geo`](../seo-e-geo/SKILL.md) |
| Dado pessoal na trilha de auditoria | [`governanca-e-privacidade`](../governanca-e-privacidade/SKILL.md) |

## Guard-rails

Ler o código, rodar a suíte, propor mudança: livre. **Alterar a superfície pública** (nome de
tool, ação, parâmetro ou código de erro), **subir versão**, **publicar release** ou **instalar em
produção**: pergunte uma vez antes, dizendo o que quebra para quem já chama e como reverter.
Chave de API e token nunca entram no repositório, na nota de versão nem no log. Se uma skill da suíte citada acima não estiver instalada, siga o método desta e avise o usuário do que ficou sem apoio.
