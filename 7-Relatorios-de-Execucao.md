# 7. Relatórios de Execução — Resultados e Métricas

**M3 Bank**  
**Relatórios de Execução de Testes**  
**Versão:** 1.0  
**Data:** 27 de abril de 2026  
**Testador:** Marcelo Ferreira  
**Mentoria:** Turma 2 – Júlio de Lima

---

## Introdução

Esta página centraliza todos os **relatórios de execução** dos testes realizados no M3 Bank.  
Aqui você encontrará:
- Resumo consolidado de execução (métricas)
- Relatórios de execução por módulo
- Status geral dos testes
- Evolução ao longo do tempo

O objetivo é ter visibilidade clara sobre a qualidade do software e o progresso dos testes.

---

## 7.1 Dashboard de Métricas Gerais (Atualizado)

| Métrica                              | Valor Atual     | Meta          | Status     |
|--------------------------------------|-----------------|---------------|------------|
| Total de Casos de Teste Criados      | 24              | 40+           | Em andamento |
| Casos Executados                     | 18              | -             | 75%        |
| Taxa de Aprovação (Pass Rate)        | 83%             | ≥ 95%         | ⚠️        |
| Defeitos Encontrados                 | 7               | -             | -          |
| Defeitos Críticos/Alta Severidade    | 3               | -             | ⚠️        |
| Sessões Exploratórias Realizadas     | 3               | 8+            | Em andamento |
| Cobertura de Requisitos (RNs)        | 65%             | 90%+          | Em andamento |
| Horas de Teste Gastas                | 12h30           | -             | -          |

**Última atualização:** 27/04/2026

---

## 7.2 Status de Execução por Módulo

| Módulo                    | RNs     | Casos Criados | Casos Executados | Pass | Fail | Bloqueado | Taxa de Sucesso | Status     |
|---------------------------|---------|---------------|------------------|------|------|-----------|-----------------|------------|
| Autenticação e Login      | RN01    | 7             | 7                | 6    | 1    | 0         | 86%             | ✅        |
| Transferências            | RN03    | 10            | 6                | 4    | 2    | 0         | 67%             | ⚠️        |
| Depósitos                 | RN04    | 7             | 5                | 5    | 0    | 0         | 100%            | ✅        |
| Cadastro de Contas        | RN02    | 0             | 0                | 0    | 0    | 0         | -               | Planejado  |
| Pagamentos (Pix)          | RN05    | 0             | 0                | 0    | 0    | 0         | -               | Planejado  |

---

## 7.3 Relatório de Execução Detalhado por Módulo

### 7.3.1 Autenticação e Login (RN01)

**Período de Execução:** 27 a 28/04/2026  
**Casos Executados:** 7/7  
**Resultado Geral:** 6 Pass | 1 Fail

**Observações:**
- Bloqueio após 3 tentativas falhas funcionando corretamente.
- Mensagem para campos vazios está conforme especificação.
- Ponto de melhoria: Investigar comportamento de token expirado em API.

---

### 7.3.2 Transferências (RN03) - Módulo Crítico

**Período de Execução:** 28/04/2026  
**Casos Executados:** 6/10  
**Resultado Geral:** 4 Pass | 2 Fail

**Principais Problemas Encontrados:**
- Inconsistência no pedido de token para valores > R$ 5.000,00
- Mensagem de erro do limite noturno pouco clara

**Defeitos Relacionados:** DEF-001, DEF-002

---

### 7.3.3 Depósitos (RN04)

**Período de Execução:** 28/04/2026  
**Casos Executados:** 5/7  
**Resultado Geral:** 5 Pass | 0 Fail

**Observações:**  
Módulo está estável. Depósitos dentro dos limites estão funcionando corretamente. Rollback ainda não testado em cenário de falha.

---

## 7.4 Template para Novo Relatório de Execução

Use este template sempre que finalizar uma rodada de execução:

```markdown
### Relatório de Execução - [Módulo] - [Data]

**Período:** [datas]  
**Testador:** Marcelo Ferreira

**Resumo:**
- Casos Planejados: XX
- Casos Executados: XX
- Pass: XX | Fail: XX | Bloqueado: XX
- Taxa de Sucesso: XX%

**Defeitos Encontrados:** [quantidade] (links para os defeitos)

**Observações e Riscos:**
- (I) ...
- (R) ...

**Próximos Passos:**
- ...