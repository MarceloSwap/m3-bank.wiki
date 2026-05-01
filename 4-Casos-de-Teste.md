# 4. Casos de Teste

**M3 Bank** | **ISO/IEC/IEEE 29119-3** | **Versão:** 2.0  
**Testador:** Marcelo Ferreira | **Mentoria:** Turma 2 – Júlio de Lima

---

## Tabela de Rastreabilidade Geral

| Módulo | RNs | Testes API | Testes E2E | Prioridade | Status |
|--------|-----|-----------|-----------|------------|--------|
| Cadastro de Contas | RN01 | 2 | 4 | Alta | ✅ Automatizado |
| Autenticação e Login | RN02 | 2 | 4 | Alta | ✅ Automatizado |
| Transferências | RN03 | 6 | 6 | Crítica | ✅ Automatizado |
| Depósitos | RN04 | 4 | 3 | Média | ✅ Automatizado |
| Pagamentos (Pix) | RN05 | 1 | 2 | Média | ✅ Automatizado |
| Extrato e Saldo | RN06 | 1 | 2 | Média | ✅ Automatizado |
| Perfil do Usuário | RN07 | 4 | 3 | Média | ✅ Automatizado |
| Auditoria VADER | AUDIT01 | 12 | — | Crítica | ✅ Automatizado |

**Total:** 32 testes API + 24 testes E2E = **56 testes automatizados**

---

## 4.1 Cadastro de Contas (RN01)

### Rastreabilidade

| ID | Título | Prioridade | RN | Camada | Status |
|----|--------|------------|-----|--------|--------|
| CT-RN01-API-01 | Cadastro com sucesso e saldo inicial R$ 1.000 | Alta | RN01.01, RN01.04 | API | ✅ |
| CT-RN01-API-02 | Bloquear e-mail duplicado (400) | Alta | RN01.03 | API | ✅ |
| CT-RN01-E2E-01 | Criar conta com sucesso via UI | Alta | RN01.01, RN01.05 | E2E | ✅ |
| CT-RN01-E2E-02 | Bloquear senhas divergentes | Alta | RN01.03 | E2E | ✅ |
| CT-RN01-E2E-03 | Validar senha curta — Análise de Valor Limite (< 6 chars) | Média | RN01.07 | E2E | ✅ |
| CT-RN01-E2E-04 | Exigir campos obrigatórios (Nome, E-mail, CPF, Senha) | Alta | RN01.01, RN01.02 | E2E | ✅ |

### Casos Detalhados

**CT-RN01-E2E-03 — Análise de Valor Limite (Senha)**

| Valor Testado | Esperado | Técnica |
|---------------|----------|---------|
| 5 caracteres (limite inferior inválido) | Mensagem: "Senha deve conter no mínimo 6 caracteres" | AVL |
| 6 caracteres (limite inferior válido) | Cadastro prossegue | AVL |

---

## 4.2 Autenticação e Login (RN02)

### Rastreabilidade

| ID | Título | Prioridade | RN | Camada | Status |
|----|--------|------------|-----|--------|--------|
| CT-RN02-API-01 | Login com sucesso — retorna JWT | Alta | RN02.01, RN02.06 | API | ✅ |
| CT-RN02-API-02 | Bloquear senha incorreta (401) | Alta | RN02.04 | API | ✅ |
| CT-RN02-E2E-01 | Autenticar e armazenar JWT no localStorage | Alta | RN02.02, RN02.06 | E2E | ✅ |
| CT-RN02-E2E-02 | Rejeitar e-mail não cadastrado | Alta | RN02.03 | E2E | ✅ |
| CT-RN02-E2E-03 | Rejeitar senha incorreta | Alta | RN02.04 | E2E | ✅ |
| CT-RN02-E2E-04 | Exigir campos obrigatórios | Alta | RN02.01, RN02.05 | E2E | ✅ |

---

## 4.3 Transferências (RN03)

### Rastreabilidade

| ID | Título | Prioridade | RN | Camada | Status |
|----|--------|------------|-----|--------|--------|
| CT-RN03-API-01 | Transferência com sucesso (201) | Alta | RN03.01, RN03.07 | API | ✅ |
| CT-RN03-API-02 | Valor abaixo de R$ 10,00 → 400 — AVL limite inferior | Alta | RN03.04 | API | ✅ |
| CT-RN03-API-03 | Saldo insuficiente → 400 | Alta | RN03.06 | API | ✅ |
| CT-RN03-API-04 | Conta inexistente → 400/404 | Média | RN03.01 | API | ✅ |
| CT-RN03-API-05 | Própria conta → 400 (anti-fraude) | Alta | RN03.09 | API | ✅ |
| CT-RN03-API-06 | Valor > R$ 5.000 sem token → 400 | Alta | RN03.05 | API | ✅ |
| CT-RN03-E2E-01 | Transferência manual com sucesso — modal de confirmação | Alta | RN03.01, RN03.07 | E2E | ✅ |
| CT-RN03-E2E-02 | Análise de Valor Limite — R$ 9,99 (inválido) e R$ 10,00 (válido) | Alta | RN03.04 | E2E | ✅ |
| CT-RN03-E2E-03 | Selecionar conta na lista e preencher destino automaticamente | Média | RN03.11, RN03.12 | E2E | ✅ |
| CT-RN03-E2E-04 | Exigir token de autorização para valor > R$ 5.000,00 | Alta | RN03.05 | E2E | ✅ |
| CT-RN03-E2E-05 | Limite noturno — R$ 1.000,01 às 22h00 com cy.clock() | Alta | RN03.10 | E2E | ✅ |
| CT-RN03-E2E-06 | Anti-fraude — transferência para a própria conta | Alta | RN03.09 | E2E | ✅ |

### Casos Detalhados

**CT-RN03-E2E-02 — Análise de Valor Limite (Transferência)**

| Valor Testado | Esperado | Técnica |
|---------------|----------|---------|
| R$ 9,99 (limite inferior inválido) | Mensagem: "Valor mínimo para transferência" | AVL |
| R$ 10,00 (limite inferior válido) | Modal de sucesso exibido | AVL |

**CT-RN03-E2E-04 — Token de Autorização Especial**

| Cenário | Esperado | RN |
|---------|----------|-----|
| Valor > R$ 5.000,00 sem token | Modal exibe campo de token | RN03.05 |
| Valor > R$ 5.000,00 com token `123456` | Transferência aprovada | RN03.05 |

---

## 4.4 Depósitos (RN04)

### Rastreabilidade

| ID | Título | Prioridade | RN | Camada | Status |
|----|--------|------------|-----|--------|--------|
| CT-RN04-API-01 | Depósito com sucesso (201) | Alta | RN04.01–RN04.06 | API | ✅ |
| CT-RN04-API-02 | R$ 9,99 → 400 — AVL limite inferior inválido | Alta | RN04.04 | API | ✅ |
| CT-RN04-API-03 | R$ 10.000,01 → 400 — AVL limite superior inválido | Alta | RN04.04 | API | ✅ |
| CT-RN04-API-04 | Conta inexistente → 400/404 | Alta | RN04.01 | API | ✅ |
| CT-RN04-E2E-01 | Depósito com sucesso — modal de confirmação | Alta | RN04.01, RN04.06 | E2E | ✅ |
| CT-RN04-E2E-02 | Análise de Valor Limite — R$ 9,99, R$ 10,00 e R$ 10.000,01 | Alta | RN04.04 | E2E | ✅ |
| CT-RN04-E2E-03 | Selecionar conta na lista e preencher destino automaticamente | Média | RN04.08 | E2E | ✅ |

### Casos Detalhados

**CT-RN04-E2E-02 — Análise de Valor Limite (Depósito)**

| Valor Testado | Esperado | Técnica |
|---------------|----------|---------|
| R$ 9,99 (abaixo do mínimo) | Mensagem: "Valor mínimo para depósito" | AVL |
| R$ 10.000,01 (acima do máximo) | Mensagem: "Valor máximo para depósito" | AVL |
| R$ 10,00 (limite inferior válido) | Modal de sucesso | AVL |

---

## 4.5 Pagamentos — Pix Simulado (RN05)

### Rastreabilidade

| ID | Título | Prioridade | RN | Camada | Status |
|----|--------|------------|-----|--------|--------|
| CT-RN05-API-01 | Simular pagamento PIX com sucesso (201) | Média | RN05.02, RN05.03 | API | ✅ |
| CT-RN05-E2E-01 | Exibir QR Code estático e simular pagamento | Média | RN05.01, RN05.02 | E2E | ✅ |
| CT-RN05-E2E-02 | Registrar saída no extrato após PIX | Média | RN05.03, RN06.04 | E2E | ✅ |

---

## 4.6 Extrato e Saldo (RN06)

### Rastreabilidade

| ID | Título | Prioridade | RN | Camada | Status |
|----|--------|------------|-----|--------|--------|
| CT-RN06-API-01 | Retornar extrato paginado com saldo e lançamentos | Média | RN06.01, RN06.02 | API | ✅ |
| CT-RN06-E2E-01 | Exibir saldo, paginação e filtros de período (7/15/30 dias) | Média | RN06.01, RN06.06 | E2E | ✅ |
| CT-RN06-E2E-02 | Exibir movimentações recentes com descrição na Home | Média | RN06.07 | E2E | ✅ |

---

## 4.7 Perfil do Usuário (RN07)

### Rastreabilidade

| ID | Título | Prioridade | RN | Camada | Status |
|----|--------|------------|-----|--------|--------|
| CT-RN07-API-01 | Retornar dados da conta autenticada (GET /accounts/me) | Média | RN07 | API | ✅ |
| CT-RN07-API-02 | Atualizar nome do perfil com sucesso (PUT /auth/profile) | Média | RN07.01, RN07.06 | API | ✅ |
| CT-RN07-API-03 | Senha atual incorreta → 400 com mensagem exata | Alta | RN07.03, RN07.05 | API | ✅ |
| CT-RN07-API-04 | Nome com menos de 2 caracteres → 400 | Média | RN07.02 | API | ✅ |
| CT-RN07-E2E-01 | Atualizar nome e refletir em tempo real na Home | Média | RN07.01, RN07.06 | E2E | ✅ |
| CT-RN07-E2E-02 | Validar nome mínimo de 2 caracteres | Média | RN07.02 | E2E | ✅ |
| CT-RN07-E2E-03 | Alterar senha — bloquear confirmação divergente e aceitar válida | Alta | RN07.03, RN07.04 | E2E | ✅ |

---

## 4.8 Auditoria de API — Heurística VADER (AUDIT01)

### Rastreabilidade

| ID | Título | Prioridade | Dimensão | Status |
|----|--------|------------|----------|--------|
| CT-VADER-V-01 | Bloquear GET em rota POST (/auth/login) → 404/405 | Alta | Verbs | ✅ |
| CT-VADER-V-02 | Bloquear DELETE em /auth/profile → 404/405 | Alta | Verbs | ✅ |
| CT-VADER-A-01 | PUT /auth/profile sem token → 401 + ErrorResponse | Crítica | Authorization | ✅ |
| CT-VADER-A-02 | GET /accounts/me sem token → 401 + ErrorResponse | Crítica | Authorization | ✅ |
| CT-VADER-A-03 | GET /accounts/statement sem token → 401 + ErrorResponse | Crítica | Authorization | ✅ |
| CT-VADER-A-04 | POST /transfers sem token → 401 + ErrorResponse | Crítica | Authorization | ✅ |
| CT-VADER-D-01 | POST /transfers com payload vazio → 400 + message | Alta | Data | ✅ |
| CT-VADER-D-02 | POST /payments/pix/simulate com amount string → 400 | Alta | Data | ✅ |
| CT-VADER-E-01 | POST /auth/login com credenciais inválidas → 401 | Alta | Errors | ✅ |
| CT-VADER-E-02 | PUT /auth/profile com senha atual incorreta → 400 | Alta | Errors | ✅ |
| CT-VADER-E-03 | Garantia Anti-500 — dados inválidos não geram 500 | Crítica | Errors | ✅ |
| CT-VADER-R-01 | GET /accounts/me responde em < 200ms | Média | Responsiveness | ✅ |

---

**Elaborado por:** Marcelo Ferreira  
**Baseado em:** ISO/IEC/IEEE 29119-3
