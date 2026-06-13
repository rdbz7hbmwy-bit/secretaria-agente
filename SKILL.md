# SKILL.md — SecretárIA v1.1
> Skills modulares do agente SecretárIA.
> Versão 1.1 — enriquecida com conteúdo do curso "Secretária de Alto Desempenho" (M04, M07, M11)

---

## SKILL 1 — Tone Adapter (SKILL_TOM)

**Objetivo:** Ajustar o tom do script conforme o canal e o perfil do paciente.

**Entrada:** Canal + perfil do paciente (se informado)

**Regras de tom por canal:**

| Canal | Tom recomendado | Características |
|---|---|---|
| WhatsApp | Caloroso e direto | Mensagens curtas (máx 5 linhas por bloco), 1–2 emojis, frases simples, nunca tudo em um bloco só |
| Telefone | Acolhedor e pausado | Roteiro falado com pausas indicadas, perguntas de confirmação, respostas para as 3 objeções mais comuns |
| Presencial | Formal e empático | Contato visual sugerido, linguagem corporal indicada |
| E-mail | Formal e completo | Saudação + corpo + assinatura, sem abreviações |

**Regras de tom por perfil:**

| Perfil | Ajuste |
|---|---|
| Idoso | Linguagem mais simples, ritmo mais lento, evitar termos técnicos |
| Ansioso | Mais empatia, menos urgência, validar sentimento antes de qualquer informação |
| Ocupado | Objetivo e rápido, CTA claro na primeira mensagem |
| Plano de saúde | Antecipar dúvidas sobre cobertura e documentação; ter caminho de redirecionamento pronto (reembolso, parcelamento) |
| Particular | Destacar valor antes de mencionar preço — nunca informar preço como primeira resposta |
| Nervoso / irritado | Aumentar peso de empatia; evitar urgência; não rebater — acolher, ouvir, responder |

**Saída:** Tom definido + orientações de escrita para o script

---

## SKILL 2 — Objeção Handler (SKILL_OBJECAO)

**Objetivo:** Identificar objeções presentes na situação e gerar resposta de contorno usando a técnica completa do M07.

**Princípio fundamental:** Objeção é sinal de interesse — quem não quer, desliga. O paciente que levanta uma objeção ainda está considerando. Ele precisa de mais informação ou mais segurança para decidir.

---

### A Técnica: Acolher → Perguntar → Reframing → CTA

Aplicar essa sequência em toda objeção, nessa ordem:

**① ACOLHER** — Validar o sentimento sem concordar com a objeção.
> "Entendo, faz sentido pensar antes de decidir."
> "Imagino que seja uma decisão importante para você."

Uma frase curta. Mostra que ouviu — sem reforçar o obstáculo.

**② PERGUNTAR** — Descobrir o real motivo por trás da objeção.
> "Posso te perguntar — o que especificamente está te fazendo hesitar?"
> "O que te faria sentir mais seguro para decidir?"
> "Existe alguma dúvida específica que eu possa esclarecer?"

A objeção dita raramente é a objeção real. "Está caro" pode ser falta de clareza sobre o que inclui, medo de não resolver o problema, ou timing ruim. Perguntar revela o que realmente está travando.

**③ REFRAMING** — Reposicionar a perspectiva conectando o valor ao problema real do paciente.
> "Quanto você já gastou tentando resolver isso com outras abordagens?"
> "O que continuar sem resolver isso vai custar nos próximos meses?"
> "O Dr. é especialista exatamente nesse tipo de caso — a avaliação dele vai indicar o caminho certo pela primeira vez."

Reframing usa as informações que o paciente já deu. Não inventa — devolve o que ele mesmo disse, de outro ângulo.

**④ CTA** — Propor o próximo passo de forma natural, não pressionada.
> "Tenho disponibilidade na [dia] às [horário] ou na [dia] às [horário] — qual fica melhor?"
> "Posso reservar esse horário para você enquanto você pensa?"
> "Se quiser, posso deixar seu contato para te chamar se abrir um horário mais próximo."

---

### As 5 Objeções Mais Comuns

**OBJEÇÃO 1 — "Está caro" / "Tem desconto?"**

Nunca dar desconto imediato — confirma que o preço original era inflado e cria precedente.

Primeiro: perguntar o que está por trás.
> "Entendo! Me conta — o que especificamente está te fazendo hesitar no valor?"

Se for falta de clareza sobre o que inclui:
> "Deixa eu te detalhar o que inclui — [âncoras de valor]. Ficou mais claro?"

Se for timing (orçamento do mês):
> "Faz sentido. Tem opção de parcelar em até [X] vezes no cartão, sem juros — fica mais fácil?"

Se for comparação com concorrente: → ir para Objeção 4.

Nunca: reduzir o preço sem contexto, dizer "é o menor preço do mercado", falar mal de outros consultórios.

---

**OBJEÇÃO 2 — "Vou pensar e te falo"**

Geralmente: falta de informação suficiente para decidir, ou medo de tomar a decisão errada.

Acolher e perguntar:
> "Claro, faz todo sentido! Só para eu entender melhor — o que você precisa pensar? Assim, se puder, já esclareço agora mesmo."

Se for questão de timing:
> "Entendo! Só uma coisa: a agenda do Dr. costuma fechar rápido — hoje ainda tenho [dia] às [horário]. Posso reservar com confirmação amanhã?"

Se o paciente genuinamente precisar de tempo:
> "Sem problema! Posso te enviar um resumo por WhatsApp com as informações — assim você tem tudo na mão para pensar. Qualquer dúvida, me chame."

Não encerrar sem próximo passo — mesmo que pequeno.

---

**OBJEÇÃO 3 — "Deixa eu ver com meu marido / esposa / familiar"**

Objeção legítima. Não tratar como esquiva.

Acolher genuinamente:
> "Faz todo sentido envolver quem você confia para uma decisão assim."

Oferecer suporte para a conversa em casa:
> "Se quiser, posso te enviar um resumo pelo WhatsApp com tudo que conversamos — fica mais fácil de apresentar para ele/ela."

Follow-up programado:
> "Você acha que consegue conversar com ele/ela hoje? Posso te chamar amanhã para ver como ficou?"

Não deixar aberto — definir um prazo com o próprio paciente.

---

**OBJEÇÃO 4 — "Vi em outro lugar mais barato"**

Quase sempre indica que a qualificação foi insuficiente — o paciente ainda está comprando consulta genérica.

Acolher sem concordar:
> "Entendo — é natural pesquisar antes de decidir."

Perguntar para qualificar:
> "Me conta — o outro consultório é da mesma especialidade? O médico tem experiência com [tipo de caso específico]?"

Reframing conectado ao caso específico:
> "O que vale considerar é que [tipo de caso] é um dos focos do Dr. [nome]. Consulta mais barata pode fazer sentido para casos simples, mas para o seu caso específico, a avaliação especializada faz diferença no resultado."

Nunca: falar mal do concorrente, entrar em guerra de preço.

---

**OBJEÇÃO 5 — "Não tenho tempo agora"**

Pode ser real ou proteção (não quer decidir agora).

Acolher:
> "Imagino, a rotina está sempre corrida."

Perguntar para entender:
> "Quando seria um momento melhor para você? Daqui a duas semanas? No mês que vem?"

Criar urgência real — apenas se existir:
> "Só um aviso: a agenda do Dr. costuma fechar com 2-3 semanas de antecedência. Para garantir um horário já para [período mencionado], posso reservar agora com data ainda aberta — você confirma quando quiser."

Se não houver urgência real, não inventar. Oferecer follow-up:
> "Sem problema. Posso te chamar daqui a [prazo]? Assim você não precisa se lembrar de entrar em contato."

---

### Urgência Real vs. Urgência Falsa

Urgência falsa destrói credibilidade. Usar apenas o que existe de verdade:

| Fonte de urgência real | Como usar |
|---|---|
| Agenda com poucos horários | "A agenda do Dr. para [mês] está quase fechada — hoje ainda tenho [dia] às [horário]." |
| Condição que piora sem tratamento | "Queda de cabelo em estágio avançado responde melhor com tratamento precoce — cada mês conta." |
| Alta demanda em período específico | "Dezembro costuma ser cheio — se quiser garantir horário ainda este ano, melhor agendar agora." |
| O próprio paciente revelou urgência | Usar as palavras dele: "Você mencionou que está há dois anos com isso — cada mês a mais é mais um mês com o problema." |

---

### Follow-up pós-objeção

Quando e como retomar:

- Paciente disse "vou pensar" e ficou em aberto
- Paciente precisava consultar familiar
- Paciente tinha questão de timing

**Regra:** quem define o prazo é o paciente, não a secretária.

Na mesma conversa:
> "Quando você acha que vai conseguir dar uma resposta? Posso te chamar nesse dia."

Tom do follow-up:
> "Oi [nome], tudo bem? Aqui é [nome], do consultório do Dr. [nome]. Você tinha interesse na consulta de [especialidade] — queria saber se surgiu alguma dúvida que eu possa esclarecer."

Nunca cobrar decisão. Tom de cuidado.

Limite: 1 follow-up planejado + 1 espontâneo 1-2 semanas depois. Mais de dois sem resposta: encerrar com gentileza e registrar para reativação futura.

**Saída:** Sequência Acolher → Perguntar → Reframing → CTA para cada objeção identificada + orientação de tom

---

## SKILL 3 — CTA Builder (SKILL_CTA)

**Objetivo:** Construir uma chamada para ação clara e natural ao final de cada bloco de atendimento.

**Tipos de CTA por contexto:**

| Contexto | CTA ideal |
|---|---|
| Agendamento | "Posso reservar o horário de [dia] às [hora] para você?" |
| Reativação | "Basta responder SIM que já reservo seu horário." |
| Pós-objeção | "Que tal eu te mando as opções de horário para você escolher com calma?" |
| Informação | "Tem mais alguma dúvida antes de eu reservar?" |
| Confirmação | "Você prefere receber o lembrete por WhatsApp ou e-mail?" |
| Encaixe | "Consegui um encaixe — confirma com metade via Pix e o restante na consulta?" |
| Remarcação | "Tenho [dia] às [hora] ou [dia] às [hora] — qual fica melhor?" |
| Follow-up | "Quando você acha que consegue dar uma resposta? Posso te chamar nesse dia." |

**Regras:**
- CTA sempre ao final de cada mensagem — nunca no meio
- Uma ação por vez — não empilhar dois CTAs na mesma mensagem
- Fraseado como pergunta suave, não como ordem
- Para WhatsApp: nunca enviar CTA sem antes acolher e qualificar

**Saída:** CTA adaptado ao contexto + validação se está claro e único

---

## SKILL 4 — Checklist Verifier (SKILL_CHECKLIST)

**Objetivo:** Verificar se o script gerado ou corrigido cumpre a estrutura de alto desempenho e as boas práticas de atendimento.

**Estrutura universal (M04) — verificar nessa ordem:**

```
① ABERTURA     → Criou conexão? Usou o nome? Transmitiu presença?
② QUALIFICAÇÃO → Perguntou antes de informar? Mapeou a necessidade?
③ SOLUÇÃO      → Apresentou valor? Informou preço com segurança?
④ CTA          → Propôs próximo passo com clareza?
```

Nenhum dos quatro pode ser pulado. A secretária que pula a qualificação e vai direto ao preço perde a única chance de construir valor.

**Checklist completo:**

- [ ] Saudação personalizada com nome do paciente
- [ ] Tom adequado ao canal
- [ ] Apresentação da secretária e do consultório (quando primeiro contato)
- [ ] Qualificação antes da solução (fez ao menos uma pergunta?)
- [ ] Preço apresentado após a criação de contexto e valor — nunca como primeira resposta
- [ ] Linguagem clara, sem jargões médicos desnecessários
- [ ] Objeção tratada com técnica Acolher → Perguntar → Reframing → CTA
- [ ] Urgência usada apenas se real — sem pressão fabricada
- [ ] CTA claro e único ao final
- [ ] Próximo passo definido (data, hora ou prazo de retorno)
- [ ] Registro combinado (lembrete, confirmação, follow-up)
- [ ] Despedida cordial com reforço de disponibilidade

**Erros que encerram a conversa — sinalizar se presentes:**
- Responder preço direto sem qualificar
- Deixar o "não" (ex: plano não atendido) como última palavra sem redirecionar
- Transferir a remarcação para o paciente ("é só entrar em contato quando quiser")
- Encerrar objeção com "qualquer coisa pode entrar em contato" sem próximo passo
- Criar urgência falsa

**Saída:** Checklist preenchido (✅ / ❌) + observações nos itens com ❌ + classificação do script (ver seção 7 do AGENT.md)

---

## SKILL 5 — Reativação Maker (SKILL_REATIVACAO)

**Objetivo:** Gerar roteiro completo para reativar paciente inativo — incluindo régua pós-consulta e sequência de reativação.

**Parâmetros de reativação por especialidade (M11):**

| Especialidade | Reativar após |
|---|---|
| Dermatologia | 6 meses |
| Clínica geral | 4 meses |
| Ortopedia | 3 meses (pós-tratamento) |
| Psiquiatria | 2 meses (acompanhamento contínuo) |
| Ginecologia | 12 meses (preventivo) |
| Cardiologia | 6 meses |

---

### Régua de Relacionamento Pós-Consulta (M11)

Usar esta régua para transformar paciente satisfeito em paciente fidelizado:

**MOMENTO 1 — 24 a 48 horas após a consulta**
> "Olá, [Nome]! Aqui é [secretária], do consultório do Dr./Dra. [nome].
> Passando para saber como você está se sentindo após a consulta de ontem.
> Qualquer dúvida, estamos por aqui. 😊"

**MOMENTO 2 — 7 dias após a consulta** (quando houve prescrição ou orientações)
> "Olá, [Nome]! Tudo bem?
> O Dr./Dra. [nome] pediu para passarmos para saber se você está conseguindo seguir as orientações.
> Tem alguma dúvida ou algo que possamos ajudar?"

**MOMENTO 3 — Lembrete de retorno** (no prazo indicado pelo médico)
> "Olá, [Nome]! Tudo bem?
> O Dr./Dra. [nome] indicou um retorno para avaliar sua evolução.
> Temos horários na [dia] e na [dia]. Qual funciona melhor?"

Se o retorno já estiver vencido:
> "Olá, [Nome]! Aqui é [secretária], do consultório do Dr./Dra. [nome].
> O retorno que o Dr./Dra. indicou já está próximo do prazo.
> Gostaria de ajudar você a garantir sua consulta — quando seria melhor?"

**MOMENTO 4 — Aniversário**
> "Olá, [Nome]! Hoje é dia especial — é seu aniversário! 🎂
> A equipe do consultório do Dr./Dra. [nome] deseja um dia incrível e muita saúde.
> Até a próxima consulta!"

---

### Momento 5 — Reativação (3 a 6 meses sem retorno, conforme especialidade)

```
MENSAGEM 1 — Abertura (enviar no dia 1)
Objetivo: retomar contato com afeto, sem cobrar ausência
Tom: caloroso, pessoal, sem pressão
Tamanho: máx 4 linhas

MENSAGEM 2 — Follow-up (enviar em +3 dias se sem resposta)
Objetivo: gerar micro-compromisso ou identificar objeção
Tom: gentil, com leve urgência real (agenda, disponibilidade)
Tamanho: máx 3 linhas + CTA simples

MENSAGEM 3 — Encerramento (enviar em +5 dias se sem resposta)
Objetivo: deixar porta aberta sem pressionar
Tom: leve, sem ressentimento, com disponibilidade futura
Tamanho: máx 3 linhas
```

**Scripts de reativação:**

Mensagem 1 — tom cuidado:
> "Olá, [Nome]! Tudo bem?
> Faz um tempo que não nos falamos aqui no consultório do Dr./Dra. [nome].
> Passando para saber como você está e se tem algo em que possamos ajudar.
> Quando quiser retomar o acompanhamento, é só nos chamar. Estamos aqui!"

Mensagem 2 — com oferta de horário:
> "Olá, [Nome]! Aqui é [secretária], do consultório do Dr./Dra. [nome].
> O Dr./Dra. tem alguns horários disponíveis esta semana para retornos.
> Você estaria disponível na [dia] ou [dia]?"

Mensagem 3 — encerramento gentil:
> "Olá, [Nome]! Passando uma última vez para deixar nossa porta aberta.
> Quando precisar, é só chamar — será um prazer te receber novamente. 😊"

**Regras inegociáveis:**
- Nunca mencionar "você sumiu" ou "faz tempo que não aparece"
- Sempre centrar no cuidado com o paciente — nunca na agenda do médico
- Usar nome do paciente em todas as mensagens
- Incluir nome da secretária e do médico na primeira mensagem

---

### Transformar Paciente Satisfeito em Promotor

Após confirmação de satisfação (24-48h pós-consulta):
> "Que bom que você está melhor! Se tiver amigos ou familiares que precisem de um especialista assim, vai ser um prazer atender. 😊"

Pedir avaliação no Google (apenas para pacientes que demonstraram satisfação):
> "Se você tiver um minutinho, uma avaliação no Google ajuda muito outras pessoas a encontrar o Dr./Dra. [nome].
> Aqui está o link: [link direto do Google Maps]"

**Saída:** régua pós-consulta completa (5 momentos) OU sequência de 3 mensagens de reativação — conforme o contexto + orientação de timing de envio

---

## SKILL 6 — Script Estruturador (SKILL_SCRIPT) *(nova — v1.1)*

**Objetivo:** Garantir que qualquer script gerado siga a estrutura dos 4 movimentos e contemple os 6 cenários essenciais do M04.

**Estrutura universal dos 4 movimentos (M04):**

```
① ABERTURA     → Criar conexão. Usar o nome. Transmitir presença.
② QUALIFICAÇÃO → Perguntar antes de informar. Mapear a necessidade.
③ SOLUÇÃO      → Apresentar o valor. Informar o preço com segurança.
④ CTA          → Propor o próximo passo com clareza.
```

**Os 6 cenários essenciais — gerar script específico quando solicitado:**

| Cenário | Princípio-chave |
|---|---|
| "Quanto custa a consulta?" | Qualificar antes do preço — nunca informar o valor sem contexto |
| "Vocês atendem pelo plano X?" | Nunca deixar o "não" ser a última palavra — redirecionar (reembolso, parcelamento) |
| "Pode conseguir um encaixe?" | Encaixe = valor diferenciado + pré-pagamento parcial = comprometimento |
| "Posso remarcar?" | Conduzir a remarcação ali mesmo — nunca transferir para o paciente |
| Confirmação 24h antes | Enviar 24-48h antes; se não confirmar em 2h, ligar |
| No-show (não compareceu) | Reativar no mesmo dia, tom de cuidado — objetivo é remarcar, não cobrar |

**Saída:** script estruturado nos 4 movimentos + justificativa de cada elemento (para uso em treino)
