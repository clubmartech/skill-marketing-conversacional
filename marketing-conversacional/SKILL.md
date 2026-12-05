---
name: marketing-conversacional
description: >-
  Marketing conversacional em apps de mensagem (WhatsApp, Messenger, Instagram DM, Telegram, SMS,
  LINE e outros, conforme o mercado): opt-in, janela de atendimento, template aprovado, cobrança,
  provedor oficial, chatbot com um job só e saída para humano, passagem para atendente com
  contexto, multicanal vs omnicanal, limite da personalização. Use para "WhatsApp", "chatbot",
  "fluxo conversacional", "omnicanal", "template de mensagem", "BSP", "passar para atendente". NÃO use para bot de suporte com NLU
  (`cs-chatbot-design`), handoff de sessão (`handoff-sessao`), sequência de e-mail (`emails`), o
  anúncio (`ad-creative`) nem a automação técnica (`automacoes-integracoes`).
license: MIT
metadata:
  author: "Dionatha Rodrigues - Club Martech"
---

<!-- INTERFACE:BEGIN -->
## Interface de entrada e passagem

Consulte [o contrato desta skill](references/interface.md) quando precisar escolher contexto, formato ou encaminhar o resultado. Ele define entrada, saída, limites e relações; o método específico continua abaixo.
<!-- INTERFACE:END -->

## Antes de começar: contexto do projeto

Esta skill se adapta ao seu negócio pelo arquivo de contexto do projeto (`CONTEXTO-DO-PROJETO.md` na raiz do projeto, ou o caminho em `CONTEXTO_PROJETO`). Campos que ela usa: `mercado.paises`, `mercado.idioma`, `mercado.jurisdicao_privacidade`, `publico.principal`, `canais.ativos`, `canais.crm`, `oferta.preco_e_modelo`, `operacao.automacao`, `operacao.aprovacao`, `operacao.regras_do_projeto`, `conversacional.canais_de_mensagem`, `conversacional.numero_e_provedor`, `conversacional.registro_de_duvidas`, `conversacional.quem_atende`, `conversacional.jobs_candidatos`, `conversacional.templates_de_automacao`.
Se o arquivo não existir ou faltar um campo necessário, pergunte ao usuário só o que faltar para a tarefa atual e ofereça gravar no arquivo (modelo em `references/contexto-do-projeto.md`). Nunca invente valores.

# Marketing conversacional — o canal que a pessoa já usa

**Qual é o canal de mensagem depende do mercado.** Em vários países (Brasil, Índia, México, Indonésia, boa parte da América Latina, África e Europa) o WhatsApp é o canal; em outros dominam SMS e iMessage (EUA), LINE (Japão, Tailândia, Taiwan), KakaoTalk (Coreia do Sul), WeChat (China), Telegram (partes do Leste Europeu e da Ásia Central), além de Messenger e Instagram DM. Descubra onde **o seu público já conversa** antes de escolher (`mercado.paises`, `publico.principal`) e veja a comparação em [`references/canais-de-mensagem-por-mercado.md`](references/canais-de-mensagem-por-mercado.md). O que existe publicamente sobre esses canais costuma ser wrapper de terceiro ou bot que viola os termos da plataforma; esta skill traz a regra do canal e o método de desenho.

## O que muda tudo no canal de mensagem

**Opt-in explícito é obrigatório** (por lei e pela política da plataforma) · fora da janela de atendimento só passa **template aprovado** (onde o canal tem janela, como WhatsApp, Messenger e Instagram) · a cobrança segue a tabela vigente do canal (por conversa ou por mensagem, conforme a época: confira) · **biblioteca não oficial derruba a conta**. Regra de bolso: mensagem é para conversa iniciada pela pessoa ou mensagem que ela espera. Preço e categoria mudam — confira a documentação da plataforma na data. O exemplo detalhado de canal oficial está em [`references/whatsapp-business-api.md`](references/whatsapp-business-api.md); a comparação entre canais, em [`references/canais-de-mensagem-por-mercado.md`](references/canais-de-mensagem-por-mercado.md).

## Desenhar o fluxo — a ordem que evita bot inútil

1. **Um job só.** Bot que tenta tudo não faz nada.
2. **As 10 perguntas reais**, com as palavras de quem pergunta. Fonte: o que já chegou. Não invente intents.
3. **Resposta de cada uma em uma mensagem.** Não cabe? O fluxo está errado ou a resposta é humana.
4. **Saída antes da entrada:** "falar com uma pessoa", "não era isso", "sair". Bot sem saída gera denúncia.
5. **Uma pergunta por turno.**
6. **Handoff com contexto.** Pedir tudo de novo é pior que não ter bot.
7. **Métrica antes de ligar:** contenção, abandono no fluxo, tempo até resposta útil, satisfação.

Erros que já custaram caro: menu com mais de 5 opções · mensagem longa para tela de celular · "não entendi" duas vezes seguidas sem oferecer humano · horário de atendimento não declarado.

## Multicanal × omnicanal

Multicanal: vários canais, cada um com sua memória — a pessoa se repete. Omnicanal: o contexto atravessa o canal. Omnicanalidade exige **identidade única e histórico compartilhado**, ou seja, o modelo de contato de [`crm-lifecycle`](../crm-lifecycle/SKILL.md). Sem isso, é vocabulário de apresentação: escolha **um** canal para fazer bem e registre a conversa em lugar consultável antes de prometer continuidade.

## Personalização: relevância × invasão

Baseada no que a pessoa **fez com você** é relevância; baseada no que você **descobriu sobre ela** soa invasivo. Teste: *se ela perguntasse "como você sabe isso?", a resposta é confortável?* Toda personalização precisa de base legal (ou aviso e opt-out, conforme a jurisdição) e finalidade declarada.

## Referências

| Se a pergunta é… | Abra |
| --- | --- |
| qual canal usar no seu mercado; opt-in e lei por canal (SMS, WhatsApp, Telegram, RCS, LINE…); janela, template, custo | [`references/canais-de-mensagem-por-mercado.md`](references/canais-de-mensagem-por-mercado.md) |
| WhatsApp em detalhe: opt-in, template, janela de 24h, categoria, custo, BSP, bloqueio de número | [`references/whatsapp-business-api.md`](references/whatsapp-business-api.md) |
| os jobs candidatos, o acervo de templates, o estado do canal e como preencher o contexto | [`references/contexto-do-projeto.md`](references/contexto-do-projeto.md) |

## Conecta com

| Quando o trabalho for… | Vá para |
| --- | --- |
| Executar o fluxo (webhook, integração) | [`automacoes-integracoes`](../automacoes-integracoes/SKILL.md) |
| Modelo de contato, segmento, histórico | [`crm-lifecycle`](../crm-lifecycle/SKILL.md) |
| Opt-in, consentimento, retenção da conversa | [`governanca-e-privacidade`](../governanca-e-privacidade/SKILL.md) |
| Bot com LLM: prompt, guardrail, custo | [`ia-aplicada`](../ia-aplicada/SKILL.md) |
| Medir conversa e conversão | [`dados-e-metricas`](../dados-e-metricas/SKILL.md) |
| Escolher BSP ou plataforma | [`stack-martech`](../stack-martech/SKILL.md) |
| Texto das mensagens no tom certo | [`redacao-editorial`](../redacao-editorial/SKILL.md) · [`identidade-de-marca`](../identidade-de-marca/SKILL.md) |

## Guard-rails

Desenhar fluxo, escrever template, estimar custo: livre. Enviar mensagem para pessoa real, submeter template, ativar bot em produção, conectar número ou BSP: pergunte antes. Nunca dispare sem opt-in registrado, nem use biblioteca não oficial — o risco é a conta da marca.
