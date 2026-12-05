# marketing-conversacional

> Skill para agentes de IA (Claude Code, Codex, Antigravity e outros que leem `SKILL.md`) · grupo **Marketing e vendas**
> Autor: **Dionatha Rodrigues - Club Martech** · licença MIT

Marketing conversacional em apps de mensagem (WhatsApp, Messenger, Instagram DM, Telegram, SMS, LINE e outros, conforme o mercado): opt-in, janela de atendimento, template aprovado, cobrança, provedor oficial, chatbot com um job só e saída para humano, passagem para atendente com contexto, multicanal vs omnicanal, limite da personalização.

**Quando usar.** Use para "WhatsApp", "chatbot", "fluxo conversacional", "omnicanal", "template de mensagem", "BSP", "passar para atendente".

**Quando não usar.** NÃO use para bot de suporte com NLU (`cs-chatbot-design`), handoff de sessão (`handoff-sessao`), sequência de e-mail (`emails`), o anúncio (`ad-creative`) nem a automação técnica (`automacoes-integracoes`).

Funciona para qualquer empresa, nicho, mercado e país: o que é do seu negócio vem da configuração abaixo,
não do texto da skill.

## Como usar

1. Diga o país, o canal que o público já usa e se existe opt-in registrado.
2. Peça o desenho da conversa ou a escolha do canal; a skill confere a regra do canal no mercado.
3. Valide preços e janelas de atendimento na documentação oficial do canal na data.
4. Nenhum disparo acontece sem opt-in registrado.

## Exemplo

**Pedido ao agente:**

> Tenho uma loja online em Angola e quero mandar avisos de pedido e recuperar carrinhos por mensagem. Qual canal e como estruturar?

**O que você recebe:**

Comparação de canais pelo uso real no mercado e pela regra de cada um.
Fluxo: aviso de pedido (transacional), lembrete de carrinho (só com opt-in) e atendimento humano para dúvida.
Templates a submeter, texto do opt-in e custo por unidade de trabalho a calcular com o preço atual do provedor.

## O que vem no repositório

```
SKILL.md
references/
  canais-de-mensagem-por-mercado.md
  contexto-do-projeto.md
  interface.md
  whatsapp-business-api.md
```

## Configuração

## Contexto do projeto

A skill se adapta ao seu negócio, mercado e país pelo arquivo `CONTEXTO-DO-PROJETO.md` na raiz do projeto
(ou o caminho em `CONTEXTO_PROJETO`). O modelo completo vem neste repositório
(`CONTEXTO-DO-PROJETO.modelo.md`); a skill lê só os campos abaixo. Se faltar algum, o agente pergunta só o que
a tarefa precisa e oferece gravar — nunca inventa.

| Campo | O que é / exemplo |
| --- | --- |
| `mercado.paises` | ex.: Brasil; Portugal; México; Estados Unidos |
| `mercado.idioma` | ex.: pt-BR, pt-PT, es-MX, en-US |
| `mercado.fuso` | ex.: America/Sao_Paulo, Europe/Lisbon |
| `mercado.jurisdicao_privacidade` | ex.: LGPD, GDPR, CCPA/CPRA, nenhuma específica |
| `publico.principal` | quem compra/usa, em uma frase |
| `canais.ativos` | site, blog, e-mail, Instagram, LinkedIn, YouTube, WhatsApp, comunidade, mídia paga… |
| `canais.crm` | ex.: HubSpot, Pipedrive, Salesforce, planilha |
| `oferta.preco_e_modelo` | assinatura, venda única, serviço, freemium… |
| `operacao.automacao` | ex.: n8n, Make, Zapier |
| `operacao.aprovacao` | quem aprova antes de publicar |
| `operacao.regras_do_projeto` | arquivo de regras/guardrails do projeto, se houver |
| `conversacional.canais_de_mensagem` | ver `references/contexto-do-projeto.md` da skill |
| `conversacional.numero_e_provedor` | ver `references/contexto-do-projeto.md` da skill |
| `conversacional.registro_de_duvidas` | ver `references/contexto-do-projeto.md` da skill |
| `conversacional.quem_atende` | ver `references/contexto-do-projeto.md` da skill |
| `conversacional.jobs_candidatos` | ver `references/contexto-do-projeto.md` da skill |
| `conversacional.templates_de_automacao` | ver `references/contexto-do-projeto.md` da skill |

Detalhes, exemplos e o que acontece sem cada campo: `references/contexto-do-projeto.md` dentro da skill.

### Variáveis de ambiente

Esta skill **não lê variável de ambiente**.

## Requisitos

Nenhum programa extra: a skill é método em Markdown que o agente lê e aplica.

## Instalação

```bash
gh repo clone clubmartech/skill-marketing-conversacional
cd skill-marketing-conversacional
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
2. O agente deve carregar a skill `marketing-conversacional` (no Claude Code, `/skills` lista as instaladas).


## Skills relacionadas

Da mesma suíte (cada uma tem repositório próprio e todas estão em [`Skills`](https://github.com/clubmartech/Skills)). Sem elas, esta skill funciona e só não encaminha:

- [`automacoes-integracoes`](https://github.com/clubmartech/skill-automacoes-integracoes)
- [`crm-lifecycle`](https://github.com/clubmartech/skill-crm-lifecycle)
- [`dados-e-metricas`](https://github.com/clubmartech/skill-dados-e-metricas)
- [`governanca-e-privacidade`](https://github.com/clubmartech/skill-governanca-e-privacidade)
- [`ia-aplicada`](https://github.com/clubmartech/skill-ia-aplicada)
- [`identidade-de-marca`](https://github.com/clubmartech/skill-identidade-de-marca)
- [`padrao-de-utm`](https://github.com/clubmartech/skill-padrao-de-utm)
- [`redacao-editorial`](https://github.com/clubmartech/skill-redacao-editorial)
- [`roteador-de-skills`](https://github.com/clubmartech/skill-roteador-de-skills)
- [`stack-martech`](https://github.com/clubmartech/skill-stack-martech)

---

**Autor:** Dionatha Rodrigues - Club Martech · [clubmartech.com.br](https://clubmartech.com.br) · Licença [MIT](LICENSE): use, adapte e redistribua mantendo o aviso de copyright.
