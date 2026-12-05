# Interface — plugin-mcp-wordpress

**Quando entra:** Manter um plugin WordPress que expõe um servidor MCP: desenhar tool sem inchar o `tools/list`, o contrato de erro com código estável, superfície pública versus infraestrutura interna, os invariantes de segurança (chave com hash, capability por objeto, Origin, SQL preparado) e o portão de verificação antes de qualquer release. Use para "acrescenta uma tool", "renomeia a tool", "o erro volta como texto solto", "posso subir essa versão", "que ações essa tool aceita", "libera o page builder X", "mexer no plugin MCP". NÃO use para *operar* um site pelo MCP já pronto (`site-wordpress`), escrever o conteúdo (`redacao-editorial`) nem servidor MCP fora do WordPress (`mcp-builder`).

**Recebe:** contrato da ferramenta, código, comportamento e risco

**Entrega:** mudança no plugin com compatibilidade e verificação

**Fronteira:** Aplica o método transferível. Contexto específico vem das referências; uma peça de canal usa a skill de produção do canal, quando houver. Não reabre decisões nem amplia a autorização.

## Componentes de contexto

Os caminhos abaixo são relativos à pasta desta skill (as skills da suíte ficam lado a lado na pasta de skills); se a skill citada não estiver instalada, siga sem ela. Abra somente o componente necessário ao pedido. A instrução atual do usuário e as permissões do ambiente prevalecem sobre estes contratos.

- **Contrato comum** — `../roteador-de-skills/references/interfaces/contrato.md`. Para preservar objetivo, autorização, fontes e passagem de trabalho.
- **Interlocutor** — `../roteador-de-skills/references/interfaces/interlocutor.md`. Ao conversar com o usuário ou distinguir interlocutor de autor da peça.
- **Ambiente e ferramentas** — `../roteador-de-skills/references/interfaces/ambiente.md`. Antes de escolher conector, CLI, configuração ou agendador.
- **Formatos e documentos** — `../roteador-de-skills/references/interfaces/formatos.md`. Ao escolher o artefato, o canal e o executor de documento ou peça.
- **Evidência de mercado e decisão** — `../roteador-de-skills/references/interfaces/mercado.md`. Quando conteúdo, planejamento, análise ou sistema depender de mercado, comportamento, oferta ou delegação de tarefas; dispensar pesquisa em tarefa simples.

## Relações

- **Se for necessário obter alteração ou consulta conferida no estado real do CMS → site-wordpress** (`propria:site-wordpress`). Entregue: mudança no plugin com compatibilidade e verificação; decisões, fontes, restrições e pendências preservadas. Localização: `../site-wordpress/SKILL.md`.
- **Se houver questão concreta de acesso ou tratamento de dados → governanca-e-privacidade** (`propria:governanca-e-privacidade`). Entregue: mudança no plugin com compatibilidade e verificação; decisões, fontes, restrições e pendências preservadas. Localização: `../governanca-e-privacidade/SKILL.md`.

## Passagem e verificação

Passe objetivo, fatos com fonte, decisões já tomadas, artefatos, restrições e pendências. Reutilize o briefing; pergunte somente o que ainda muda materialmente a execução. Encaminhamento não é autorização para delegar a outro agente, publicar, enviar, gastar ou alterar outro sistema.

Conferir comportamento real, compatibilidade, referências e efeitos externos; não declarar execução pela existência de instrução.

A skill seguinte preserva a distinção entre fato, hipótese, exemplo e proposta. Memória pessoal, voz assinada e fatos do negócio permanecem nas respectivas fontes.
