# Canais de mensagem por mercado

Referência da skill `marketing-conversacional`. Abra para escolher **qual canal de mensagem usar** no mercado do projeto e saber que regra de opt-in, janela e custo ele traz. O método de desenho do fluxo (um job só, saída para humano, handoff com contexto) é o mesmo em todos.

**Não é parecer jurídico, e regras de plataforma e de lei mudam**: confira a documentação oficial do canal e a lei local na data. Quando o canal é um app fechado (WhatsApp, LINE, KakaoTalk, WeChat), automação só é segura pela **API oficial** ou por provedor oficial: bot em versão web automatizada viola os termos e derruba a conta.

## Como escolher o canal

1. **Onde o público já conversa?** (`mercado.paises`, `publico.principal`). Pergunte ou meça: de onde chegam os contatos hoje, que canal os clientes pedem. Não escolha pelo canal que você acha mais moderno.
2. **O canal aceita o job?** Dúvida pré-compra e suporte aceitam qualquer um; lembrete e confirmação pedem canal com template ou notificação; qualificação longa pede canal com histórico.
3. **Quem atende?** Canal com resposta esperada em minutos exige atendente ou bot com saída para humano em horário declarado.
4. **Dá para ter opt-in registrado?** Sem prova de consentimento, o canal fica restrito a responder a quem escreveu primeiro.

## Comparação (ponto de partida; confirmar regras vigentes)

| Canal | Onde costuma dominar | Janela e template | Opt-in e lei (exemplos) | Automação oficial |
| --- | --- | --- | --- | --- |
| **WhatsApp** | Brasil, Índia, México, Indonésia, boa parte da América Latina, África, Europa | janela de atendimento de 24 h após a mensagem da pessoa; fora dela, **template aprovado** por categoria | consentimento explícito exigido pela plataforma; leis de dados (LGPD, GDPR) e de comunicação eletrônica locais | API oficial (Cloud API) ou provedor oficial (BSP) |
| **Messenger e Instagram DM** | onde a marca já tem audiência nessas redes | janela padrão de 24 h, com exceções por tipo de mensagem (confira as regras vigentes de tags e de atendimento humano) | a pessoa iniciou a conversa; lei local de dados | API da plataforma (Meta) |
| **Telegram** | Leste Europeu, Ásia Central, comunidades de cripto e tecnologia | bot só fala com quem o iniciou; não há template; canais e grupos para difusão | consentimento ao entrar; lei de dados local | Bot API oficial |
| **SMS** | EUA, Canadá, e onde não há app dominante; transacional e lembrete | sem janela, mas com **registro de remetente** em vários países (nos EUA, registro de campanha A2P/10DLC; em outros, sender ID) | EUA: consentimento prévio por escrito para marketing (TCPA) e opt-out por palavra-chave; Canadá: CASL; UE e Reino Unido: consentimento prévio (ePrivacy/PECR) | operadora ou provedor de SMS regulamentado |
| **RCS** | Android em mercados que o operaram (EUA, Europa, Índia, outros) | mensagem rica com marca verificada; regras do agente RCS | como SMS, mais regras do operador | provedor RCS oficial |
| **iMessage (Business Messaging)** | EUA, onde iPhone domina | iniciada pela pessoa (QR, botão, busca) | consentimento implícito pela iniciativa; lei local | plataforma oficial da Apple via provedor |
| **LINE** | Japão, Tailândia, Taiwan | mensagem a quem adicionou a conta oficial; planos com limite de envio | consentimento ao adicionar a conta; lei de dados local | conta oficial e Messaging API |
| **KakaoTalk** | Coreia do Sul | canal oficial com mensagens de informação e de marketing (regras separadas) | consentimento específico para marketing | provedor oficial |
| **WeChat** | China continental | conta oficial e mini programas, com regras de verificação e de conteúdo | lei chinesa de dados e de conteúdo | plataforma oficial; exige entidade local |
| **Chat no site / e-mail transacional** | qualquer mercado | sem janela externa | aviso e base legal da lei de dados | sua própria plataforma |

## Regras que valem em qualquer canal

- **Opt-in registrado** (número ou identificador, data e hora, origem, finalidade aceita, texto exibido no momento). Finalidade declarada limita o uso: consentimento para "novidades" não autoriza promoção.
- **Saída fácil e funcionando** (uma palavra, um botão), no canal.
- **Mensagem é para conversa iniciada pela pessoa ou para mensagem que ela espera.** Disparo em massa de promoção derruba a qualidade do número ou da conta, e a conta é o ativo.
- **Qualidade e denúncia** reduzem o limite de envio; recuperar é lento.
- **Custo por unidade de trabalho**: preço do canal (por conversa, mensagem ou segmento de SMS) + custo do modelo de IA por turno + provedor, comparado ao valor da conversa.
- **Horário e fuso** (`mercado.fuso`): respeite horário de silêncio local; lei de telemarketing e de SMS de vários países restringe horário de envio.
- **Sem opt-in, não dispara**; sem API oficial, não automatiza.

## Quando o público está em mais de um canal

Multicanal sem identidade única é só repetição: escolha **um** canal principal para fazer bem e registre a conversa em lugar consultável (CRM ou planilha com identidade única, ver `crm-lifecycle`) antes de prometer continuidade entre canais. Só então acrescente um segundo canal, com o mesmo modelo de contato.
