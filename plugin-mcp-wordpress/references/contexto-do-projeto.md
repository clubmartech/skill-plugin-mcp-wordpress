# Contexto do projeto — o plugin MCP

Esta skill é método; o inventário do **seu** plugin (nomes de tool, ações, endpoints, caminhos, números)
muda de projeto para projeto e de versão para versão. Mantenha esse inventário num arquivo seu — por exemplo
`docs/INVENTARIO-MCP.md` no repositório do plugin — e **meça-o no código**, não o copie de README.

## Campos do contexto que a skill usa

Do `CONTEXTO-DO-PROJETO.md` (raiz do projeto, ou o caminho em `CONTEXTO_PROJETO`):

| Campo | Para que serve | Exemplo neutro | Obrigatório? |
| --- | --- | --- | --- |
| `canais.cms` | confirma que o CMS é WordPress | WordPress | sim |
| `canais.cms_conector` | nome do conector MCP que o agente chama (e o prefixo das tools) | `meusite-wp` | não |
| `operacao.plugin_mcp_repositorio` | onde está a fonte única do plugin | `git@github.com:minha-org/wp-mcp.git`, clone em `~/wp-mcp` | sim para editar |
| `operacao.plugin_mcp_suite` | comando da suíte de verificação | `bash tests/php/run-all.sh`, `composer verify` | sim para liberar release |
| `operacao.plugin_mcp_destino` | onde o plugin roda em produção e como se envia | `usuario@host:/caminho/wp-content/plugins/meu-plugin/` por `rsync`/`scp`, ou pipeline CI | sim para publicar |
| `operacao.plugin_mcp_prefixo` | prefixo dos nomes de tool (identifica o plugin no `tools/list`) | `meuplugin_` | não |
| `operacao.regras_do_projeto` | guardrails que vencem a skill | `AGENTS.md` | não |

Sem o campo: pergunte só o que a tarefa atual exige. Sem `operacao.plugin_mcp_suite`, **não declare release pronto** — diga que o portão não foi cumprido e proponha criar a suíte mínima (seção abaixo).

## Modelo de inventário do plugin

Mantenha estas seções atualizadas **a cada versão**; cada número com a data e o comando que o mediu.

1. **Onde mora** — repositório (fonte única), documentação técnica, suíte de verificação, caminho em produção, linguagem e versão mínima, namespace, dependências.
2. **Endpoint** — método e rota do endpoint MCP (normalmente um só, com JSON-RPC 2.0), rotas de autenticação (gerar, revogar e listar chave), e quais versões do protocolo MCP o servidor aceita. Tool não tem rota REST própria quando tudo passa por `tools/call`.
3. **Tools** — tabela `tool → ações`, agrupada por função (conteúdo; SEO, performance e diagnóstico; page builders; integrações e plataforma), separando as **sempre ligadas** das **opt-in** (e do que cada opt-in exige: gerenciamento de plugins, rollback, fluxo de aprovação).
4. **Page builders** — os que estão **no registro** (o que de fato é detectado e despachado) × classes que existem no código mas não estão registradas.
5. **Códigos de erro estáveis** — lista fechada (ex.: `POST_NOT_FOUND`, `MISSING_PARAM`, `INVALID_PARAM`, `INVALID_ACTION`, `PERMISSION_DENIED`, `SLUG_CONFLICT`, `TOOL_NOT_FOUND`, `INTERNAL`) e os dois modos de erro (ver abaixo).
6. **A suíte** — comando, o que cobre, resultado da última rodada com **número de checks** e data.
7. **Divergências** — onde README, docs e código discordam, e quem corrige.

## Lições de inventário (valem para qualquer plugin)

- **O registro manda, não a pasta.** Se há uma classe de builder (ou de tool) no código que não está no registro, ela nunca é detectada nem despachada: ou entra no mapa com teste, ou sai do repositório. Contagem de "N builders" ou "N tools" conta o **registro**, não os arquivos — e nem o README.
- **Medido vence documentado.** Meça nº de tools, nº de builders e nº de checks no código antes de citá-los; quando a documentação divergir, registre a divergência e corrija na próxima versão (uma linha de commit). Sem medição, diga "não medido".
- **Tools sempre ligadas × opt-in.** O que depende de painel (instalar/ativar plugin, rollback, aprovação de mudanças) não aparece por padrão. Ao responder "que tools existem", separe as duas listas.
- **Dois modos de erro.** Padrão: a falha vem como resultado com `isError` verdadeiro e texto JSON parseável. Estrito (`strict_jsonrpc_errors` ou similar): a falha ocupa o campo `error` do JSON-RPC. O estrito **nasce desligado** — a especificação reserva `error` para falha de *protocolo*, e um cliente estrito pode ler o modo estrito como falha de transporte. Em ambos, `isError` é confiável.
- **Exceção ao contrato precisa ser deliberada e documentada.** Uma view do painel administrativo que lê `error` como string é consumidor diferente, com contrato diferente; anote a exceção no inventário em vez de "corrigir" o contrato.
- **Protocolo em duas eras.** Servidores recentes aceitam, no mesmo endpoint, a revisão mais nova do MCP (stateless, descoberta de servidor, resultados cacheáveis) e o legado com `initialize`. Teste os dois caminhos na suíte ao tocar o transporte.

## Suíte mínima, se ainda não existe

Uma suíte que roda **sem instalar o WordPress** (shims das funções do core) e sai com código 1 se qualquer check falhar. Cobre, no mínimo: (1) cada tool registrada tem `enum` de `action`; (2) toda ação declara o tipo (leitura/criação/atualização/exclusão) e é conferida contra a permissão da chave; (3) nenhum erro volta como texto solto — teste estrutural; (4) a chave nunca é gravada em texto; (5) SQL preparado e nonce + capability nos handlers de AJAX; (6) a versão do cabeçalho do plugin bate com a constante. Comandos auxiliares comuns: `phpunit`, `phpcs` (padrão WordPress), `phpstan`; um apelido `verify` que roda o conjunto.
