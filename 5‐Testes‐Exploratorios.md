# 5. Testes Exploratórios (Test Charters — SBTM)

**M3 Bank** | **Session-Based Test Management**  
**Baseado em:** John Bach (2001) + ISO 29119-3  
**Testador:** Marcelo Ferreira | **Mentoria:** Turma 2 – Júlio de Lima

---

## Introdução

Sessões de testes exploratórios com duração fixa (30–60 min), guiadas por um **Test Charter** com missão clara.

Cada sessão entrega:
- Notas de sessão `(I) Informação` e `(R) Risco`
- Defeitos encontrados
- Perguntas e sugestões

---

## 5.1 Charter — Transferências (RN03)

**Data:** 28/04/2026 – 14:00 | **Duração:** 45 min

> Explore **a funcionalidade de Transferências**  
> Com **contas de teste com diferentes saldos, horários diurno/noturno e tokens de autorização**  
> Para descobrir **problemas relacionados a ui, limites, token de segurança, anti-fraude e rollback**

**Notas:**
- (I) Lista de contas ativas carrega corretamente e exclui a conta do usuário logado.
- (I) Campo de valor aceita números com vírgula e ponto.
- (I) Campo de token de autorização só aparece quando o valor ultrapassa R$ 5.000,00.
- (R) Comportamento do token não é consistente em todas as tentativas acima de R$ 5.000,00.
- (R) Limite noturno (20h–05h59) não foi testado com controle de horário do sistema.
- (I) Não tem no sistema algo que deixa uma conta inativa conforme a RN03.01.

**Defeitos encontrados:**
- DEF-001 — Token de autorização não é solicitado consistentemente para valores > R$ 5.000,00
- DEF-002 — Mensagem de erro do limite noturno não segue o padrão das demais mensagens
- DEF-003 — Não é possível verificar se uma conta está inativa pelo frontend RN03.01.


**Perguntas:**
- Qual o comportamento exato para transferência de exatamente R$ 5.000,00?
- O sistema deve permitir transferência para conta inativa com mensagem específica?
- O que faz uma conta ficar inativa?

---

## 5.2 Charter — Autenticação e Segurança (RN02)

**Data:** 28/04/2026 – 15:00 | **Duração:** 30 min

> Explore **o fluxo de login e gestão de tokens**  
> Com **diversas combinações de credenciais, tentativas falhas e tempo de expiração**  
> Para descobrir **vulnerabilidades de segurança, mensagens de erro e comportamento do JWT**

**Notas:**
- (I) Mensagem para campos vazios: "Usuário e senha precisam ser preenchidos" — conforme RN02.02.
- (I) Sistema não diferencia "usuário inexistente" de "senha incorreta" — bom para segurança.
- (I) Bloqueio após 3 tentativas falhas funciona conforme RN02.06.
- (R) Não foi testado o comportamento com tokens adulterados (modificação do payload JWT).
- (R) Não há mecanismo de refresh token documentado.

**Defeitos encontrados:** Nenhum nesta sessão.

**Perguntas:**
- Como o sistema trata tokens com payload adulterado mas assinatura válida?
- Existe mecanismo de refresh token ou blacklist de tokens revogados?

---

## 5.3 Charter — Depósitos (RN04)

**Data:** 29/04/2026 – 10:00 | **Duração:** 30 min

> Explore **a funcionalidade de Depósitos Bancários**  
> Com **valores próximos aos limites, contas inválidas e descrições variadas**  
> Para descobrir **problemas de validação, atualização de saldo e atomicidade da transação**

**Notas:**
- (I) Saldo atualiza imediatamente após depósito bem-sucedido — RN04.05 ✅
- (I) Depósito com valor R$ 1,00 é aceito (mínimo documentado na wiki é R$ 1,00, mas RN04.04 do README define R$ 10,00 — divergência identificada).
- (R) Não foi possível simular falha para validar rollback (RN04.07).
- (R) Mensagem de erro para valor acima de R$ 10.000,00 não segue o padrão visual das demais.

**Defeitos encontrados:**
- DEF-003 — Mensagem de erro para valor acima de R$ 10.000,00 não segue o padrão das demais mensagens

**Perguntas:**
- O valor mínimo para depósito é R$ 1,00 ou R$ 10,00? Há divergência entre documentos.

---

## 5.4 Charter — Auditoria de API (Swagger + VADER)

**Data:** 28/04/2026 – 14:00 | **Duração:** 60 min

> Explore **os contratos da API via Swagger e o código-fonte**  
> Com **análise estática dos endpoints, schemas e regras de autorização**  
> Para descobrir **divergências de contrato, exposição de dados e omissões de documentação**

**Notas:**
- (I) Rota `GET /api/accounts` retorna dados de todos os usuários para qualquer token JWT válido.
- (I) Swagger documenta apenas status 201 nas rotas de criação — omite 400 e 401.
- (I) Campo `confirmNewPassword` documentado no Swagger é ignorado pelo `authService.js`.
- (R) Exposição de nomes e números de conta de terceiros — violação de privacidade (BOLA/IDOR).

**Defeitos encontrados:**
- DEF-004 — Vulnerabilidade BOLA/IDOR na rota `GET /accounts` (Crítica)
- DEF-005 — Omissão de status 400/401 no Swagger
- DEF-006 — Campo fantasma `confirmNewPassword` no contrato da API

---

## 5.5 Próximos Charters Planejados

| Charter | Alvo | Missão |
|---------|------|--------|
| 5.6 | Limite Noturno (RN03.10) | Validar bloqueio de transferências entre 20h–05h59 com controle de horário do sistema |
| 5.7 | Anti-Fraude (RN03.09) | Explorar transferência para a própria conta e variações de número/dígito |
| 5.8 | Segurança JWT | Testar tokens adulterados, expirados e com payload modificado |
| 5.9 | Rollback (RN03.08, RN04.07) | Simular falhas no meio da transação e verificar atomicidade |

---

**Elaborado por:** Marcelo Ferreira  
**Última atualização:** Maio de 2026
