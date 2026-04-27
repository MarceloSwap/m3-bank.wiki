# 3. Plano de Teste

**M3 Bank**  
**Plano de Teste do Projeto**  
**Versão:** 1.1  
**Data:** 27 de abril de 2026  
**Testador:** Marcelo Ferreira  
**Mentoria:** Turma 2 – Júlio de Lima  

**Baseado em:** ISO/IEC/IEEE 29119-3

---

## 1. Introdução

### 1.1 Objetivo
Este documento estabelece o plano geral de testes para o M3 Bank, definindo escopo, abordagem, recursos, cronograma, riscos e critérios de aceite para garantir a qualidade do sistema bancário.

Foco principal: **Módulo de Transferências (RN03)**, com cobertura dos principais fluxos da aplicação.

### 1.2 Referências
- [1. Regras de Negócio e Requisitos](https://github.com/MarceloSwap/m3-bank/wiki/1%E2%80%90Regras%E2%80%90de%E2%80%90Negocio)
- [2. Estratégia de Teste](https://github.com/MarceloSwap/m3-bank/wiki/2-Estrategia-de-Teste)
- Casos de Teste (ISO 29119-3)
- Relatórios de Sessão (SBTM)

---

## 2. Escopo dos Testes

**Itens a serem testados:**
- Autenticação e Login (RN01)
- Cadastro de Contas (RN02)
- Transferências (RN03 – **prioridade alta**)
- Depósitos (RN04)
- Pagamentos (Pix simulado – RN05)
- Extrato e Saldo (RN06)
- Perfil do Usuário (RN07)

**Tipos de testes:**
- Funcionais
- Validações e Limites
- Testes de Exceção
- Testes de Segurança
- Testes Exploratórios (Session-Based)
- Testes de API e E2E

**Fora do escopo atual:**
- Testes de performance
- Testes de usabilidade aprofundados
- Integrações externas reais

---

## 3. Abordagem de Teste
- Combinada: baseada em requisitos + exploratória
- Priorização por risco (Transferências = crítica)
- Técnicas: Particionamento de Equivalência, Análise de Valores Limite, Testes baseados em Risco
- Ferramentas: Cypress, Supertest, GitHub Wiki

---

## 4. Recursos
- **Testador:** Marcelo Ferreira
- **Ambiente:** Local (Docker/localhost)
- **Ferramentas:** GitHub Wiki, Cypress, Supertest, Burp Suite (segurança)

---

## 5. Cronograma (Atualizado)

| Atividade                        | Período                  | Status          |
|----------------------------------|--------------------------|-----------------|
| Análise de Requisitos            | Concluída                | ✅             |
| Plano de Teste                   | 20 a 27/04/2026          | ✅             |
| Casos de Teste (RN01, RN03, RN04)| 25/04 a 05/05/2026       | Em andamento    |
| Execução de Testes Manuais       | 28/04 a 12/05/2026       | Planejado       |
| Sessões Exploratórias            | 28/04 a 15/05/2026       | Planejado       |
| Automação E2E                    | 05 a 20/05/2026          | Planejado       |
| Relatório Final                  | 21 a 25/05/2026          | Planejado       |

---

## 6. Riscos e Mitigações

| Risco                                      | Probabilidade | Impacto | Mitigação                              |
|--------------------------------------------|---------------|---------|----------------------------------------|
| Defeitos críticos em Transferências        | Alta          | Alta    | Priorização + testes de limite e token |
| Problemas com token de autorização         | Média         | Alta    | Testes específicos de segurança        |
| Limite noturno não validado                | Média         | Média   | Testes com horário controlado          |
| Tempo para automação                       | Média         | Média   | Priorizar happy paths primeiro         |

---

## 7. Critérios de Entrada e Saída

**Entry Criteria:**
- Regras de Negócio documentadas
- Ambiente configurado
- Casos de Teste criados para RNs prioritárias

**Exit Criteria:**
- 100% dos casos de Alta prioridade executados
- Taxa de aprovação ≥ 95%
- Todos defeitos Alta/Média tratados
- Evidências e relatórios documentados

---

**Elaborado por:** Marcelo Ferreira – 27/04/2026