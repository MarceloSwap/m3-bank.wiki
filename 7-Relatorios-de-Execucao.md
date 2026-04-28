# 7. Relatórios de Execução — Resultados e Métricas

**M3 Bank** **Relatórios de Execução de Testes** **Versão:** 1.1  
**Data:** 28 de abril de 2026  
**Testador:** Marcelo Ferreira  
**Mentoria:** Turma 2 – Júlio de Lima

---

## Introdução

Esta página centraliza todos os **relatórios de execução** dos testes realizados no M3 Bank.  
Aqui você encontrará:
- Resumo consolidado de execução (métricas)
- Relatórios de execução por módulo (Manual e Automatizado)
- Status geral da saúde da API (VADER Audit)

O objetivo é fornecer visibilidade clara sobre a qualidade do software e a prontidão para o início da automação E2E.

---

## 7.1 Dashboard de Métricas Gerais (Atualizado - API Automation)

| Métrica                               | Valor Atual     | Meta           | Status     |
|--------------------------------------|-----------------|---------------|------------|
| Total de Testes Automatizados (API)  | 22              | 30+           | Em andamento |
| Taxa de Aprovação (Pass Rate API)    | 100%            | 100%          | ✅ Concluído |
| Defeitos Encontrados (Total)         | 10              | -             | -          |
| Cobertura de Requisitos (RNs API)    | 100%            | 100%          | ✅ Concluído |
| Sessões Exploratórias Realizadas     | 3               | 8+            | Em andamento |
| Horas de Teste Gastas (Total)        | 15h30           | -             | -          |

**Última atualização:** 28/04/2026

---

## 7.2 Status de Execução por Módulo (Regras de Negócio e Auditoria)

| Módulo | RNs | Testes (Auto) | Pass | Fail | Taxa de Sucesso | Status |
|---|---|---|---|---|---|---|
| **Cadastro de Contas** | RN01 | 2 | 2 | 0 | 100% | ✅ API Automatizada |
| **Autenticação e Login** | RN02 | 2 | 2 | 0 | 100% | ✅ API Automatizada |
| **Transferências** | RN03 | 2 | 2 | 0 | 100% | ✅ API Automatizada |
| **Depósitos** | RN04 | 1 | 1 | 0 | 100% | ✅ API Automatizada |
| **Pagamentos (Pix)** | RN05 | 1 | 1 | 0 | 100% | ✅ API Automatizada |
| **Extrato e Saldo** | RN06 | 1 | 1 | 0 | 100% | ✅ API Automatizada |
| **Perfil do Usuário** | RN07 | 2 | 2 | 0 | 100% | ✅ API Automatizada |
| **Auditoria API (VADER)** | AUDIT01 | 12 | 12 | 0 | 100% | ✅ Auditoria Concluída |

---

## 7.3 Relatórios de Execução Detalhados

### 7.3.1 Automação da API - Regras de Negócio (RN01 a RN07)
**Período:** 28/04/2026  
[cite_start]**Resultado:** 10 testes funcionais executados e aprovados.  
**Destaques:**
- [cite_start]**Idempotência:** Implementada limpeza cirúrgica no banco de dados via hooks `after`[cite: 750].
- [cite_start]**Segurança:** Implementação de variáveis de ambiente (.env) para proteção de credenciais do banco MySQL.
- [cite_start]**Criptografia:** Validação de armazenamento de senhas utilizando hash BCrypt.

### 7.3.2 Auditoria de Resiliência (Heurística VADER)
**Missão:** Testar a robustez não funcional da API.  
[cite_start]**Resultado:** 12 testes de segurança e contratos executados e aprovados.  
**Ganhos:**
- [cite_start]**Verbs:** Bloqueio de métodos indevidos (GET em rotas POST) retornando 404/405[cite: 796, 799].
- [cite_start]**Authorization:** Rotas protegidas exigindo token JWT (401) conforme o Swagger[cite: 803, 807, 813, 818].
- [cite_start]**Data:** Validação de tipagem (ex: impedir string em campos numéricos)[cite: 826, 831].
- [cite_start]**Errors:** Garantia de que a API trata exceções sem retornar erro 500 (Internal Server Error)[cite: 844].
- [cite_start]**Responsiveness:** Tempo de resposta dos endpoints críticos abaixo de 200ms[cite: 849].

---

## 7.4 Histórico de Execuções Manuais (Legacy)

*Os dados abaixo referem-se à primeira rodada exploratória e manual realizada antes da automação.*

- **RN01 (Autenticação - Antigo):** 27/04/2026 | [cite_start]6 Pass / 1 Fail (Módulo agora automatizado e corrigido)[cite: 56].
- **RN03 (Transferências):** 28/04/2026 | [cite_start]4 Pass / 2 Fail (Inconsistência de tokens identificada)[cite: 64].

---

## 7.5 Próximos Passos
1. Iniciar o projeto de automação E2E (Interface) utilizando **Cypress**.
2. Mapear os elementos de interface (Selectores) para o fluxo de **Cadastro (RN01)**.
3. Automatizar o Happy Path do Cadastro integrado à validação de banco de dados.

---
**Elaborado por:** Marcelo Ferreira  
**Data:** 28/04/2026