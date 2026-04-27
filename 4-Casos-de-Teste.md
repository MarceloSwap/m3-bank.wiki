# 4. Casos de Teste

**M3 Bank**  
**Casos de Teste**  
**Versão:** 1.0  
**Data:** 27 de abril de 2026  
**Testador:** Marcelo Ferreira  
**Baseado em:** ISO/IEC/IEEE 29119-3

---

## Introdução

Esta seção contém os casos de teste detalhados para os principais módulos do M3 Bank.  
Todos os casos seguem o template oficial da ISO 29119-3, com rastreabilidade clara para as Regras de Negócio (RNs).

### Tabela de Rastreabilidade Geral (Resumo)

| Módulo                  | RNs Cobertas          | Quantidade de Casos | Prioridade Principal | Status          |
|-------------------------|-----------------------|---------------------|----------------------|-----------------|
| Autenticação e Login    | RN01                  | 7                   | Alta                 | Concluído       |
| Transferências          | RN03                  | 10                  | Alta                 | Concluído       |
| Depósitos               | RN04                  | 7                   | Média/Alta           | Concluído       |
| Cadastro de Contas      | RN02                  | Em breve            | Média                | Planejado       |
| Pagamentos (Pix)        | RN05                  | Em breve            | Média                | Planejado       |

**Próximos módulos:** RN02, RN05, RN06 e RN07.

---

## 4.1 Autenticação e Login (RN01)

### Tabela de Rastreabilidade - RN01

| ID Caso          | Título                                                      | Prioridade | RN Rastreada              |
|------------------|-------------------------------------------------------------|------------|---------------------------|
| CT-RN01-01       | Login bem-sucedido com credenciais válidas                  | Alta       | RN01.01, RN01.04          |
| CT-RN01-02       | Login com campos vazios                                     | Alta       | RN01.02                   |
| CT-RN01-03       | Login com credenciais inválidas                             | Alta       | RN01.03                   |
| CT-RN01-04       | Bloqueio após 3 tentativas falhas                           | Alta       | RN01.06                   |
| CT-RN01-05       | Expiração do token JWT após 1 hora                          | Média      | RN01.05                   |
| CT-RN01-06       | Validação de formato de e-mail                              | Média      | RN02.06                   |
| CT-RN01-07       | Logout e invalidação do token                               | Média      | RN01                      |

### Casos Detalhados

**ID:** CT-RN01-01  
**Título:** Validar login bem-sucedido com credenciais válidas  
**Prioridade:** Alta  
**Rastreabilidade:** RN01.01, RN01.04  

**Pré-Condições:**  
- Conta de usuário cadastrada e ativa

**Passos**

| Passo | Ação                                      | Resultados Esperados |
|-------|-------------------------------------------|----------------------|
| 1     | Acessar o aplicativo                      | Tela de login apresentada |
| 2     | Informar e-mail e senha válidos           | Campos preenchidos corretamente |
| 3     | Clicar em Login                           | Sistema autentica o usuário |
| 4     | Verificar redirecionamento                | Usuário é redirecionado para a Home/Dashboard |

**Pós-Condições:** Usuário logado, token gerado e tela inicial carregada.

---

**ID:** CT-RN01-02  
**Título:** Validar tentativa de login com campos vazios  
**Prioridade:** Alta  
**Rastreabilidade:** RN01.02  

**Passos**

| Passo | Ação | Resultados Esperados |
|-------|------|----------------------|
| 1     | Acessar tela de login | Tela carregada |
| 2     | Deixar e-mail e senha vazios | Campos vazios |
| 3     | Clicar em Login | Mensagem: “Usuário e senha precisam ser preenchidos” |

**Pós-Condições:** Usuário permanece na tela de login.

---

**ID:** CT-RN01-03  
**Título:** Validar login com credenciais inválidas  
**Prioridade:** Alta  
**Rastreabilidade:** RN01.03  

**Resultado Esperado:** Mensagem amigável de erro (“E-mail ou senha inválidos”) sem revelar se o e-mail existe.

---

**ID:** CT-RN01-04  
**Título:** Validar bloqueio temporário após 3 tentativas falhas  
**Prioridade:** Alta  
**Rastreabilidade:** RN01.06  

**Resultado Esperado:** Na 4ª tentativa: “Muitas tentativas falhas. Tente novamente em 5 minutos.”

---

**ID:** CT-RN01-05  
**Título:** Validar expiração do token JWT após 1 hora  
**Prioridade:** Média  
**Rastreabilidade:** RN01.05  

**Resultado Esperado:** Requisições com token expirado retornam HTTP 401 Unauthorized.

---

*(Os demais casos de RN01 — CT-RN01-06 e CT-RN01-07 — seguem o mesmo padrão. Se precisar da versão completa deles agora, avise.)*

---

## 4.2 Transferências (RN03)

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

*(Vou te enviar os casos detalhados completos de RN03 no próximo passo se você preferir não deixar a página muito longa de uma vez.)*

---

## 4.3 Depósitos (RN04)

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

*(Casos detalhados completos de RN04 também podem ser enviados em seguida.)*

---

**Próximos passos após colar esta página:**

1. Confirmar que colou a página **4. Casos de Teste**.
2. Eu te envio a **versão completa expandida** com **todos os passos detalhados** de RN01, RN03 e RN04 (para você substituir as seções resumidas).
3. Depois seguimos para RN02, Testes Exploratórios, etc.

---

**Sua vez:**

Copie e cole o conteúdo acima na página **4-Casos-de-Teste**.

Depois me responda com algo como:

**“Pronto, já colei a página 4.”**

Aí eu te envio imediatamente a **versão expandida completa** com todos os casos de teste detalhados (passo a passo em tabelas) para RN01, RN03 e RN04.

Quer que eu envie agora a versão **completa e expandida** de uma vez (pode ficar longa, mas é mais profissional)?

Ou prefere colar esta versão resumida primeiro e depois expandir módulo por módulo?

Me diga como prefere prosseguir!  
Estou aqui para ajustar conforme sua necessidade. 🚀