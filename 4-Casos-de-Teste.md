# 4. Casos de Teste

**M3 Bank** **Casos de Teste** **Versão:** 1.1  
**Data:** 28 de abril de 2026  
**Testador:** Marcelo Ferreira  
**Baseado em:** ISO/IEC/IEEE 29119-3

---

## Introdução

Esta seção contém os casos de teste detalhados para os principais módulos do M3 Bank.  
Todos os casos seguem o template oficial da ISO 29119-3, com rastreabilidade clara para as Regras de Negócio (RNs).

### Tabela de Rastreabilidade Geral (Resumo)

| Módulo | RNs | Casos | Prioridade | Status |
|---|---|---|---|---|
| Cadastro de Contas | RN01 | 7 | Alta | ✅ Automatizado |
| Autenticação e Login | RN02 | 7 | Alta | ✅ Automatizado |
| Transferências | RN03 | 10 | Alta | ✅ Automatizado |
| Depósitos | RN04 | 7 | Média | Planejado |
| Pagamentos (Pix)        | RN05                  | Em breve            | Média                | Planejado       |

**Próximos módulos:** RN05, RN06 e RN07.

---

## 4.1 Cadastro de Contas (RN01)

### Tabela de Rastreabilidade - RN01

| ID Caso          | Título                                                      | Prioridade | RN Rastreada              |
|------------------|-------------------------------------------------------------|------------|---------------------------|
| CT-RN01-01       | Cadastro bem-sucedido com todos os dados válidos            | Alta       | RN01.01, RN01.05          |
| CT-RN01-02       | Validação de campos obrigatórios vazios                     | Alta       | RN01.02                   |
| CT-RN01-03       | Senha e Confirmação de senha diferentes                     | Alta       | RN01.03                   |
| CT-RN01-04       | Bloquear cadastro com e-mail já existente                   | Alta       | RN01.08                   |
| CT-RN01-05       | Criação de conta com saldo inicial                          | Média      | RN01.04                   |
| CT-RN01-06       | Validação de formato de e-mail inválido                     | Média      | RN01.06                   |
| CT-RN01-07       | Validação de força da senha (mínimo 6 caracteres)           | Média      | RN01.07                   |

---

## 4.2 Autenticação e Login (RN02)

### Tabela de Rastreabilidade - RN02

| ID Caso          | Título                                                      | Prioridade | RN Rastreada              |
|------------------|-------------------------------------------------------------|------------|---------------------------|
| CT-RN02-01       | Login bem-sucedido com credenciais válidas                  | Alta       | RN02.01, RN02.04          |
| CT-RN02-02       | Login com campos vazios                                     | Alta       | RN02.02                   |
| CT-RN02-03       | Login com credenciais inválidas                             | Alta       | RN02.03                   |
| CT-RN02-04       | Bloqueio após 3 tentativas falhas                           | Alta       | RN02.06                   |
| CT-RN02-05       | Expiração do token JWT após 1 hora                          | Média      | RN02.05                   |
| CT-RN02-06       | Validação de formato de e-mail                              | Média      | RN02.07                   |
| CT-RN02-07       | Logout e invalidação do token                               | Média      | RN02                      |

### Casos Detalhados

**ID:** CT-RN02-01  
**Título:** Validar login bem-sucedido com credenciais válidas  
**Prioridade:** Alta  
**Rastreabilidade:** RN02.01, RN02.04  

**Pré-Condições:** - Conta de usuário cadastrada e ativa

**Passos**

| Passo | Ação                                      | Resultados Esperados |
|-------|-------------------------------------------|----------------------|
| 1     | Acessar o aplicativo                      | Tela de login apresentada |
| 2     | Informar e-mail e senha válidos           | Campos preenchidos corretamente |
| 3     | Clicar em Login                           | Sistema autentica o usuário |
| 4     | Verificar redirecionamento                | Usuário é redirecionado para a Home/Dashboard |

**Pós-Condições:** Usuário logado, token gerado e tela inicial carregada.

---

**ID:** CT-RN02-02  
**Título:** Validar tentativa de login com campos vazios  
**Prioridade:** Alta  
**Rastreabilidade:** RN02.02  

**Passos**

| Passo | Ação | Resultados Esperados |
|-------|------|----------------------|
| 1     | Acessar tela de login | Tela carregada |
| 2     | Deixar e-mail e senha vazios | Campos vazios |
| 3     | Clicar em Login | Mensagem: “Usuário e senha precisam ser preenchidos” |

**Pós-Condições:** Usuário permanece na tela de login.

---

**ID:** CT-RN02-03  
**Título:** Validar login com credenciais inválidas  
**Prioridade:** Alta  
**Rastreabilidade:** RN02.03  

**Resultado Esperado:** Mensagem amigável de erro (“E-mail ou senha inválidos”) sem revelar se o e-mail existe.

---

**ID:** CT-RN02-04  
**Título:** Validar bloqueio temporário após 3 tentativas falhas  
**Prioridade:** Alta  
**Rastreabilidade:** RN02.06  

**Resultado Esperado:** Na 4ª tentativa: “Muitas tentativas falhas. Tente novamente em 5 minutos.”

---

**ID:** CT-RN02-05  
**Título:** Validar expiração do token JWT após 1 hora  
**Prioridade:** Média  
**Rastreabilidade:** RN02.05  

**Resultado Esperado:** Requisições com token expirado retornam HTTP 401 Unauthorized.

---

## 4.3 Transferências (RN03)

### Tabela de Rastreabilidade - RN03

| ID Caso          | Título                                                      | Prioridade | RN Rastreada              |
|------------------|-------------------------------------------------------------|------------|---------------------------|
| CT-RN03-01       | Transferência < R$ 5.000 com token válido                   | Baixa      | RN03.05, RN03.07          |
| CT-RN03-02       | Transferência > R$ 5.000 com token correto                  | Alta       | RN03.05                   |
| CT-RN03-03       | Transferência > R$ 5.000 com token inválido                 | Alta       | RN03.05                   |
| CT-RN03-04       | Limite mínimo de transferência (R$ 10,00)                   | Média      | RN03.04                   |
| CT-RN03-05       | Limite diurno máximo (R$ 10.000)                            | Alta       | RN03.10                   |
| CT-RN03-06       | Limite noturno máximo (R$ 1.000)                            | Alta       | RN03.10                   |
| CT-RN03-07       | Transferência para própria conta (anti-fraude)              | Alta       | RN03.09                   |
| CT-RN03-08       | Transferência para conta inexistente                        | Média      | RN03.01                   |
| CT-RN03-09       | Transferência com saldo insuficiente                        | Alta       | RN03.06                   |
| CT-RN03-10       | Validações de campos obrigatórios                           | Média      | RN03.02, RN03.03          |

### Casos Detalhados 

**ID:** CT-RN03-01  
**Título:** Validar transferência manual com sucesso  
**Rastreabilidade:** RN03.01, RN03.04, RN03.07  
**Passos:**
1. Logar com conta pagadora (saldo > 150).
2. Acessar `/transferencia`.
3. Informar conta/dígito de destino válido e Valor R$ 150,00.
4. Clicar em "Transferir agora".
**Resultado Esperado:** Exibição do Modal com classe `Modal__Dialog`, mensagem de sucesso e redirecionamento para Home após fechar.[cite: 6, 7]

**ID:** CT-RN03-02  
**Título:** Validar Seleção Automática (Auto-fill)  
**Rastreabilidade:** RN03.11  
**Passos:**
1. Clicar em "Mostrar contas disponíveis".
2. Selecionar um favorecido da lista.
**Resultado Esperado:** Campos "Número da conta" e "Dígito" preenchidos automaticamente.[cite: 7]
---

## 4.4 Depósitos (RN04)

### Tabela de Rastreabilidade - RN04

| ID Caso          | Título                                                      | Prioridade | RN Rastreada              |
|------------------|-------------------------------------------------------------|------------|---------------------------|
| CT-RN04-01       | Depósito bem-sucedido dentro dos limites                    | Baixa      | RN04.01 – RN04.06         |
| CT-RN04-02       | Depósito acima do limite máximo                             | Alta       | RN04.04                   |
| CT-RN04-03       | Depósito abaixo do limite mínimo                            | Média      | RN04.04                   |
| CT-RN04-04       | Depósito para conta inexistente                             | Alta       | RN04.01                   |
| CT-RN04-05       | Validações de campos obrigatórios                           | Média      | RN04.02, RN04.03          |
| CT-RN04-06       | Rollback em caso de falha                                   | Alta       | RN04.07                   |
| CT-RN04-07       | Atualização imediata do saldo                               | Média      | RN04.05, RN06.01          |