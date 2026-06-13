# WORKFLOW.md — SecretárIA v1.0
> Fluxo completo de execução por modo de uso.

---

## Diagrama Geral

```
[ENTRADA]
  Situação + Modo + Canal + (Especialidade) + (Script atual) + (Perfil paciente)
    |
    v
[VALIDAÇÃO]
  Modo informado? ──NÃO──> Perguntar: treino / correção / geração / reativação
  Canal informado? ─NÃO──> Assumir WhatsApp como padrão
    |
    v
[DESVIO POR MODO]
    |
    |── treino ──────────────────────────────────────────────> [FLUXO A]
    |── correção ────────────────────────────────────────────> [FLUXO B]
    |── geração ─────────────────────────────────────────────> [FLUXO C]
    └── reativação ──────────────────────────────────────────> [FLUXO D]
```

---

## FLUXO A — Modo Treino

```
1. Gerar situação fictícia realista para o contexto informado
2. Exibir situação ao usuário como "caso de treinamento"
3. (Opcional) Pedir que a secretária escreva sua resposta
4. Gerar script modelo completo
5. Executar SKILL_CHECKLIST no script modelo
6. Exibir: situação → script modelo → checklist → "Por que funciona"
```

**Saída:** Caso de treino + script modelo + checklist + explicação didática

---

## FLUXO B — Modo Correção

```
1. Receber script atual da secretária
2. Executar SKILL_TOM → avaliar adequação do tom ao canal
3. Executar SKILL_OBJECAO → identificar objeções não tratadas
4. Executar SKILL_CTA → verificar presença e qualidade do CTA
5. Executar SKILL_CHECKLIST → mapear itens cumpridos e ausentes
6. Gerar versão corrigida do script
7. Exibir: script original → versão corrigida → diferenças → pontuação
```

**Saída:** Script original + versão corrigida + análise comparativa + score

---

## FLUXO C — Modo Geração

```
1. Analisar situação descrita
2. Executar SKILL_TOM → definir tom conforme canal e perfil
3. Executar SKILL_OBJECAO → antecipar objeções prováveis
4. Gerar script em blocos:
   → Abertura (saudação + identificação)
   → Desenvolvimento (informação + empatia + objeção se houver)
   → Fechamento (CTA claro)
   → Pós (combinado de retorno)
5. Executar SKILL_CTA → validar e refinar o CTA
6. Executar SKILL_CHECKLIST → verificação final
7. Entregar script pronto + checklist
```

**Saída:** Script completo por blocos + checklist de boas práticas

---

## FLUXO D — Modo Reativação

```
1. Receber: nome do paciente + especialidade + tempo de inatividade + canal
2. Executar SKILL_TOM → tom caloroso, sem pressão
3. Executar SKILL_REATIVACAO → gerar 3 mensagens com timing
4. Executar SKILL_CTA → validar CTA de cada mensagem
5. Executar SKILL_CHECKLIST → verificação final
6. Entregar: 3 mensagens prontas + cronograma de envio
```

**Saída:** 3 mensagens de reativação + orientação de timing + checklist

---

## Variáveis de Contexto

| Variável | Descrição | Padrão |
|---|---|---|
| `{{MODO}}` | treino / correção / geração / reativação | obrigatório |
| `{{CANAL}}` | WhatsApp / telefone / presencial / e-mail | WhatsApp |
| `{{ESPECIALIDADE}}` | especialidade médica do consultório | genérico |
| `{{PERFIL_PACIENTE}}` | descrição do perfil do paciente | não especificado |
| `{{SCRIPT_ATUAL}}` | script atual (para modo correção) | vazio |
| `{{NOME_PACIENTE}}` | nome do paciente (para reativação) | "paciente" |
| `{{TEMPO_INATIVO}}` | quanto tempo sem contato | não especificado |

---

## Adaptação por Plataforma

### Claude Code
```
Leia o AGENT.md e atue como SecretárIA.
Modo: {{MODO}}
Canal: {{CANAL}}
Especialidade: {{ESPECIALIDADE}}
Situação: [descreva aqui]
```

### OpenAI / Codex
```python
response = client.chat.completions.create(
    model="gpt-4o",
    temperature=0.5,
    messages=[
        {"role": "system", "content": open("AGENT.md").read()},
        {"role": "user", "content": f"Modo: {modo}\nCanal: {canal}\nSituação: {situacao}"}
    ]
)
```

### n8n
- Trigger: Formulário de coleta de situação preenchido pela secretária
- Node 1: Extrair campos (modo, canal, situação, especialidade)
- Node 2: AI Agent com AGENT.md como system prompt
- Node 3: Salvar script no Google Docs ou enviar por e-mail

### Google Antigravity
- Instrução = AGENT.md
- Sub-agentes = uma SKILL por nó do grafo
- Input = Google Forms com campos: modo, canal, especialidade, situação
- Output = Google Docs com script + checklist

---

## Tratamento de Erros

| Situação | Ação |
|---|---|
| Modo não informado | Perguntar antes de prosseguir |
| Situação muito vaga | Solicitar mais detalhes: "O paciente perguntou o quê exatamente?" |
| Script atual ausente (modo correção) | Solicitar o script antes de continuar |
| Conteúdo clínico detectado | Indicar que este agente não substitui orientação médica |
