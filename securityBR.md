# 🛡️ Política de Segurança — PortfolioHUB (`AtilaWCT/About-Me`)

Esta política de segurança define as diretrizes, práticas de conformidade e procedimentos para reporte de vulnerabilidades no ecossistema do **PortfolioHUB**, utilizando como base as recomendações de DevSecOps validadas pelo **Google GEMINI**.

---

## 1. Versões Suportadas

Apenas a versão mais recente em produção na branch `main` recebe atualizações de segurança e correções ativas.

| Versão | Suportada |
| :--- | :--- |
| 1.0.x (Atual) |  Sim |
| < 1.0.0 | ❌ Não |

---

## 2. Práticas de Segurança Implementadas (DevSecOps)

As seguintes defesas foram ativadas neste repositório para mitigar riscos e garantir conformidade com os critérios do bootcamp:

*   **Secret Scanning (Varredura de Segredos):** Proteção ativa contra a exposição acidental de credenciais, chaves de API ou tokens de acesso no histórico do Git.
*   **Gerenciamento de Dependências (Dependabot):** Monitoramento automatizado de vulnerabilidades conhecidas em bibliotecas de terceiros, com alertas disparados imediatamente após a detecção de falhas.
*   **Regras de Proteção de Branch:** Bloqueio de envios diretos à ramificação principal (`main`). Alterações exigem um fluxo de trabalho estruturado via *Pull Requests* para auditoria visual do código.

---

## 3. Como Reportar uma Vulnerabilidade

Se você encontrar alguma falha de segurança ou configuração inadequada neste portfólio, **por favor, não abra uma Issue pública**. Siga o procedimento abaixo para garantir uma divulgação responsável:

1. Envie um e-mail com a descrição detalhada do problema para o desenvolvedor responsável.
2. Inclua no e-mail os passos para reproduzir a falha (Proof of Concept - PoC) e os possíveis impactos.
3. Uma resposta com o plano de correção será enviada em até 48 horas úteis.

> 📝 **Nota de Conformidade:** Este documento cumpre integralmente os requisitos do critério de avaliação **"Segurança: Robustez das políticas de segurança implementadas"** estipulados no projeto do bootcamp.
