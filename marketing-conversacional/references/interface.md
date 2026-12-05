# Interface — marketing-conversacional

**Quando entra:** Marketing conversacional em apps de mensagem (WhatsApp, Messenger, Instagram DM, Telegram, SMS, LINE e outros, conforme o mercado): opt-in, janela de atendimento, template aprovado, cobrança, provedor oficial, chatbot com um job só e saída para humano, passagem para atendente com contexto, multicanal vs omnicanal, limite da personalização. Use para "WhatsApp", "chatbot", "fluxo conversacional", "omnicanal", "template de mensagem", "BSP", "passar para atendente". NÃO use para bot de suporte com NLU (`cs-chatbot-design`), handoff de sessão (`handoff-sessao`), sequência de e-mail (`emails`), o anúncio (`ad-creative`) nem a automação técnica (`automacoes-integracoes`).

**Recebe:** jornada, canal, consentimento, intenção e escape humano

**Entrega:** fluxo conversacional e critérios de passagem para atendimento

**Fronteira:** Aplica o método transferível. Contexto específico vem das referências; uma peça de canal usa a skill de produção do canal, quando houver. Não reabre decisões nem amplia a autorização.

## Componentes de contexto

Os caminhos abaixo são relativos à pasta desta skill (as skills da suíte ficam lado a lado na pasta de skills); se a skill citada não estiver instalada, siga sem ela. Abra somente o componente necessário ao pedido. A instrução atual do usuário e as permissões do ambiente prevalecem sobre estes contratos.

- **Contrato comum** — `../roteador-de-skills/references/interfaces/contrato.md`. Para preservar objetivo, autorização, fontes e passagem de trabalho.
- **Interlocutor** — `../roteador-de-skills/references/interfaces/interlocutor.md`. Ao conversar com o usuário ou distinguir interlocutor de autor da peça.
- **Negócio** — `../roteador-de-skills/references/interfaces/negocio.md`. Quando produto, público, promessa, números ou decisão da empresa importarem.
- **Escrita e linguagem** — `../roteador-de-skills/references/interfaces/linguagem.md`. Quando houver texto destinado a um público ou pessoa que assina.
- **Ambiente e ferramentas** — `../roteador-de-skills/references/interfaces/ambiente.md`. Antes de escolher conector, CLI, configuração ou agendador.
- **Evidência de mercado e decisão** — `../roteador-de-skills/references/interfaces/mercado.md`. Quando conteúdo, planejamento, análise ou sistema depender de mercado, comportamento, oferta ou delegação de tarefas; dispensar pesquisa em tarefa simples.

## Relações

- **Se a entrega entrar em uma régua de relacionamento → crm-lifecycle** (`propria:crm-lifecycle`). Entregue: fluxo conversacional e critérios de passagem para atendimento; decisões, fontes, restrições e pendências preservadas. Localização: `../crm-lifecycle/SKILL.md`.
- **Se o processo precisar ser conectado a sistemas → automacoes-integracoes** (`propria:automacoes-integracoes`). Entregue: fluxo conversacional e critérios de passagem para atendimento; decisões, fontes, restrições e pendências preservadas. Localização: `../automacoes-integracoes/SKILL.md`.

## Passagem e verificação

Passe objetivo, fatos com fonte, decisões já tomadas, artefatos, restrições e pendências. Reutilize o briefing; pergunte somente o que ainda muda materialmente a execução. Encaminhamento não é autorização para delegar a outro agente, publicar, enviar, gastar ou alterar outro sistema.

Conferir segmentação, estado, deduplicação, supressão e métricas; escrever uma mensagem não autoriza enviá-la.

A skill seguinte preserva a distinção entre fato, hipótese, exemplo e proposta. Memória pessoal, voz assinada e fatos do negócio permanecem nas respectivas fontes.
