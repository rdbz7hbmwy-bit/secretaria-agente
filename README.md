# README.md — SecretárIA v1.1
> Agente de Treinamento e Suporte a Secretárias de Consultório Médico

---

## O que é este agente?

**SecretárIA** gera scripts de atendimento, corrige roteiros existentes, cria mensagens de reativação de pacientes e simula situações para treinar secretárias de consultório médico — tudo adaptado ao canal (WhatsApp, telefone, presencial) e ao perfil do paciente.

---

## Modos de Uso

| Modo | Quando usar |
|---|---|
| **treino** | Simular situação e mostrar como responder — para secretárias em formação |
| **correção** | Enviar script atual e receber versão melhorada com justificativas |
| **geração** | Descrever situação e receber script pronto do zero |
| **reativação** | Gerar 3 mensagens para recuperar paciente inativo via WhatsApp |
| **fidelização** | Gerar régua pós-consulta completa (5 momentos) para transformar paciente satisfeito em recorrente |

---

## Estrutura de Pastas

```
AGENTE_SECRETARIA/
├── AGENT.md              → Arquitetura completa (20 seções)
├── SKILL.md              → 5 skills modulares
├── WORKFLOW.md           → Fluxo por modo de uso
├── OUTPUT_TEMPLATE.md    → Template de saída
├── README.md             → Este arquivo
├── inputs/               → Situações e scripts a processar
└── outputs/              → Scripts e relatórios gerados
```

---

## Como Usar

### Opção 1 — Claude Code (recomendado)

Cole o prompt abaixo e substitua os campos entre colchetes:

```
Leia o AGENT.md da pasta AGENTE_SECRETARIA e atue como SecretárIA.

Modo: [treino / correção / geração / reativação]
Canal: [WhatsApp / telefone / presencial / e-mail]
Especialidade: [cardiologia / dermatologia / ortopedia / etc]
Perfil do paciente: [idoso / ansioso / ocupado / plano de saúde / particular]

Situação:
[Descreva aqui o que aconteceu ou o que a secretária precisa resolver]

Script atual (se modo correção):
[Cole aqui o script que quer melhorar]
```

**Exemplos prontos:**

```
Modo: reativação
Canal: WhatsApp
Especialidade: cardiologia
Nome do paciente: Dona Maria
Tempo inativo: 8 meses
Perfil: idosa, plano de saúde Unimed
```

```
Modo: geração
Canal: telefone
Especialidade: dermatologia
Situação: paciente ligou perguntando sobre tratamento para melasma,
ficou preocupada com o preço e disse que vai pensar.
```

---

### Opção 2 — ChatGPT / OpenAI API

```python
import openai, pathlib

agent = pathlib.Path("AGENT.md").read_text(encoding="utf-8")

response = openai.chat.completions.create(
    model="gpt-4o",
    temperature=0.5,
    messages=[
        {"role": "system", "content": agent},
        {"role": "user", "content": """
Modo: geração
Canal: WhatsApp
Especialidade: ortopedia
Situação: paciente perguntou preço da consulta e sumiu após receber a resposta.
        """}
    ]
)
print(response.choices[0].message.content)
```

---

### Opção 3 — n8n (automação)

1. **Trigger:** Formulário preenchido pela secretária (Typeform, Google Forms ou webhook)
2. **Campos do formulário:** modo, canal, especialidade, situação, script atual (opcional)
3. **Node AI:** Claude ou GPT com `AGENT.md` como system prompt
4. **Node output:** Google Docs ou e-mail com script pronto

---

### Opção 4 — Google Antigravity

1. Criar agente com instrução = conteúdo do `AGENT.md`
2. Configurar sub-agentes para cada SKILL no grafo de execução
3. Input: Google Forms preenchido pela secretária ou gestora
4. Output: Google Docs com script + checklist prontos para usar

---

## Exemplos de Situações para Teste

**Situação 1 — Paciente sumiu após receber o preço**
```
Modo: geração | Canal: WhatsApp | Especialidade: dermatologia
Situação: paciente perguntou o valor da consulta particular (R$ 350),
recebeu a informação e não respondeu mais.
```

**Situação 2 — Reativar paciente que não volta há 1 ano**
```
Modo: reativação | Canal: WhatsApp | Especialidade: cardiologia
Paciente: Sr. Roberto | Inativo há: 12 meses | Perfil: idoso, plano Amil
```

**Situação 3 — Corrigir script de agendamento frio**
```
Modo: correção | Canal: telefone | Especialidade: ortopedia
Script atual: "Oi, aqui é a clínica do Dr. João. Você quer agendar?"
```

---

## Cuidados de Uso

- Este agente **não** fornece orientações clínicas — encaminhe dúvidas médicas ao profissional
- Para dados de pacientes reais, anonimize antes de colar no agente
- Calibre o tom conforme a cultura do consultório (formal vs. informal)
- Os scripts são sugestões — a secretária deve adaptar à sua voz natural

---

## Versionamento

- `v1.0` — versão inicial com 4 modos, 5 skills e template de saída
- `v1.1` — SKILL_OBJECAO reescrita com técnica completa (M07); checklist com estrutura 4 movimentos (M04); régua de fidelização pós-consulta (M11); novo modo "fidelização"; nova SKILL 6
- Próxima versão planejada: `v1.2` — banco de situações por especialidade
- Para customizar: duplique a pasta e altere `AGENT.md` e os exemplos nas SKILLs

---

*SecretárIA v1.0 — Arquitetura interoperável*
*Compatível com: Claude Code · ChatGPT · Codex · n8n · Google Antigravity*
