# Contexto do projeto — campos usados por `marketing-conversacional`

Lidos de `CONTEXTO-DO-PROJETO.md` (ou do caminho em `CONTEXTO_PROJETO`). Modelo completo em `_contrato/CONTEXTO-DO-PROJETO.modelo.md`. Campo ausente: pergunte só o que a tarefa atual exige e ofereça gravar. Não grave token de API nem número de cliente aqui.

| Campo | Para que serve aqui | Exemplo neutro | Obrigatório? |
| --- | --- | --- | --- |
| `mercado.paises`, `mercado.idioma` | escolhe o canal de mensagem e a língua do fluxo | México, es-MX | sim |
| `mercado.fuso` | horário de atendimento e de envio | America/Mexico_City | recomendado |
| `mercado.jurisdicao_privacidade` | base legal do contato e lei de comunicação eletrônica | GDPR; LGPD; CCPA/CPRA + TCPA | sim |
| `publico.principal` | onde ele já conversa e que tom usar | "donos de clínica, 35-55 anos" | recomendado |
| `canais.ativos`, `canais.crm` | canais já usados e onde a conversa vira registro | WhatsApp, e-mail; HubSpot | recomendado |
| `oferta.preco_e_modelo` | o que o bot pode e não pode responder (preço indefinido = passagem para humano) | assinatura mensal | recomendado |
| `operacao.automacao` | onde o fluxo roda | n8n, Make, Zapier | opcional |
| `operacao.aprovacao`, `operacao.regras_do_projeto` | quem aprova envio, template e ativação | "responsável de marketing" | recomendado |
| `conversacional.canais_de_mensagem` | canais em uso ou candidatos, por prioridade | "WhatsApp (principal), Instagram DM" | **sim** |
| `conversacional.numero_e_provedor` | número, provedor oficial (BSP) e estado de aprovação (sem credenciais) | "nenhum em operação" | recomendado |
| `conversacional.registro_de_duvidas` | onde estão as perguntas reais que chegam (fonte do passo 2 do fluxo) | planilha de DMs | recomendado |
| `conversacional.quem_atende` | quem recebe o handoff e em que horário | "fundador, 9h-18h" | recomendado |
| `conversacional.jobs_candidatos` | jobs do bot neste negócio | dúvida pré-compra; retomada de carrinho; suporte | recomendado |
| `conversacional.templates_de_automacao` | acervo de templates de automação, com contagem por tipo | "n8n: WhatsApp 6, chatbots 44" | opcional |

## Sem o campo

- Sem `conversacional.canais_de_mensagem`: use [`canais-de-mensagem-por-mercado.md`](canais-de-mensagem-por-mercado.md) e pergunte onde o público conversa; **não assuma WhatsApp**.
- Sem `conversacional.registro_de_duvidas`: o passo "as 10 perguntas reais" **não tem fonte**; as objeções das fichas de persona são inferidas, não ouvidas. Diga isso e ofereça montar o registro (copiar as 30 últimas mensagens recebidas) antes de desenhar intents.
- Sem base legal e consentimento por escrito: não há opt-in a registrar; o fluxo só responde a quem escreve primeiro.
- Sem `oferta.preco_e_modelo`: pergunta sobre preço, cobrança, plataforma ou garantia é **passagem para humano**, nunca resposta do bot.
- Sem `conversacional.quem_atende`: não ative handoff; declare o horário de atendimento no fluxo.
- Sem `canais.crm`: escolha **um** canal para fazer bem e registre a conversa em lugar consultável antes de prometer continuidade entre canais.

## Como o projeto usa a skill (a preencher)

### Estado do canal (data da última conferência)

| O quê | Estado | Fonte |
| --- | --- | --- |
| Canal, número, provedor oficial | | |
| CRM ou lugar consultável para a conversa | | |
| Base legal e consentimento por escrito | | |
| Registro das dúvidas que chegam | | |
| Preço, cobrança, plataforma, garantia (o que o bot pode dizer) | | |
| Quem atende o handoff | | |
| UTM de link para o canal | confira o par no `padrao-de-utm` (ex.: mídia `group` ou `broadcast` pode cair em Unassigned no GA4; use `social`) | `padrao-de-utm` |

### Jobs candidatos

Os jobs sustentáveis são os que o dado atual sustenta: dúvida sobre a oferta antes da compra (o único possível sem CRM), retomada de carrinho abandonado (depende de checkout medido) e suporte a cliente (depende da plataforma de entrega). Registre os seus.

### Personalização: exemplos para adaptar

| Aceitável (o que a pessoa fez com você) | Desconfortável (o que você descobriu sobre ela) |
| --- | --- |
| "você usou a calculadora X" | "vimos que você visitou 7 páginas ontem às 23h" |
| "o módulo em que você parou" | dado inferido de terceiro, sem origem declarada |
| nome e tema de interesse declarado | localização precisa, dispositivo, comportamento minuto a minuto |

### Templates de automação

Se há acervo de templates de automação, procure antes de desenhar (por exemplo, `grep -in "whatsapp\|chatbot\|telegram" <índice-do-acervo> | head -30`). ⚠️ Antes de adaptar qualquer um, confira o nó/conector do canal que ele usa: só API oficial ou provedor oficial.

### Apoio instalado

Skill de chatbot de suporte (pipeline de NLU, 10 a 15 intents centrais, meta de contenção de 60 a 70%): escrita para **suporte**; para aquisição e qualificação vale o método desta skill.

## Regra de guarda

Enviar mensagem para pessoa real, submeter template à plataforma, ativar bot em produção, conectar número ou provedor: pergunta antes (`operacao.regras_do_projeto`). Disparo sem opt-in registrado e biblioteca não oficial: não acontecem.
