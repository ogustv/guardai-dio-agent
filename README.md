# 🛡️ GuardAI — DIO Agent Especializado em Cibersegurança

> Projeto desenvolvido para o Desafio de Projeto da [DIO](https://dio.me), especializando o **DIO Agent** para atuar como mentor defensivo de Cibersegurança e AppSec utilizando apenas arquivos Markdown.

---

## 🎯 Especialização e Objetivo

O **DIO Agent** original foi estendido para conduzir análises de vulnerabilidades como um profissional de segurança faria: em vez de responder com comandos prontos ou soluções imediatas, o agente investiga o **contexto** do ambiente primeiro, classifica o risco com critérios técnicos e orienta a correção segura.

---

## 📂 Arquivos Criados e Alterados

Todos os arquivos de configuração e comportamento do agente estão na pasta [`dio-agent-main/`](dio-agent-main/):

- **Nova Skill (roteiro do agente):** [`dio-agent-main/skills/vulnerability-analysis/SKILL.md`](dio-agent-main/skills/vulnerability-analysis/SKILL.md)
- **Documentação da Skill:** [`dio-agent-main/skills/vulnerability-analysis/README.md`](dio-agent-main/skills/vulnerability-analysis/README.md)
- **Base de Conhecimento em Segurança:** [`dio-agent-main/agent/knowledge/security-basics.md`](dio-agent-main/agent/knowledge/security-basics.md) — reúne conceitos de vulnerabilidade, ameaça, risco, **Tríade CID** (Confidencialidade, Integridade e Disponibilidade) e boas práticas defensivas (menor privilégio, defesa em camadas, validação de entradas, MFA e gestão de senhas).
- **Ajuste de Persona:** [`dio-agent-main/agent/persona.md`](dio-agent-main/agent/persona.md) — seção *Especialização em Cibersegurança* reforçando foco defensivo, ético e investigação de contexto.
- **Registro no Agente:** [`dio-agent-main/AGENTS.md`](dio-agent-main/AGENTS.md) — inclusão da base `security-basics.md` e da skill `Análise de vulnerabilidades` na tabela oficial de skills.
- **Guia do Agente:** [`dio-agent-main/README.md`](dio-agent-main/README.md) — atualização da lista de skills disponíveis.

---

## ✨ Melhoria Escolhida

Além de exigir confirmação de contexto antes de qualquer recomendação, a skill `vulnerability-analysis` foi padronizada para entregar toda análise no mesmo formato estruturado, facilitando a comparação entre casos:

1. **Falha identificada** e local da ocorrência;
2. **Tríade CID afetada** (Confidencialidade, Integridade e/ou Disponibilidade);
3. **Referência MITRE ATT&CK** (ex.: `T1190 - Exploit Public-Facing Application`);
4. **Impacto, Probabilidade e Severidade** classificados e justificados;
5. **Explicação defensiva do risco, orientação de correção e validação após mitigação**.

---

## ▶️ Como Rodar no Harness

1. Clone ou baixe este repositório para a sua máquina:
   ```bash
   git clone https://github.com/ogustv/guardai-dio-agent.git
   ```
2. Abra a subpasta **`dio-agent-main/`** (onde está o arquivo `AGENTS.md`) em qualquer harness compatível — como **Google Antigravity** (utilizado nos testes), **Hermes**, **Claude Code**, **Codex** ou **OpenCode**.
3. Converse naturalmente pedindo análise de código ou cenários de infraestrutura de laboratório.

---

## 🧪 Evidências dos Testes (Ambiente de Laboratório)

### 1. Análise de código vulnerável (`app.py` com SQL Injection)
Identificação da concatenação insegura em SQLite, classificação por CID, MITRE ATT&CK (`T1190`), Impacto/Probabilidade/Severidade e orientação para consulta parametrizada:

![Análise de vulnerabilidade no app.py](images/analise-app.png)

### 2. Validação após correção com consulta parametrizada
Nova varredura confirmando que o SQL Injection foi mitigado com uso de marcadores `?`:

![Validação da correção no app.py](images/validacao-app.png)

### 3. Análise de infraestrutura com contexto antes de comandos
Diante de um cenário de servidor Ubuntu de laboratório exposto na internet, o agente confirma o cenário e pergunta sobre serviços/portas e acesso antes de sugerir qualquer comando:

![Perguntas de contexto em cenário de servidor](images/perguntas-contexto.png)
