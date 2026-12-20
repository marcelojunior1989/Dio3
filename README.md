# Dio3
Projeto GuardAI desenvolvido com base no repositório digitalinnovationone/dio-agent, especializando o agente para atuar como mentor defensivo de Cibersegurança e AppSec.

Principais entregas:
- Nova skill em skills/vulnerability-analysis/ (SKILL.md e README.md) com roteiro consultivo em etapas: coleta obrigatória de contexto antes de agir, análise defensiva, mapeamento no MITRE ATT&CK e orientação de correção/validação.
- Base de conhecimento em agent/knowledge/security-basics.md cobrindo vulnerabilidade, ameaça, risco, tríade CIA (Confidencialidade, Integridade e Disponibilidade) e boas práticas defensivas.
- Ajustes em agent/persona.md (papel consultivo do GuardAI) e na tabela de skills do AGENTS.md.
- Código de laboratório app.py demonstrando SQL Injection por concatenação de string e a versão corrigida com consulta parametrizada.
- Melhoria aplicada: saída padronizada em tabela fixa (Ativo, Vulnerabilidade, MITRE ATT&CK, Pilar CIA, Probabilidade, Impacto e Severidade Final) para facilitar a comparação entre diferentes cenários.
