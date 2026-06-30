---
name: flow-risk-analysis
description: >
  Metodologia de análise de risco para funcionalidades de sistemas modernizados.
  Baseada na Fórmula Clássica do Risco (IEEE 829 / ISO/IEC/IEEE 29119): RE = P × I.
  Fornece escalas de Probabilidade e Impacto, classificação de risco e templates de output.
---

# Flow Risk Analysis — Metodologia e Templates

> **Norma de referência**: IEEE 829 (Standard for Software Test Documentation) · ISO/IEC/IEEE 29119 (International Standard for Software Testing)
> **Fórmula**: RE (Risk Exposure) = P (Probabilidade de Falha) × I (Impacto da Falha)

Esta skill define a metodologia aplicada pelo agente `flow-risk-analysis` para analisar qualquer sistema processado pelo flow-analyzer. Todos os artefatos são rastreáveis às normas IEEE 829 e ISO/IEC/IEEE 29119.

---

## Fórmula Clássica do Risco (IEEE 829 / ISO 29119)

> **RE = P × I** — escala 1–25

Ambos os eixos são avaliados de forma **independente** em escala de 1 a 5.

---

## Escala de Probabilidade (P)

| Valor | Nível | Critério objetivo |
|---|---|---|
| 1 | Muito Baixa | Leitura simples (GET), sem lógica condicional, sem integrações externas |
| 2 | Baixa | 1–2 regras de negócio simples, sem calls a procedures |
| 3 | Média | 3–5 regras de negócio ou 1 integração com procedure/sistema externo |
| 4 | Alta | Múltiplas regras condicionais ou 2+ integrações encadeadas |
| 5 | Muito Alta | Lógica fiscal/tributária complexa, múltiplas procedures, vigências com datas críticas |

---

## Escala de Impacto (I)

| Valor | Nível | Critério objetivo |
|---|---|---|
| 1 | Muito Baixo | Dado auxiliar ou de configuração sem impacto financeiro ou transacional |
| 2 | Baixo | Impacto localizado em uma única funcionalidade |
| 3 | Médio | Impacto em um módulo ou processo de negócio |
| 4 | Alto | Impacto financeiro direto ou afeta múltiplos módulos do sistema |
| 5 | Muito Alto | Impacto irreversível: dado fiscal, tributário ou operação sem possibilidade de rollback |

---

## Classificação do Risco

```
RE = P × I   (escala: 1–25)
```

| Risk Exposure (RE) | Nível | Cobertura de testes recomendada (ISO 29119) |
|---|---|---|
| 1 – 6   | 🟢 BAIXO | Smoke test — verifica execução sem erro |
| 7 – 14  | 🟡 MÉDIO | Fluxo principal + validação da RN mais crítica |
| 15 – 25 | 🔴 ALTO  | Fluxo principal + todas as validações + caso de borda |

---

## Template: `risk-analysis.md`

```markdown
# Análise de Risco — {Nome do Sistema}

**Gerado em**: {data}
**Sistema**: {Nome do Sistema}
**Total de funcionalidades analisadas**: {N}
**Metodologia**: Fórmula Clássica do Risco — IEEE 829 / ISO/IEC/IEEE 29119 (RE = P × I)

> Revise os valores de P e I com conhecimento de negócio antes de usar esta matriz
> para priorização de testes. Riscos de negócio não evidentes na spec devem ser
> ajustados manualmente.

---

## Metodologia Aplicada

- **P (Probabilidade de Falha)**: 1–5 — complexidade das regras e integrações
- **I (Impacto da Falha)**: 1–5 — dano ao negócio em caso de falha
- **RE = P × I**: 1–25 → BAIXO (1–6) · MÉDIO (7–14) · ALTO (15–25)

---

## Matriz de Risco

| ID | Funcionalidade | Operações | P | I | RE | Risco | Justificativa |
|---|---|---|---|---|---|---|---|
| FUNC-001 | {Nome} | GET | 1 | 1 | 1 | 🟢 BAIXO | Leitura simples |
| FUNC-002 | {Nome} | INSERT/UPDATE | {p} | {i} | {re} | {nível} | {motivo} |
| ... | | | | | | | |

---

## Resumo

| Nível | Quantidade | % do total |
|---|---|---|
| 🔴 ALTO  | N | X% |
| 🟡 MÉDIO | N | X% |
| 🟢 BAIXO | N | X% |
| **Total** | **N** | **100%** |

---

## Recomendação de Cobertura de Testes

Conforme ISO/IEC/IEEE 29119, a cobertura deve ser proporcional ao risco:

- **🔴 ALTO**: fluxo principal + todas as validações das RNs + 1 caso de borda
- **🟡 MÉDIO**: fluxo principal + validação da RN mais crítica
- **🟢 BAIXO**: smoke test — verifica execução sem erro e exibição de dados
```

---

## Guia de Apoio para Atribuição de P e I

### Para determinar P:
- Apenas leitura (GET) → P ≤ 2
- Escrita com até 2 RNs → P = 2–3
- Escrita com 3–5 RNs ou 1 procedure → P = 3–4
- Escrita com 5+ RNs ou 2+ procedures → P = 4–5
- Dados fiscais/tributários com múltiplas vigências → P = 5

### Para determinar I:
- Dados auxiliares sem impacto transacional → I = 1–2
- Configuração usada por outros módulos → I = 3
- Operação financeira com efeito em relatórios/cálculos → I = 4
- Operação irreversível ou dado fiscal/tributário → I = 5

---

## Notas para Ajuste Manual

Os seguintes tipos de risco **não são capturáveis automaticamente** — revise com o time:

1. **Configurações globais**: parâmetros que afetam todo o sistema têm impacto maior que o calculado automaticamente — considere elevar I manualmente
2. **Operações irreversíveis**: DELETE em cascata ou fechamento de período — verifique se I = 5 foi aplicado corretamente
3. **Dados fiscais/tributários em vigor**: erros afetam obrigações legais — prioridade máxima de teste, independente do RE calculado
