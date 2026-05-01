# 7. Relatórios de Execução — Resultados e Métricas

**M3 Bank** | **Versão:** 3.0  
**Testador:** Marcelo Ferreira | **Mentoria:** Turma 2 – Júlio de Lima

---

## 7.1 Dashboard Consolidado

| Camada | Arquivo | Testes | Pass | Fail | Taxa |
|--------|---------|--------|------|------|------|
| API — RN01 | RN01-cadastro.spec.js | 2 | 2 | 0 | 100% |
| API — RN02 | RN02-login.spec.js | 2 | 2 | 0 | 100% |
| API — RN03 | RN03-transferencia.spec.js | 6 | 6 | 0 | 100% |
| API — RN04 | RN04-deposito.spec.js | 4 | 4 | 0 | 100% |
| API — RN05 | RN05-pix.spec.js | 1 | 1 | 0 | 100% |
| API — RN06 | RN06-extrato.spec.js | 1 | 1 | 0 | 100% |
| API — RN07 | RN07-perfil.spec.js | 4 | 4 | 0 | 100% |
| Auditoria VADER | VADER-api.spec.js | 12 | 12 | 0 | 100% |
| E2E — RN01 | RN01-cadastro.cy.js | 4 | 4 | 0 | 100% |
| E2E — RN02 | RN02-login.cy.js | 4 | 4 | 0 | 100% |
| E2E — RN03 | RN03-transferencia.cy.js | 6 | 6 | 0 | 100% |
| E2E — RN04 | RN04-deposito.cy.js | 3 | 3 | 0 | 100% |
| E2E — RN05 | RN05-pix.cy.js | 2 | 2 | 0 | 100% |
| E2E — RN06 | RN06-extrato.cy.js | 2 | 2 | 0 | 100% |
| E2E — RN07 | RN07-perfil.cy.js | 3 | 3 | 0 | 100% |
| **TOTAL** | | **56** | **56** | **0** | **100%** |

> ⚠️ O cenário de limite noturno (TC-RN03-005) usa `cy.clock()` para simular 22h00. Em CI/CD, o horário do servidor pode interferir — recomenda-se isolar esse teste com a tag `@noturno` se necessário.

---

## 7.2 Cobertura por Regra de Negócio

| RN | Módulo | Cenários cobertos | Cenários pendentes |
|----|--------|------------------|--------------------|
| RN01 | Cadastro | RN01.01–07 | — |
| RN02 | Login | RN02.01–06 | RN02.06 (brute force — manual) |
| RN03 | Transferências | RN03.01–07, RN03.09–12 | RN03.08 (rollback — manual) |
| RN04 | Depósitos | RN04.01–06, RN04.08 | RN04.07 (rollback — manual) |
| RN05 | Pix | RN05.01–03 | — |
| RN06 | Extrato | RN06.01–02, RN06.04, RN06.06–07 | RN06.03, RN06.05 (visual — manual) |
| RN07 | Perfil | RN07.01–06 | — |

---

## 7.3 Novos Cenários Implementados (v3.0)

### API — RN03 Transferências (expandido de 1 → 6 testes)

| CT | Cenário | Técnica |
|----|---------|---------|
| CT-RN03-API-01 | Transferência com sucesso (201) | Happy Path |
| CT-RN03-API-02 | Valor abaixo de R$ 10,00 → 400 | AVL — limite inferior inválido |
| CT-RN03-API-03 | Saldo insuficiente → 400 | Particionamento de Equivalência |
| CT-RN03-API-04 | Conta inexistente → 400/404 | Particionamento de Equivalência |
| CT-RN03-API-05 | Própria conta → 400 (anti-fraude) | Regra de Negócio |
| CT-RN03-API-06 | Valor > R$ 5.000 sem token → 400 | Regra de Negócio |

### API — RN04 Depósitos (expandido de 1 → 4 testes)

| CT | Cenário | Técnica |
|----|---------|---------|
| CT-RN04-API-01 | Depósito com sucesso (201) | Happy Path |
| CT-RN04-API-02 | R$ 9,99 → 400 | AVL — limite inferior inválido |
| CT-RN04-API-03 | R$ 10.000,01 → 400 | AVL — limite superior inválido |
| CT-RN04-API-04 | Conta inexistente → 400/404 | Particionamento de Equivalência |

### API — RN07 Perfil (expandido de 2 → 4 testes)

| CT | Cenário | Técnica |
|----|---------|---------|
| CT-RN07-API-01 | GET /accounts/me → 200 | Happy Path |
| CT-RN07-API-02 | Atualizar nome → 200 | Happy Path |
| CT-RN07-API-03 | Senha atual incorreta → 400 | Segurança |
| CT-RN07-API-04 | Nome < 2 chars → 400 | AVL |

### E2E — RN03 Transferências (expandido de 4 → 6 testes)

| CT | Cenário | Técnica |
|----|---------|---------|
| TC-RN03-001 | Transferência manual com sucesso | Happy Path |
| TC-RN03-002 | AVL R$ 9,99 e R$ 10,00 | AVL |
| TC-RN03-003 | Selecionar conta na lista | Usabilidade |
| TC-RN03-004 | Token para valor > R$ 5.000 | Segurança |
| TC-RN03-005 | Limite noturno com `cy.clock()` | Controle de Tempo |
| TC-RN03-006 | Anti-fraude — própria conta | Regra de Negócio |

---

## 7.4 Destaques Técnicos

- **Isolamento de dados:** cada spec cria e remove seus próprios usuários via `before`/`after` com MySQL direto.
- **Limite noturno:** `cy.clock()` simula 22h00 sem depender do horário real do sistema.
- **Anti-fraude:** teste usa a própria sessão do usuário logado como destino da transferência.
- **AVL documentada:** todos os valores de fronteira estão nos fixtures `usuarios.json` e nos `.feature` BDD.
- **BDD:** 7 arquivos `.feature` em `packages/tests/api/tests/bdd/` prontos para integração com Cucumber.js.

---

## 7.5 Defeitos em Aberto

| ID | Módulo | Severidade | Impacto nos Testes |
|----|--------|------------|-------------------|
| DEF-001 | Transferências | Alta | Token inconsistente — coberto em TC-RN03-004 |
| DEF-002 | Transferências | Média | Mensagem limite noturno — coberto em TC-RN03-005 |
| DEF-003 | Depósitos | Média | Mensagem de erro fora do padrão |
| DEF-004 | Segurança (BOLA/IDOR) | Crítica | `GET /accounts` expõe dados de terceiros |
| DEF-005 | Swagger | Média | Omissão de 400/401 na documentação |
| DEF-006 | Perfil | Baixa | Campo `confirmNewPassword` fantasma no contrato |

Detalhes em [6. Reporte de Defeitos](6-Reporte-de-Defeitos).

---

**Elaborado por:** Marcelo Ferreira  
**Última atualização:** Maio de 2026
